# Message PoC technical specification

Message PoC is a Kotlin/Spring Boot proof of concept for Kafka application development: a Google sign-in live chat
whose messages are moderated by an external scoring service before they are shown. This document describes how the
system works: its features, components, data flow, interfaces, configuration, persistence, security, build and
deployment. Everything here is written from the code on the `main` branch. For setup and day-to-day commands, see the
[README](README.md).

## Table of contents

- [Overview](#overview)
- [Contracts: event schemas and Kafka topics](#contracts-event-schemas-and-kafka-topics)
- [message-api](#message-api)
- [validation-service](#validation-service)
- [message-persistence](#message-persistence)
- [message-audit](#message-audit)
- [Dead-letter handling](#dead-letter-handling)
- [Frontend: live chat and Google sign-in](#frontend-live-chat-and-google-sign-in)
- [Observability](#observability)
- [Configuration](#configuration)
- [Persistence and database schema](#persistence-and-database-schema)
- [Security and authentication](#security-and-authentication)
- [Local environment](#local-environment)
- [Build and test](#build-and-test)
- [CI/CD and deployment](#cicd-and-deployment)

## Overview

### Features

- **Message submission.** A signed-in user posts text to `message-api`, which checks the handle and any active ban and
  publishes a `MessageSubmitted` event to Kafka. See [message-api](#message-api).
- **Validation and moderation scoring.** `validation-service` asks Jev (through the TypeSafe API) whether the text is
  offensive and publishes a validated or rejected result, or sends the message to the dead-letter topic. See
  [validation-service](#validation-service).
- **Persistence, strikes and bans.** `message-persistence` stores every result, counts strikes, issues warnings and
  temporary bans on an escalating ladder. See [message-persistence](#message-persistence).
- **Audit logging.** `message-audit` writes one structured log line per result and per submitted-DLT record, which the
  admin audit panel reads back from Loki. See [message-audit](#message-audit).
- **Live chat frontend with Google sign-in.** A React single-page app, served by `message-persistence`, with Google
  sign-in, a one-time handle, live messages over Server-Sent Events and a theme switch. See
  [Frontend](#frontend-live-chat-and-google-sign-in).
- **Presence.** Browsers send a heartbeat; signed-in users see who is online. See
  [message-persistence](#message-persistence).
- **Admin moderation.** Admins see a moderation log (live), the banned users and the audit panel, and can ban users
  manually. See [message-persistence](#message-persistence).
- **Kafka write status.** A write probe in `message-persistence` drives a "Kafka unavailable, messages delayed"
  indicator in the chat. See [message-persistence](#message-persistence).
- **Dead-letter handling.** Over-threshold scores, technical failures and unprocessable result records end in
  dead-letter topics. See [Dead-letter handling](#dead-letter-handling).
- **Observability.** Structured JSON logs flow through Grafana Alloy to Loki and Grafana. See
  [Observability](#observability).

### Architecture and components

The repository is a Gradle multi-module build:

| Module | Path | Role |
| --- | --- | --- |
| contracts | `contracts` | Kotlin library: event types and Kafka topic names shared by all services |
| frontend | `frontend` | React 19 and TypeScript chat UI, built with Vite and packaged into the `message-persistence` jar |
| message-api | `services/message-api` | HTTP entry point for submitting messages; producer of `MessageSubmitted` |
| validation-service | `services/validation-service` | Scores text with Jev; producer of validated and rejected results |
| message-persistence | `services/message-persistence` | Consumes results, owns the database and moderation rules, serves APIs, SSE and the frontend |
| message-audit | `services/message-audit` | Consumes results and DLT records and logs them as structured JSON |

Supporting infrastructure (Kafka, PostgreSQL, Loki, Alloy, Grafana, Kafbat UI) is described in
[Local environment](#local-environment) and [Observability](#observability).

### Data flow

```mermaid
flowchart LR
    B[Browser<br/>Google Identity Services] -->|HTTPS, Bearer Google ID token<br/>POST /api/messages| API[message-api]
    API -->|JSON, key messageId| T1[[poc.messages.submitted.v1]]
    API -.->|read-only JDBC| PG[(PostgreSQL)]
    T1 --> V[validation-service]
    V <-->|HTTPS JSON| J[Jev / TypeSafe API]
    V -->|validated or rejected| T2[[poc.messages.results.v1]]
    V -->|score above 0.95 or technical failure| D1[[poc.messages.submitted.v1-dlt]]
    T2 --> P[message-persistence]
    D1 --> P
    T2 --> A[message-audit]
    D1 --> A
    T2 -.->|processing failure| D2[[poc.messages.results.v1-dlt]]
    P -->|JDBC| PG
    PG -->|NOTIFY chat_events| P
    P -->|SSE and REST| B
    P -->|probe| H[[poc.health.v1]]
    P -->|GET /api/audit-logs| L[(Loki)]
    API -->|logs| AL[Grafana Alloy]
    V -->|logs| AL
    P -->|logs| AL
    A -->|logs| AL
    AL --> L
    G[Grafana] -->|LogQL| L
```

1. The browser signs in with Google Identity Services and posts the message to `message-api` with the ID token.
2. `message-api` checks the handle and ban in PostgreSQL (read-only) and publishes `MessageSubmitted` to
   `poc.messages.submitted.v1`, keyed by `messageId`.
3. `validation-service` scores the text with Jev and publishes `MessageValidated` or `MessageRejected` to
   `poc.messages.results.v1`; scores above the DLT threshold and technical failures go to
   `poc.messages.submitted.v1-dlt`.
4. `message-persistence` stores the result (and DLT records) in one transaction, updates strikes and bans, and
   issues `NOTIFY chat_events`. Its listener turns the notification into SSE events for all connected browsers.
5. `message-audit` consumes the same results and the submitted DLT and writes structured log lines that Alloy ships
   to Loki.
6. Records from `poc.messages.results.v1` that a consumer cannot process are retried twice and then published to
   `poc.messages.results.v1-dlt`.

Moderation thresholds (`validation-service`, Jev probability of "offensive"): at most `0.65` is validated; above
`0.65` up to `0.95` is rejected; above `0.95` goes to the submitted DLT.

### External systems

| System | Protocol and format | Used by |
| --- | --- | --- |
| Kafka (three-broker KRaft cluster locally) | JSON records keyed by `messageId` | all four services |
| PostgreSQL 17 | JDBC; `LISTEN`/`NOTIFY` on channel `chat_events` | message-persistence (read/write), message-api (read-only) |
| Browser clients | HTTP JSON and Server-Sent Events (SSE) | message-api, message-persistence |
| TypeSafe API (Jev) | HTTPS, JSON request and response | validation-service |
| Google | Identity Services in the browser; ID-token verification against Google's public keys (JWKS) | frontend, message-api, message-persistence |
| Loki | HTTP: push by Alloy, `query_range` by message-persistence | Alloy, Grafana, message-persistence |

### Endpoints summary

| Service | Endpoint | Auth | Purpose |
| --- | --- | --- | --- |
| message-api | `POST /api/messages` | Bearer ID token | Submit a message (`202`); see [message-api](#message-api) |
| message-persistence | `GET /api/config` | public | Client ID and message API base URL for the frontend; see [message-persistence](#message-persistence) |
| message-persistence | `GET /api/chat/history` | public | Recent public messages and removed placeholders; see [message-persistence](#message-persistence) |
| message-persistence | `GET /api/chat/stream` | public | Live chat events (SSE); see [message-persistence](#message-persistence) |
| message-persistence | `GET /api/chat/kafka-status` | public | Kafka write probe state; see [message-persistence](#message-persistence) |
| message-persistence | `GET /api/me` | Bearer ID token | Handle, strikes, warning and ban state; see [message-persistence](#message-persistence) |
| message-persistence | `PUT /api/me/handle` | Bearer ID token | Choose the handle once; see [message-persistence](#message-persistence) |
| message-persistence | `POST /api/me/presence`, `DELETE /api/me/presence` | Bearer ID token | Presence heartbeat and sign-out; see [message-persistence](#message-persistence) |
| message-persistence | `GET /api/users/online` | Bearer ID token | Online users; see [message-persistence](#message-persistence) |
| message-persistence | `POST /api/admin/users/ban` | admin | Ban a user by handle; see [message-persistence](#message-persistence) |
| message-persistence | `GET /api/admin/moderation-log` | admin | Moderation log; see [message-persistence](#message-persistence) |
| message-persistence | `GET /api/admin/stream` | admin | Live moderation rows (SSE); see [message-persistence](#message-persistence) |
| message-persistence | `GET /api/audit-logs` | admin | Recent `message-audit` entries from Loki; see [Observability](#observability) |
| all services | `GET /actuator/health` | public | Health probes; see [Security and authentication](#security-and-authentication) |

## Contracts: event schemas and Kafka topics

### Purpose

The `contracts` module is a plain Kotlin library shared by all four services. It defines the
event types that travel over Kafka and the topic names, so producers and consumers cannot
drift apart. It contains no Spring code.

### Behavior and important logic

`MessageEvent` is a sealed interface with three data classes. All share the same envelope:

| Field | Type | Meaning |
| --- | --- | --- |
| `eventId` | UUID | Unique per event; primary key of `message_result` |
| `eventType` | string | `MessageSubmitted`, `MessageValidated` or `MessageRejected` |
| `eventVersion` | int | `1` for all types |
| `occurredAt` | instant | Creation time |
| `messageId` | UUID | Identifies the chat message; also the Kafka record key |
| `correlationId` | UUID | Follows one submission through all services |
| `causationId` | UUID, nullable | `eventId` of the event that caused this one; null on `MessageSubmitted`, non-null on the result types |
| `producer` | string | `message-api` or `validation-service` |
| `profanityScore` | double, nullable | Jev score; null until scored |
| `author` | `MessageAuthor`, nullable | `userId` (Google `sub`) and `handle` |

Payloads differ per type:

| Event | Payload | Produced by |
| --- | --- | --- |
| `MessageSubmittedEvent` | `{ text }` | `message-api` |
| `MessageValidatedEvent` | `{ text }` | `validation-service` |
| `MessageRejectedEvent` | `{ text, reason }` | `validation-service` |

Example `MessageSubmitted` record value (JSON):

```json
{
  "eventId": "0b7f0c4e-5d57-4f6d-9d4e-1c2f6f5e8a11",
  "eventType": "MessageSubmitted",
  "eventVersion": 1,
  "occurredAt": "2026-12-23T10:15:30.123Z",
  "messageId": "6f1d3a52-8f0b-4a8c-b6c1-0a4f3b1d9e77",
  "correlationId": "c3a1b2d4-7e5f-4a6b-8c9d-0e1f2a3b4c5d",
  "causationId": null,
  "producer": "message-api",
  "payload": { "text": "Thanks for your help with this order." },
  "profanityScore": null,
  "author": { "userId": "1098765432101234567890", "handle": "alice" }
}
```

Rules that hold across the system:

- **Key.** Every producer uses `messageId.toString()` as the record key (`MessageController`
  for `poc.messages.submitted.v1`, `MessageValidationListener` for results and the
  score-based DLT). All events for one message therefore land on the same partition. The
  `DeadLetterPublishingRecoverer` publishes to the same partition number as the source record.
- **Serialization.** Keys are strings. Values are JSON, written by Spring Kafka's
  `JacksonJsonSerializer` and read by `JacksonJsonDeserializer` with
  `spring.json.trusted.packages=no.thurmann.messagepoc.contracts`. No setting turns off the
  serializer's default type-information header, and the consumers rely on it to pick the concrete
  class: `message-audit` and `message-persistence` dispatch `MessageValidated` and
  `MessageRejected` from one topic with `@KafkaHandler` overloads. Consumers therefore only
  accept events produced by this module's classes. Consumers use manual-offset semantics
  (`enable-auto-commit: false`, `ack-mode: record`) and `auto-offset-reset: earliest`.
- **Privacy.** `author` carries only the Google `sub` and the chosen handle. Email addresses are
  never put on Kafka.
- **Result semantics.** `MessageValidated`/`MessageRejected` copy `text`, `correlationId`,
  `author` from the submitted event, set `causationId` to the submitted `eventId`, and carry the
  score. A score above the DLT threshold produces no result event; the submitted event itself
  (with `profanityScore` set) goes to the submitted DLT.

### Interfaces

Topics (`contracts/src/main/kotlin/no/thurmann/messagepoc/contracts/KafkaTopics.kt`):

| Constant | Topic | Producer | Consumers |
| --- | --- | --- | --- |
| `MESSAGE_SUBMITTED` | `poc.messages.submitted.v1` | `message-api` | `validation-service` |
| `MESSAGE_RESULTS` | `poc.messages.results.v1` | `validation-service` | `message-persistence`, `message-audit` |
| `MESSAGE_SUBMITTED_DLT` | `poc.messages.submitted.v1-dlt` | `validation-service` | `message-persistence`, `message-audit` |
| `MESSAGE_RESULTS_DLT` | `poc.messages.results.v1-dlt` | `message-persistence`, `message-audit` (error handlers) | nobody (inspect in Kafbat UI) |
| not in `KafkaTopics` | `poc.health.v1` | `message-persistence` write probe | nobody |

Consumer groups: `validation-service-v1`, `message-persistence-v1`, `message-audit-v1`.

Topic provisioning:

- The four topics above have 3 partitions, replication factor 3 and `min.insync.replicas=2`,
  created by the `kafka-init` service in `compose.yaml` and by the Strimzi `KafkaTopic`
  resources in `deploy/kubernetes/kafka/topics.yaml`.
- `poc.health.v1` is not in those files. `message-persistence` creates it at startup (1
  partition, replication factor from `kafka-health.replication-factor`, `min.insync.replicas`
  from `kafka-health.min-insync-replicas`, 1 hour retention); see
  `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/kafka/KafkaWriteProbe.kt`
  and the `message-persistence` chapter.

### Data read and written

None; the module only declares types. Events are persisted by `message-persistence` as
`message_result` rows (see the persistence chapter).

### Dependencies

JDK, `java.time` and `java.util.UUID` only. Jackson (de)serialization is configured by each
service, not by this module.

### Relevant files

- `contracts/src/main/kotlin/no/thurmann/messagepoc/contracts/MessageEvents.kt` - event types
- `contracts/src/main/kotlin/no/thurmann/messagepoc/contracts/KafkaTopics.kt` - topic names
- `compose.yaml` - local topic creation (`kafka-init`)
- `deploy/kubernetes/kafka/topics.yaml` - Kubernetes topic resources

## message-api

### Purpose

HTTP entry point for submitting chat messages (port `SERVER_PORT`, default 8080). It
authenticates the caller with a Google ID token, checks that the user may post, and publishes a
`MessageSubmitted` event to Kafka. It never waits for validation; the final result reaches the
browser through `message-persistence`.

### Behavior and important logic

`POST /api/messages` runs these steps in order:

1. Spring Security validates the bearer token. Missing or invalid token: `401`.
2. Bean validation of the body: `text` must be non-blank and at most 500 characters (checked on
   the raw value). A violation gives Spring's default `400`.
3. `messageId`, if present and non-blank, must parse as a UUID, otherwise
   `400 {"error":"INVALID_MESSAGE_ID"}`. If absent or blank, the server generates one. Clients
   reuse their own `messageId` when retrying, so a resend does not create a second message
   (`message-persistence` keeps only the first result per `messageId`).
4. `UserStatusLookup` reads the user by Google `sub`. A database error gives
   `503 {"error":"UNAVAILABLE"}` (no `Retry-After`).
5. `PostingGuard` decides:
   - no row or no handle: `409 {"error":"HANDLE_REQUIRED"}`;
   - admin: allowed even during a ban (admin status is a join to `admin_user` on
     `lower(email)`);
   - active ban (`ends_at` after now): `403` with `Retry-After: <remainingSeconds>` and body
     `{"error":"BANNED","bannedUntil":"<instant>","remainingSeconds":<n>}`, where
     `remainingSeconds` is rounded up;
   - otherwise allowed with the stored handle.
6. `correlationId` is taken from the optional `X-Correlation-Id` header if it parses as a UUID,
   otherwise generated. It is returned in the response.
7. The event is built with `producer=message-api`, the trimmed text, and
   `author = {userId: sub, handle}`, then sent with key `messageId`. The controller waits up to
   `message-api.kafka-send-timeout` (default `5s`) for the broker ack.

Response contract:

| Status | Body | Meaning |
| --- | --- | --- |
| `202` | `{"messageId","correlationId","status":"PENDING"}` | Kafka acknowledged the record |
| `400` | `{"error":"INVALID_MESSAGE_ID"}` | `messageId` is not a UUID |
| `400` | Spring default | Blank text or text longer than 500 characters |
| `401` | empty | No/invalid token, expired token, wrong issuer or audience, or token without `sub` |
| `403` | `{"error":"BANNED","bannedUntil","remainingSeconds"}` + `Retry-After` | Active ban |
| `409` | `{"error":"HANDLE_REQUIRED"}` | User has not chosen a handle (or is unknown) |
| `503` | `{"messageId","correlationId","status":"UNCONFIRMED"}` + `Retry-After: 5` | Send outcome unknown |
| `503` | `{"error":"UNAVAILABLE"}` | The user lookup in the database failed |

`503 UNCONFIRMED` is returned when the ack wait times out, the thread is interrupted, or the
failure has a Kafka `RetriableException` or `TimeoutException` in its cause chain. The outcome is
unknown, not failed: the producer keeps retrying in the background, so the record may still be
delivered. Other send failures are rethrown (generic `500`). Clients should resend with the same
`messageId`.

Producer timing: `max.block.ms=5000` bounds metadata waits in `send()`; `acks=all` and
`enable.idempotence=true`. `delivery.timeout.ms` is not set, so the Kafka default (120 s) applies,
which is how long the producer retries a record after the HTTP request has already returned
`503`. The idempotent producer prevents duplicates from producer-side retries only; a client
resend can still produce a second record with the same `messageId`, which `message-persistence`
discards and `message-audit` logs again.

Authentication and CORS:

- `SecurityConfig` is a stateless OAuth2 resource server: CSRF disabled, `POST /api/messages`
  requires authentication, `/actuator/health` and `/actuator/health/**` are public, every other
  request is denied.
- `GoogleJwtConfig` builds a `NimbusJwtDecoder` over Google's JWK set
  (`https://www.googleapis.com/oauth2/v3/certs`). `GoogleJwtValidator` checks timestamps, that
  the issuer is `https://accounts.google.com` or `accounts.google.com`, and that the audience
  contains `GOOGLE_CLIENT_ID`. With an empty client ID every token is rejected and a warning is
  logged at startup. The two classes are identical copies of those in `message-persistence`
  (`auth/`); keep them in sync.
- CORS applies to `/api/**` for the origins in `CORS_ALLOWED_ORIGINS` (default
  `http://localhost:8083`), methods `POST` and `OPTIONS`, headers `Authorization`,
  `Content-Type`, `X-Correlation-Id`, no credentials. Empty list means no CORS configuration.
- The author is identified by the Google `sub` claim. The email claim is never read or sent to
  Kafka.

Shared database reads (deliberate PoC shortcut): `message-api` has no migrations and no
repositories. `JdbcUserStatusLookup` runs one read-only SQL query against the database owned by
`message-persistence` (tables `app_user`, `user_ban`, `admin_user`), returning handle, latest
active ban end and admin flag. This couples `message-api` to the persistence schema; production
would expose a service API or a read model instead. `spring.sql.init.mode=never`.

Logging: a successful submit logs `Message submitted` with `eventId`, `messageId`,
`correlationId`, `authorHandle`, topic, partition and offset as structured fields; the
unconfirmed case logs a warning with the exception class.

### Interfaces

- `POST /api/messages` (above); `GET /actuator/health` (liveness/readiness probes enabled).
- Kafka: produces `MessageSubmitted` to `poc.messages.submitted.v1`, key `messageId`.
- Settings (full table in the configuration chapter): `SERVER_PORT`, `GOOGLE_CLIENT_ID`,
  `CORS_ALLOWED_ORIGINS`, `KAFKA_BOOTSTRAP_SERVERS`, `JDBC_URL` or `DB_HOST`/`DB_PORT`/
  `DB_NAME`/`DB_USER`/`DB_PASSWORD`, `message-api.kafka-send-timeout`.

### Data read and written

- Reads PostgreSQL: `app_user` (handle, `google_sub`, email for the admin join), `user_ban`
  (`ends_at`), `admin_user` (email). Writes nothing to the database.
- Writes Kafka: one `MessageSubmitted` record per accepted request.

### Dependencies

Kafka, PostgreSQL (shared schema, read-only), Google's JWK endpoint (public keys, fetched and
cached by Nimbus), the `contracts` module.

### Relevant files

- `services/message-api/src/main/kotlin/no/thurmann/messagepoc/api/MessageController.kt` - endpoint, errors, Kafka send
- `services/message-api/src/main/kotlin/no/thurmann/messagepoc/api/PostingGuard.kt` - handle, ban and admin decision
- `services/message-api/src/main/kotlin/no/thurmann/messagepoc/api/UserStatusLookup.kt` - read-only JDBC lookup
- `services/message-api/src/main/kotlin/no/thurmann/messagepoc/api/SecurityConfig.kt` - security chain and CORS
- `services/message-api/src/main/kotlin/no/thurmann/messagepoc/api/GoogleJwtConfig.kt` - JWT decoder
- `services/message-api/src/main/kotlin/no/thurmann/messagepoc/api/GoogleJwtValidator.kt` - issuer/audience/timestamp checks
- `services/message-api/src/main/resources/application.yml` - settings and producer config
- `services/message-api/src/test/kotlin/no/thurmann/messagepoc/api/it/MessageControllerIT.kt` - end-to-end API tests

## validation-service

### Purpose

Consumes submitted messages, scores them for offensiveness with the Jev model of the external
TypeSafe API, and publishes either a result event or a dead-letter record. It has no database.
Port `SERVER_PORT` (default 8081), health endpoint only.

### Behavior and important logic

`MessageValidationListener` consumes `poc.messages.submitted.v1` (group `validation-service-v1`)
and, per record:

1. If the text equals the reserved value `__FORCE_DLT__`, it throws an exception. This
   exercises the technical-failure path (retries, then DLT) without a scoring outage.
2. `ValidationRule.score` calls `JevProfanityScorer` and checks the score is within 0..1.
3. `ValidationRule.decide` compares the score with the thresholds (strict `>`):

| Score | Decision | Output |
| --- | --- | --- |
| `<= 0.65` | `ACCEPT` | `MessageValidated` to `poc.messages.results.v1` |
| `> 0.65` and `<= 0.95` | `REJECT` | `MessageRejected` to `poc.messages.results.v1` |
| `> 0.95` | `DLT` | The submitted event with `profanityScore` set to `poc.messages.submitted.v1-dlt` (no result event) |

Thresholds come from `MODERATION_REJECT_THRESHOLD` (`moderation.reject-threshold`, default
`0.65`) and `MODERATION_DLT_THRESHOLD` (`moderation.dlt-threshold`, default `0.95`). Startup fails
unless `0 <= reject < dlt <= 1`.

`MessageResultBuilder` (`buildResultEvent`) creates the result event: new `eventId`,
`causationId` = submitted `eventId`, same `messageId`, `correlationId` and `author`,
`producer=validation-service`, the score, and for rejections
`reason = "PROFANITY_SCORE_ABOVE_<rejectThreshold> (score=<score>)"`, for example
`PROFANITY_SCORE_ABOVE_0.65 (score=0.8)`.

Both sends block up to 5 s for the broker ack; a send failure throws and enters the retry/DLT
path. Offsets are committed per record after the listener returns (`ack-mode: record`).

Jev call (`JevProfanityScorer`):

- `POST` to `TYPESAFE_API_URL` (default `https://api.typesafe.ai/v1/systemone`) with
  `Authorization: Bearer <TYPESAFE_API_KEY>`, JSON body.
- Body: `model: "jev-latest"`, `state: <message text>`, and one question with id `offensive`
  of type `noul` (a yes/no question answered with a probability). Its instruction is "Is this chat
  message offensive?" and it tells the model to judge the meaning and intent of the whole message,
  not whether individual swear words appear, in any language including Norwegian. Criteria:
  `true` = insults, demeans, harasses or threatens a person or group, hate speech or slurs,
  sexually explicit or very vulgar descriptions; `false` = swear words as intensifiers or
  exclamations not aimed at anyone (for example "damn good day"). This keeps harmless Norwegian
  intensifiers such as "jævla bra dag" from being rejected.
- The score is `answers.offensive.noul` in the response: the probability of "yes", required to be
  a finite number in 0..1.
- Timeouts: 5 s connect, 10 s per request. A blank `TYPESAFE_API_KEY`, I/O error, interruption,
  non-2xx status, or a missing/non-numeric/out-of-range probability throws
  `IllegalStateException`. These are technical failures: the record is retried and then
  dead-lettered without a score.
- Privacy: the full message text (not the author or email) is sent to the external TypeSafe API.
  Avoid sensitive content unless that processing is acceptable for your data.

Error handling (`KafkaErrorHandlingConfiguration`): a `DefaultErrorHandler` with
`FixedBackOff(1000 ms, 2 retries)`, so 3 attempts in total about 1 s apart. After that a
`DeadLetterPublishingRecoverer` publishes the original record to `poc.messages.submitted.v1-dlt`
on the same partition number. The consumer is not wrapped in `ErrorHandlingDeserializer`, so a
record that cannot be deserialized is not dead-lettered by this handler. See the dead-letter
handling chapter.

### Interfaces

- Kafka in: `poc.messages.submitted.v1`. Kafka out: `poc.messages.results.v1`,
  `poc.messages.submitted.v1-dlt` (key `messageId`).
- HTTP out: TypeSafe API. HTTP in: `/actuator/health` only.
- Settings: `TYPESAFE_API_KEY` (required to score), `TYPESAFE_API_URL`,
  `MODERATION_REJECT_THRESHOLD`, `MODERATION_DLT_THRESHOLD`, `KAFKA_BOOTSTRAP_SERVERS`,
  `SERVER_PORT`.

### Data read and written

Reads submitted events; writes result events and DLT records. No database, no local state.

### Dependencies

Kafka, the external TypeSafe API (HTTPS, JSON) and its API key, the `contracts` module.

### Relevant files

- `services/validation-service/src/main/kotlin/no/thurmann/messagepoc/validation/MessageValidationListener.kt` - listener, routing, `__FORCE_DLT__`
- `services/validation-service/src/main/kotlin/no/thurmann/messagepoc/validation/ValidationRule.kt` - thresholds and decision
- `services/validation-service/src/main/kotlin/no/thurmann/messagepoc/validation/JevProfanityScorer.kt` - TypeSafe/Jev client
- `services/validation-service/src/main/kotlin/no/thurmann/messagepoc/validation/MessageResultBuilder.kt` - result events
- `services/validation-service/src/main/kotlin/no/thurmann/messagepoc/validation/KafkaErrorHandlingConfiguration.kt` - retry and DLT
- `services/validation-service/src/main/resources/application.yml` - settings

## message-persistence

### Purpose

`message-persistence` (`services/message-persistence`, Spring Boot, port `SERVER_PORT`
default 8083) is the only writer of moderation state and the only service that runs
Flyway migrations. It:

- consumes validation results and DLT records from Kafka and stores them in PostgreSQL;
- applies the strike, warning and ban rules;
- turns every stored result into live events for browsers (PostgreSQL
  `NOTIFY` -> SSE);
- hosts the user APIs (sign-in record, handle, presence), the admin APIs and the
  Kafka write probe;
- serves the built frontend on the same origin.

Code lives in package `no.thurmann.messagepoc` under
`services/message-persistence/src/main/kotlin/no/thurmann/messagepoc`, split into
`persistence`, `moderation`, `auth`, `chat` and `kafka`.

The sections below follow the sub-features. Each lists behavior, interfaces, data and
files. Dependencies shared by all sub-features:

- PostgreSQL (JPA/JDBC, Flyway), see [Persistence and database schema](#persistence-and-database-schema).
- Kafka (consumer group `message-persistence-v1`, `auto-offset-reset: earliest`,
  manual ack per record), topics from the `contracts` module (`KafkaTopics`).
- Google's public keys (`https://www.googleapis.com/oauth2/v3/certs`) to verify ID tokens.
- Loki, only for `GET /api/audit-logs`.

### Result consumption and moderation

#### Behavior and important logic

**Consumers.**

- `MessageResultListener` (`@KafkaListener` on `poc.messages.results.v1`, two
  `@KafkaHandler`s) handles `MessageValidatedEvent` and `MessageRejectedEvent`. It maps the
  event to a `MessageResult` row (`status` `VALIDATED` or `REJECTED`; `reason` and
  `profanity_score` from the event; author id and handle from `event.author`) and calls
  `ModerationService.record`.
- `DltListener` (`poc.messages.submitted.v1-dlt`, same consumer group) maps a dead-lettered
  `MessageSubmittedEvent` to a row with `status` `DLT`. `reason` is
  `PROFANITY_SCORE_ABOVE_DLT_THRESHOLD (score=<x>)` when the event carries a score and
  `PROCESSING_FAILURE` otherwise. How records reach the DLT is described in
  [dead-letter handling](#dead-letter-handling).
- `KafkaErrorHandlingConfiguration`: a failing record is retried twice (1 s apart) and
  then published to `poc.messages.results.v1-dlt` on the same partition. Failures from any
  other topic (the submitted DLT) are logged and skipped, never republished, so a
  poisoned DLT record cannot loop.

**`ModerationService.record`** runs in one database transaction:

1. If the event has an author, lock the `app_user` row (`SELECT ... FOR UPDATE`). Strike
   logic for one user is therefore serialised across replicas.
2. Take `pg_advisory_xact_lock(hashtext(messageId))`, so two results for one message are
   handled one after the other.
3. Idempotency: skip (log only) if the `eventId` is already stored or any row for the
   `messageId` exists. The first result stored for a `messageId` wins. A resent message
   (same `messageId`, new `eventId`) gives no second row, strike, ban or SSE event. A
   duplicate with a different author is logged as a warning.
4. If the author is not a known `app_user`, the row is stored without strike logic.
5. Otherwise decide whether the result is a strike, compute `strikes_after`, save the row
   with `strike` and `strikes_after`, and create a `user_ban` when the policy says so.
6. `SELECT pg_notify('chat_events', '<messageId>')` (also for results without author).
   PostgreSQL delivers it when the transaction commits.

**Strikes** (`ModerationPolicy.countsAsStrike`): `REJECTED` always; `DLT` when the event
has a profanity score, or when `MODERATION_TECHNICAL_DLT_COUNTS_AS_STRIKE=true`
(default `false`, so Jev outages or a missing API key are not strikes); `VALIDATED`
never. Strikes are counted from the end of the user's latest ban (`user_ban.ends_at`,
compared with `message_result.occurred_at`), or over all rows if the user was never banned.
A ban therefore resets the counter when it ends.

**Warning** (`isWarning`): `strikes >= warning threshold`, and for non-admins also
`strikes < ban threshold` (at the ban threshold a ban applies instead).

**Ban** (`decideBan` / `decideManualBan`):

- A ban is only decided when the result is a strike and `strikes_after >= ban threshold`.
- No new ban while the latest ban is still active.
- Step: `previous.step + 1` if the new ban starts at most `escalation-window` after the
  previous ban ended, else step 0. Duration is `ban-ladder[min(step, last)]`, so the last
  rung repeats.
- Row: `step`, `starts_at`, `ends_at`, `strikes_at_ban`, `trigger_message_id`.

**Admins** (a user whose email is in `admin_user`, case-insensitive) are never banned,
but strikes are still logged on their rows and they still get warnings
(`strikes >= warning threshold`, with no upper limit).

**Manual bans** (`ModerationService.manualBan`, called by `AdminController`): lock the
target `app_user` row found by case-insensitive handle, then:

- unknown handle -> `ManualBanResult.UnknownHandle`;
- target is an admin -> `CannotBanAdmin`;
- latest ban still active -> `AlreadyBanned(until)`;
- otherwise a `user_ban` with the same ladder and escalation, no strike threshold,
  `strikes_at_ban` and `trigger_message_id` null, and `banned_by` = the admin's email
  (lowercased) -> `Banned(handle, step, until)`.

The manual ban is the user's latest ban, so strikes count from its end. `ends_at` is
truncated to microseconds to equal the stored value.

**`ModerationProperties`** validate at startup: the ladder must not be empty and the
warning threshold must be below the ban threshold.

| Env var | Default | Meaning |
| --- | --- | --- |
| `MODERATION_WARNING_THRESHOLD` | `3` | Strikes at which a warning starts |
| `MODERATION_BAN_THRESHOLD` | `6` | Strikes at which a ban starts |
| `MODERATION_BAN_LADDER` | `1m,5m,30m,2h,12h,24h` | Ban durations by step; last repeats |
| `MODERATION_ESCALATION_WINDOW` | `1d` | Time after a ban ends in which the next ban escalates |
| `MODERATION_TECHNICAL_DLT_COUNTS_AS_STRIKE` | `false` | Count DLT results without a score as strikes |

#### Interfaces

- Kafka in: `poc.messages.results.v1` (`MessageValidatedEvent`, `MessageRejectedEvent`),
  `poc.messages.submitted.v1-dlt` (`MessageSubmittedEvent`). Kafka out:
  `poc.messages.results.v1-dlt` on repeated failure.
- PostgreSQL out: `NOTIFY chat_events` with the `messageId` as payload.
- Used by `MeController`, `PresenceController`, `AdminController` and `ChatQueryService`
  through `currentStrikes`, `activeBan` and `manualBan`.

#### Data read and written

Writes `message_result` and `user_ban`; reads `app_user` (lock), `admin_user`,
`message_result` (idempotency, strike count) and `user_ban` (latest ban).

#### Relevant files

- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/persistence/MessageResultListener.kt`: results consumer
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/moderation/DltListener.kt`: submitted-DLT consumer
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/persistence/KafkaErrorHandlingConfiguration.kt`: retry and results-DLT publishing
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/moderation/ModerationService.kt`: transaction, locks, manual ban
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/moderation/ModerationPolicy.kt`: strike, warning, ban ladder rules
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/moderation/ModerationProperties.kt`: `MODERATION_*` settings
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/moderation/ManualBanResult.kt`: manual ban outcomes
- `services/message-persistence/src/test/kotlin/no/thurmann/messagepoc/it/ModerationServiceIT.kt`: integration tests against PostgreSQL

### Users, handles and sign-in

#### Behavior and important logic

**Token verification.** Every protected endpoint is an OAuth2 resource server. Bearer
tokens are Google ID tokens. `GoogleJwtConfig` builds a `NimbusJwtDecoder` on Google's JWK
set. `GoogleClaimsValidator` plus the timestamp check require issuer
`https://accounts.google.com` or `accounts.google.com` and the audience equal to
`GOOGLE_CLIENT_ID`. With an empty client ID every token is rejected (a warning is logged
at startup). The validator and config are a copy of the ones in `message-api`; both must be
kept in sync because the services deploy independently.

**Admin role.** `AdminDirectory.isAdmin(jwt)` is true only if the token has
`email_verified = true` and the lowercased email is in `admin_user`. Results are cached per
email for 30 s. `SecurityConfig` turns this into `ROLE_ADMIN`.
`AdminBootstrap` (an `ApplicationRunner`) inserts every address from `ADMIN_EMAILS`
(split on `,` `;` space or newline, lowercased) into `admin_user` with `source = 'ENV'` at
startup (`ON CONFLICT DO NOTHING`). It never removes rows, so deleting an address from the
variable does not revoke admin rights. The default value is in `application.yml`.

**Endpoint access** (`SecurityConfig`, stateless, CSRF disabled):

| Access | Paths |
| --- | --- |
| Public | `/`, `/index.html`, `/theme.js`, `/assets/**`, `/favicon.ico`, `/api/config`, `/api/chat/history`, `/api/chat/stream`, `/api/chat/kafka-status`, `/actuator/health` and `/actuator/health/**` |
| Signed in | `/api/me`, `/api/me/**`, `/api/users/**` |
| Admin (`ROLE_ADMIN`) | `/api/admin/**`, `/api/audit-logs` |
| Everything else | denied |

**Content-Security-Policy.** The real header is built at runtime by
`contentSecurityPolicy(messageApiBaseUrl)` in `auth/SecurityConfig.kt` and added to every
response. It allows scripts, frames and styles from the app itself plus Google Identity
Services, and `connect-src` is `'self'`, `https://accounts.google.com/gsi/` and, when set,
`MESSAGE_API_BASE_URL` (so the browser may call `message-api` on another origin). The same
policy is duplicated in `frontend/build-tools/csp.ts` for `vite preview` in the Playwright
suite; keep both in sync.

**`GET /api/me`** upserts the `app_user` row (`INSERT ... ON CONFLICT (google_sub)`
updating `email` and `last_login_at`), so the first call creates the user. It returns
`email`, `handle` (null until chosen), `isAdmin`, `strikes`, `warningThreshold`,
`banThreshold`, `warning` and `ban` (`{until, remainingSeconds}`; always null for
admins).

**`PUT /api/me/handle`** (`{handle}`): the handle is trimmed and must match
`^[A-Za-z0-9_]{3,20}$` (`HandleRules`), else `400 INVALID_HANDLE`. It can be set once:
`UPDATE ... WHERE handle IS NULL`. If the user already has a handle, or the unique
case-insensitive index `app_user_handle_lower_idx` rejects it, the result is
`409 HANDLE_UNAVAILABLE`.

#### Interfaces

| Endpoint | Auth | Result |
| --- | --- | --- |
| `GET /api/me` | signed in | user, strikes, warning and ban state |
| `PUT /api/me/handle` | signed in | `200 {handle}`, `400 INVALID_HANDLE`, `409 HANDLE_UNAVAILABLE` |

#### Data read and written

Writes `app_user` (upsert, handle) and `admin_user` (bootstrap). Reads `admin_user`,
`user_ban`, `message_result`.

#### Dependencies

Google JWK endpoint; `ModerationService` for strikes and bans.

#### Relevant files

- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/MeController.kt`: `/api/me`, handle
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/HandleRules.kt`: handle regex
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/AdminBootstrap.kt`: `ADMIN_EMAILS` -> `admin_user`
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/AdminDirectory.kt`: admin check with cache
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/GoogleJwtConfig.kt`: JWT decoder
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/GoogleJwtValidator.kt`: issuer, audience, expiry checks
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/SecurityConfig.kt`: access rules, CSP
- `services/message-persistence/src/test/kotlin/no/thurmann/messagepoc/it/SecurityIT.kt`: access rule tests

### Presence

#### Behavior and important logic

Presence is the column `app_user.last_seen_at`. It is deliberately not indexed, so the
frequent heartbeat update can be a cheap HOT update.

- `POST /api/me/presence` sets `last_seen_at = now()` and returns `{ban}` (`null` if the
  user is not banned or is an admin), so a browser learns about a ban without polling
  `/api/me`. `404 UNKNOWN_USER` if the user has no row yet (never called `/api/me`).
- `DELETE /api/me/presence` sets `last_seen_at = NULL` and returns `204`.
- The browser sends the heartbeat every 30 s (`frontend/src/features/presence.ts`) and the
  `DELETE` only on sign-out (`frontend/src/features/session.ts`). Closing a tab sends no
  `DELETE`, because another tab may still be open; the user drops off when the window
  expires.
- A user is online when `last_seen_at > now() - PRESENCE_ONLINE_WINDOW`
  (default 90 s, must be positive) and has a handle.
- `GET /api/users/online` lists online users (max 200, ordered by handle,
  case-insensitive). For non-admin callers the items contain only `handle`. For admin
  callers they also contain `isAdmin` and `bannedUntil` (the end of the active ban, never
  set for admins). The browser polls it every 15 s.

#### Interfaces

| Endpoint | Auth | Result |
| --- | --- | --- |
| `POST /api/me/presence` | signed in | `200 {ban}`, `404 UNKNOWN_USER` |
| `DELETE /api/me/presence` | signed in | `204` |
| `GET /api/users/online` | signed in | `[{handle, isAdmin?, bannedUntil?}]` |

#### Data read and written

Writes `app_user.last_seen_at`. Reads `app_user`, `admin_user`, `user_ban`.

#### Relevant files

- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/PresenceController.kt`: heartbeat and leave
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/PresenceProperties.kt`: `PRESENCE_ONLINE_WINDOW`
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/UsersController.kt`: online list

### Chat history, config and live fan-out

#### Behavior and important logic

**History.** `GET /api/chat/history?limit=` (default 100, clamped to 1..200) returns the
latest rows of all statuses, oldest first, as `PublicChatEvent` (`type`, `messageId`,
`occurredAt`, `handle`, `text`). `ChatEventMapper` guarantees that rejected and DLT text
never reaches the public: `VALIDATED` becomes `type = message` with text; `REJECTED` and
`DLT` become `type = removed` without text. A missing author handle is shown as
`anonymous`.

**Config.** `GET /api/config` returns `{googleClientId, messageApiBaseUrl, version}`
(`GOOGLE_CLIENT_ID`, `MESSAGE_API_BASE_URL`, and the release version from Spring Boot
build info, empty without a Gradle build). The frontend uses it to find the Google client
and the base URL of `message-api`; an empty base URL means the same origin.

**Live fan-out.**

```mermaid
flowchart LR
  K[(Kafka results)] --> A[Replica A: ModerationService]
  A -->|"INSERT + pg_notify(chat_events, messageId), on commit"| PG[(PostgreSQL)]
  PG -->|NOTIFY| LA[Replica A: PgNotificationListener]
  PG -->|NOTIFY| LB[Replica B: PgNotificationListener]
  LA -->|load rows by messageId| SA[SseBroadcaster A]
  LB -->|load rows by messageId| SB[SseBroadcaster B]
  SA --> CA[Browsers on A]
  SB --> CB[Browsers on B]
```

- The `NOTIFY` payload is only the `messageId`. Each replica loads the rows for that id
  and its moderation state itself, so every replica emits the same events no matter which
  replica stored the result.
- `PgNotificationListener` (a `SmartLifecycle` bean, thread `pg-notification-listener`)
  holds one dedicated JDBC connection (`DriverManager`, not the Hikari pool) with
  `LISTEN chat_events`. It adds `tcpKeepAlive=true` to the URL (`JdbcUrls`), sends
  `SELECT 1` every 30 s to detect half-open connections, and reconnects with backoff
  1 s doubling to 30 s. **It needs a direct PostgreSQL session connection**, not a
  transaction-pooled one (for example not Azure's PgBouncer port 6432).
- **`resync` event.** Notifications sent while the listener is disconnected are lost. So
  after every reconnect (not the first connect) the listener calls
  `SseBroadcaster.publishResync()`, which sends an event `resync` with an empty JSON
  object on both the public and the admin stream. The public stream client reacts by
  reloading `/api/chat/history` (`frontend/src/features/connection.ts`); the admin stream
  client reloads the moderation log (`frontend/src/features/admin.ts`). Clients also
  reload the same data whenever their own SSE connection (re)opens, which covers a replica
  restart or a dropped stream.
- Per result row: a public event is published to public subscribers. Rows with status
  `REJECTED` or `DLT` also produce a `moderation` event (`AdminModerationRow`) for admin
  subscribers.
- `SseBroadcaster` keeps public and admin subscriber sets. Every subscriber has its own
  queue (max 1000 events) drained on a shared executor, so a slow client only delays
  itself, and a client with a full queue is dropped. Emitters time out after 1 hour. A
  `ping` comment is sent every 15 s as heartbeat. The response sets `Cache-Control:
  no-cache` and `X-Accel-Buffering: no`.
- Events on `/api/chat/stream`: `message`, `removed`, `kafka` (Kafka write status, see
  below), `resync`. On `/api/admin/stream`: `moderation`, `resync`.

`ChatQueryService` provides history, the moderation log and the lookup by message id.
For admin rows it adds the author's email, current strikes and active ban end.

#### Interfaces

| Endpoint | Auth | Result |
| --- | --- | --- |
| `GET /api/config` | public | `{googleClientId, messageApiBaseUrl, version}` |
| `GET /api/chat/history?limit=100` | public | `PublicChatEvent[]` |
| `GET /api/chat/stream` | public | SSE: `message`, `removed`, `kafka`, `resync` |
| `GET /api/chat/kafka-status` | public | `{status, since, checkedAt}` |

#### Data read and written

Reads `message_result`, `app_user`, `user_ban`. Writes nothing. Listens on the PostgreSQL
channel `chat_events`.

#### Dependencies

PostgreSQL (direct connection for LISTEN); `ModerationService`.

#### Relevant files

- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/ChatController.kt`: history, stream, Kafka status
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/ConfigController.kt`: `/api/config`
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/ChatQueryService.kt`: history and moderation log queries
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/ChatEventMapper.kt`: public and admin event shapes
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/PgNotificationListener.kt`: LISTEN loop
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/JdbcUrls.kt`: keep-alive URL helper
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/SseBroadcaster.kt`: subscribers, queues, heartbeat
- `services/message-persistence/src/test/kotlin/no/thurmann/messagepoc/it/NotifyIT.kt`: NOTIFY to SSE test

### Admin

#### Behavior and important logic

All paths require `ROLE_ADMIN`.

- `POST /api/admin/users/ban` (`{handle}`): runs `ModerationService.manualBan` (see
  above). Responses: `200 {handle, step, until, remainingSeconds}`;
  `400 INVALID_HANDLE` (handle fails the handle rule); `404 UNKNOWN_HANDLE`;
  `409 CANNOT_BAN_ADMIN`; `409 ALREADY_BANNED` (with `until`).
- `GET /api/admin/moderation-log?limit=` (default 200, clamped to 1..500): newest rows
  with status `REJECTED` or `DLT` (validated results are not included), with email,
  handle, score, text, reason, `strikesAfter`, `currentStrikes` and `banState`.
- `GET /api/admin/stream`: SSE with live `moderation` rows (see fan-out).
- `GET /api/audit-logs`: queries Loki at `LOKI_URL` (default `http://localhost:3100`),
  `/loki/api/v1/query_range`, for the last 24 h, `limit=50`, newest first, using the
  LogQL selector `{service="message-audit"}` filtered on the log lines written by
  `message-audit` ("Message result received", "Received DLT event on type=" and the legacy
  "Received unsupported message result type="). The filter must match the message-audit
  log text. Lines that are not JSON are skipped. Each entry has `timestamp`, `message`,
  `result`, `text`, `messageId`, `correlationId`, `profanityScore`. A Loki failure gives
  `502`. The endpoint takes no parameters.

#### Interfaces

See the list above. Errors use `{"error": "<CODE>"}` bodies.

#### Data read and written

Writes `user_ban` (manual ban). Reads `message_result`, `app_user`, `user_ban`.

#### Dependencies

`ModerationService`, `SseBroadcaster`, Loki (HTTP).

#### Relevant files

- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/AdminController.kt`: ban, moderation log, admin stream
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/AuditLogController.kt`: Loki audit query
- `services/message-persistence/src/test/kotlin/no/thurmann/messagepoc/chat/AuditLogEntriesTest.kt`: Loki response parsing

### Kafka write status probe

#### Behavior and important logic

`KafkaWriteProbe` (enabled unless `KAFKA_HEALTH_ENABLED=false`) produces one tiny
`acks=all` record to `poc.health.v1` every 10 s (first run 5 s after start). The send
must complete within the timeout (5 s plus 1 s). On the first probe it creates the topic
(1 partition, replication factor 3, `min.insync.replicas=2`, 1 h retention) and warns if an
existing topic has fewer replicas than configured, because then a lost write quorum cannot
be seen.

`KafkaHealthState` debounces the result: `UNKNOWN` at start; `DOWN` after 2 consecutive
failures (`failuresBeforeDown`); `UP` after 1 success. Only a state change is logged and
published as SSE event `kafka` (`{status, since, checkedAt}`) on `/api/chat/stream`.

Why a write and not metadata: metadata (cluster description, ISR) can still be served
after the KRaft controller quorum is lost, so only a real write proves that Kafka accepts
messages. With one of three brokers down, writes still succeed and the status stays `UP`;
with two down, writes are refused and the status becomes `DOWN`. The browser then shows
that messages are delayed; sending is not disabled.

The probe is not a Spring health indicator: `/actuator/health` (and the Kubernetes
liveness and readiness probes) do not depend on Kafka. `management.endpoints` exposes
only `health`.

Known limit: each replica runs its own probe, so the indicators of different replicas may
briefly disagree. The scheduler pool has 2 threads so a probe blocked on Kafka timeouts
does not delay the SSE heartbeat. If the probe is disabled, `/api/chat/kafka-status`
reports `UNKNOWN`.

| Env var | Default | Meaning |
| --- | --- | --- |
| `KAFKA_HEALTH_ENABLED` | `true` | Enables the probe (Spring relaxed binding of `kafka-health.enabled`; not a placeholder in `application.yml`) |

Other `kafka-health.*` properties (`interval`, `timeout`, `topic`, `replication-factor`,
`min-insync-replicas`, `failures-before-down`) are set in `application.yml`.

#### Interfaces

`GET /api/chat/kafka-status` (public) and SSE event `kafka`. Writes to Kafka topic
`poc.health.v1`.

#### Data read and written

No database access. Keeps the state in memory per replica.

#### Relevant files

- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/kafka/KafkaWriteProbe.kt`: scheduled write probe, topic creation
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/kafka/KafkaHealthState.kt`: debounced state
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/kafka/KafkaHealthProperties.kt`: settings
- `services/message-persistence/src/test/kotlin/no/thurmann/messagepoc/kafka/KafkaWriteProbeTest.kt`: probe tests

### Serving the frontend

`services/message-persistence/build.gradle.kts` declares `runtimeOnly(project(":frontend"))`.
The `frontend` Gradle project builds the React app with Vite (`viteBuild`, output in the
`build/vite` directory of `frontend/`), and `frontend/build.gradle.kts` copies that output into its jar
under `static/` (`processResources`). Because the `message-persistence` jar contains the
frontend module's jar, Spring Boot serves the UI from `classpath:/static` at `/`, and the
UI, REST APIs and SSE streams share one origin (no CORS needed for them). The static paths
are public in `SecurityConfig`, and the CSP header (above) is added at runtime by the
service, not baked into the HTML. Posting messages goes to `message-api`, whose base URL
comes from `/api/config` (`MESSAGE_API_BASE_URL`; empty means same origin). The
`springBoot.buildInfo` setting in the service build writes the version shown by
`/api/config`. The frontend itself is described in the [frontend chapter](#frontend-live-chat-and-google-sign-in).

Relevant files: `services/message-persistence/build.gradle.kts`, `frontend/build.gradle.kts`.

## message-audit

### Purpose

An audit trail of every outcome, independent of the database. It writes one structured JSON log
line per result; the logs flow to Loki and are read by the admin audit panel (see the
observability chapter). It has no database and no HTTP API beyond health (port `SERVER_PORT`,
default 8082).

### Behavior and important logic

`MessageAuditResultListener` (group `message-audit-v1`) subscribes to both
`poc.messages.results.v1` and `poc.messages.submitted.v1-dlt` and dispatches on the event class:

- `MessageValidated`: logs `Message result received` with `result=VALIDATED`.
- `MessageRejected`: same with `result=REJECTED` and `reason`.
- `MessageSubmitted` on the submitted DLT (default handler): logs with `result=DLT`, the score if
  present, and the whole event as `data`.
- Anything else from another topic: error log `Received unsupported message result type`.

Logged fields for validated/rejected: `eventId`, `eventType`, `causationId`, `messageId`,
`correlationId`, `result`, `reason`, `text`, `profanityScore`, `authorHandle`, `topic`,
`partition`, `offset`. The text is logged in full.

The audit service does not deduplicate. A resent message, or a redelivered record, is logged
again, so the same `messageId` can appear several times, unlike the database where the first
result wins. `message-audit` is therefore the complete record of what the pipeline emitted.

Errors: `KafkaErrorHandlingConfiguration` retries twice, 1 s apart, then publishes a failed
record from `poc.messages.results.v1` to `poc.messages.results.v1-dlt`. A failure on the
submitted DLT is logged and skipped (no republish). See the dead-letter handling chapter.

### Interfaces

Kafka in: `poc.messages.results.v1`, `poc.messages.submitted.v1-dlt`. Kafka out: only
`poc.messages.results.v1-dlt` (error handler). HTTP: `/actuator/health`.

### Data read and written

Reads events; writes log lines to standard output (JSON, with `service`, `environment`,
`instanceId` added). No persistent state.

### Dependencies

Kafka, the `contracts` module, the log pipeline (Alloy, Loki) for downstream use.

### Relevant files

- `services/message-audit/src/main/kotlin/no/thurmann/messagepoc/audit/MessageAuditResultListener.kt` - listener and log fields
- `services/message-audit/src/main/kotlin/no/thurmann/messagepoc/audit/KafkaErrorHandlingConfiguration.kt` - retry and results DLT
- `services/message-audit/src/main/resources/application.yml` - settings

## Dead-letter handling

### Purpose

Messages that cannot be processed normally are parked on dead-letter topics (DLTs) instead of
blocking the partition or being lost. There are two DLTs, with different owners and meanings.

### Behavior and important logic

```mermaid
flowchart LR
    S[poc.messages.submitted.v1] --> V[validation-service]
    V -->|score <= 0.95| R[poc.messages.results.v1]
    V -->|score > 0.95, or failure after 3 attempts| SD[poc.messages.submitted.v1-dlt]
    R --> P[message-persistence]
    R --> A[message-audit]
    SD --> P
    SD --> A
    P -->|failure after 3 attempts| RD[poc.messages.results.v1-dlt]
    A -->|failure after 3 attempts| RD
```

| DLT | Written when | Written by | Consumed by |
| --- | --- | --- | --- |
| `poc.messages.submitted.v1-dlt` | Score above the DLT threshold (`> 0.95`) | `MessageValidationListener` directly, after setting `profanityScore` | `message-persistence` (`DltListener`), `message-audit` |
| `poc.messages.submitted.v1-dlt` | Technical failure while handling a submitted record: Jev unavailable, missing `TYPESAFE_API_KEY`, bad Jev response, Kafka send failure, `__FORCE_DLT__` | Error handler of `validation-service` (`DeadLetterPublishingRecoverer`), after 2 retries 1 s apart (3 attempts) | same |
| `poc.messages.results.v1-dlt` | `message-persistence` or `message-audit` fails on a record from `poc.messages.results.v1` (for example a database error that persists) | Error handler of each failing service, after 2 retries 1 s apart | nobody; inspect in Kafbat UI |

Rules:

- Both error handlers use `DefaultErrorHandler(FixedBackOff(1000 ms, 2))`. The DLT record keeps
  the key (`messageId`) and goes to the same partition number as the source record. The
  recovered record is the original one (with Spring's exception headers).
- Failures while consuming the submitted DLT itself (in `message-persistence` or
  `message-audit`) are never republished. `resultsDltDestination` returns a destination only for
  records from `poc.messages.results.v1`; for others the handler logs and skips the record after
  the retries, so a bad DLT record cannot loop.
- A record that fails deserialization is not wrapped by an `ErrorHandlingDeserializer` in any
  service, so it is not routed to a DLT by these handlers.

Score-based versus technical DLT records: both are `MessageSubmitted` events on the same topic.
They differ only in `profanityScore`. The score-based record has it set (copy made by the
listener); the technical record is the original submitted event, so the score is null.
`message-persistence` turns each into a `message_result` row with status `DLT` via
`MessageResult.fromDlt`:

- score present: `reason = "PROFANITY_SCORE_ABOVE_DLT_THRESHOLD (score=<score>)"`;
- score null: `reason = "PROCESSING_FAILURE"`.

Strike handling (details in the `message-persistence` chapter): a score-based `DLT` row is
always a strike, like `REJECTED`. A technical `DLT` row is a strike only when
`MODERATION_TECHNICAL_DLT_COUNTS_AS_STRIKE` is `true`; the default is `false` (so an outage of
Jev or a missing API key does not ban users). With `true`, an outage would dead-letter every
message and ban users after the ban threshold. The decision is `ModerationPolicy.countsAsStrike`.
DLT rows are not shown in the public chat; they appear in the admin moderation log.

`message-audit` logs the submitted-DLT events with `result=DLT`.

Known limit: `message-persistence` keeps the first result stored per `messageId` and ignores later
ones. If one copy of a resent message ends in the technical DLT (for example during a Jev outage)
before another copy is validated, the `DLT` row wins and the message shows as removed. Likewise a
copy with a different `eventId` but the same `messageId` never adds a strike.

To force the technical path locally, send the text `__FORCE_DLT__` (for example
`./sendmessage.sh "__FORCE_DLT__"`).

### Interfaces

Kafka topics `poc.messages.submitted.v1-dlt` and `poc.messages.results.v1-dlt`, consumer
`DltListener` in `message-persistence` (group `message-persistence-v1`).

### Data read and written

Reads and writes only Kafka records, except that `DltListener` leads to a `message_result` row
with status `DLT`, a `strike` flag and `strikes_after`, and a `chat_events` notification.

### Dependencies

Spring Kafka `DefaultErrorHandler` and `DeadLetterPublishingRecoverer`, the `contracts` topic
names, `message-persistence` moderation.

### Relevant files

- `services/validation-service/src/main/kotlin/no/thurmann/messagepoc/validation/KafkaErrorHandlingConfiguration.kt` - submitted DLT recovery
- `services/validation-service/src/main/kotlin/no/thurmann/messagepoc/validation/MessageValidationListener.kt` - score-based DLT publish
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/persistence/KafkaErrorHandlingConfiguration.kt` - results DLT, skip rule
- `services/message-audit/src/main/kotlin/no/thurmann/messagepoc/audit/KafkaErrorHandlingConfiguration.kt` - results DLT, skip rule
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/moderation/DltListener.kt` - consumes the submitted DLT
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/persistence/MessageResult.kt` - `fromDlt`, reasons
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/moderation/ModerationPolicy.kt` - `countsAsStrike`

## Frontend: live chat and Google sign-in

### Purpose

The chat UI is a React 19 and TypeScript (strict) single-page app in `frontend/`, built
with Vite 8. It shows the public chat, lets a user sign in with Google, choose a
handle and send messages, and gives admins a moderation view. The production build is
packaged into the `message-persistence` jar, which serves it on the same origin as the
`/api/**` endpoints. The app has no router and no UI framework beyond React.

### Behavior and important logic

#### Architecture

- **Headless core** (`frontend/src/core`): `store.ts` is a minimal immutable store
  (`get`, `set(updater)`, `subscribe`; an updater that returns the same reference is a
  no-op). `state.ts` defines `AppState` (config, `conn`, `auth`, `lines`, `draft`,
  `ban`, `presence`, `admin`, `dialog`). `deps.ts` is the seam to the outside world
  (fetch, clock, timers, `sessionStorage`, `confirm`, Google object, script loader,
  UUID); tests inject fakes, `browserDeps` reads the globals at call time.
  `app.ts` `createApp(deps)` wires the services and returns `{store, actions, start}`.
  `ctx.ts` is the context object shared by all services; services reach each other
  lazily through it.
- **Feature services** (`frontend/src/features`): `session`, `gis`, `sender`,
  `chatFeed`, `connection`, `presence`, `ban`, `admin`, `handleDialog`. They hold all
  logic and write to the one store.
- **Selectors** (`frontend/src/core/selectors.ts`): pure functions that derive what the
  DOM shows (connection text, composer state, user rows, moderation cards, log rows).
- **UI** (`frontend/src/ui`): React components read the store through selectors
  (`AppContext.tsx` provides `useAppState` and `useActions`) and call `actions`; they
  hold no business logic.
- **Bootstrap** (`frontend/src/main.tsx`): creates the app, renders synchronously with
  `flushSync` (so `#gsi-button` exists before Google renders into it), registers
  `pageshow`, then calls `app.start()`.
- **Start order** (`app.start`): `GET /api/config` (failure keeps defaults), start the
  public chat stream, load the saved token, initialise Google Identity Services (GIS),
  resume the saved session if there is one, then `syncMe`.
- `syncMe` applies the side effects of the current auth state: warning banner, ban
  countdown, admin stream and tab (admins only), presence (only once the user has a
  handle).

#### Google sign-in and session

- `/api/config` returns `googleClientId`, `messageApiBaseUrl` and `version`. Without a
  client ID the UI shows the notice "Set GOOGLE_CLIENT_ID to enable sign-in". A script
  load failure shows "Could not load Google sign-in.".
- `features/gis.ts` loads `https://accounts.google.com/gsi/client` and calls
  `initialize({client_id, callback, auto_select: true})` and `renderButton`. The login
  button is shown only when GIS is ready and the user is not signed in.
- The Google ID token (a JWT) is the credential: it is sent as `Authorization: Bearer`
  and kept in `sessionStorage` under key `idToken` (`lib/storage.ts`, `TOKEN_KEY`). It
  is per tab and survives a reload. Storage failures are swallowed (the app works
  without storage).
- Expiry: `lib/jwt.ts` reads `exp` from the unverified payload only to time a silent
  renewal; the server alone decides validity. Renewal starts 5 minutes before expiry
  (capped to the `setTimeout` maximum) by calling `google.accounts.id.prompt()`. A
  renewal times out after 8 s, and a "not displayed" or "skipped" moment counts as
  failure. Concurrent renewals share one promise.
- `api/client.ts` `authedFetch`: on a 401 with a token present it tries one silent
  renewal and repeats the request once. A request that still gets 401, or whose renewal
  failed, ends in sign-out (`/api/me`, presence poll and heartbeat, admin log, sender,
  handle dialog, SSE).
- Sign-out (`session.signOut`): stops every in-flight send (they stay in the log as
  unconfirmed, so a retry can never post with another user's token), sends
  `DELETE /api/me/presence` (`keepalive`) when presence was running, stops presence and
  the admin stream, clears the token and profile, and calls `disableAutoSelect()`.
  Closing a tab sends no `DELETE`; the server drops the user when the online window
  expires.
- After sign-in `GET /api/me` loads the profile (handle, admin flag, strikes,
  thresholds, active ban). The warning banner shows "You have N flagged messages."
  and, for non-admins, the ban threshold. A user without a handle gets the handle
  dialog.

#### Handle dialog

`features/handleDialog.ts` and `ui/HandleDialog.tsx` (native `<dialog>`). The handle
must match `^[A-Za-z0-9_]{3,20}$` (`lib/handle.ts`); the check runs on the trimmed input
before `PUT /api/me/handle` and on failure shows "Use 3-20 letters, digits or
underscores.". Server answers: 200 closes the dialog and reloads the profile; 401 signs
out; 400 "Invalid handle."; 409 "That handle is taken (or you already have one)."; other
statuses show the HTTP status; a network error shows "Network error. Try again.". The
dialog can be cancelled; the composer stays disabled with the placeholder "Choose a
handle to chat" until a handle exists. The handle cannot be changed later.

#### Sending messages

`features/sender.ts` (with `lib/uuid.ts`, `lib/retry.ts`, `api/client.ts`).

- The composer is enabled only with a token, a profile, a handle and no active ban. It
  is not disabled while Kafka is `DOWN`; only the placeholder changes. Input is limited
  to 500 characters and trimmed.
- Each message gets a client-generated `messageId` (`crypto.randomUUID`, with a v4
  fallback). The line is added at once with status "checking…" and registered as
  pending before the POST, so a stream result that beats the HTTP response still
  resolves it. The POST is `POST {messageApiBaseUrl}/api/messages` with
  `{text, messageId}`.
- `202`: the line stays "checking…" until the stream or history delivers a `message`
  (line resolved) or `removed` (line marked failed with "not posted · flagged by
  moderation", and the profile is refreshed for strikes).
- Unknown outcome: `503` with `status: "UNCONFIRMED"`, any other 5xx, or a network error.
  The line shows "not confirmed yet – retrying…" and the same `messageId` is sent
  again. The delay is `Retry-After` clamped to 3..30 s (default 5 s), or a fixed 5 s
  after a network error. At most 6 attempts (`MAX_ATTEMPTS`). With the server's 5 s
  send timeout and `Retry-After: 5` this is about 55 s, "about a minute". After the
  last attempt the line shows "not confirmed – it may still appear" and stays
  registered, so a late result still resolves it. Because `message-persistence` stores
  only the first result per `messageId`, a resend never creates a second message.
- Definite failure removes the line and restores the text to the draft (when the draft
  is empty or this was the first attempt):
  - `401`: sign out and show "Your session expired. Please sign in again.".
  - `403` with `error: "BANNED"`: start the ban countdown from `bannedUntil` /
    `remainingSeconds`.
  - `409` with `error: "HANDLE_REQUIRED"`: open the handle dialog.
  - `503` with `error: "UNAVAILABLE"`: "Service temporarily unavailable. Please try
    again.".
  - Any other 4xx: "Could not send message (HTTP n).".
- If the user resubmits the same text after a definite failure, the earlier `messageId`
  is reused (unless it is already pending or known).
- Ban display (`features/ban.ts`): a 1 s countdown to the ban end ("You are temporarily
  banned from posting. Time remaining: …"), cleared when it elapses.

#### Live streams and chat feed

- `sse/stream.ts` is a fetch-based SSE client (`startSse`). `EventSource` is not used
  because it cannot send an `Authorization` header (the admin stream needs it) and cannot
  tell 401 from 403. `sse/parser.ts` is an incremental `text/event-stream` parser (CR,
  LF, CRLF; comments ignored; multi-line `data:`; events whose data is not valid JSON
  are dropped).
- Reconnect: after the stream ends or fails, wait and retry. The delay starts at 1 s,
  doubles per failure up to 30 s, and resets to 1 s once a stream opens. A 401 on an
  authenticated stream triggers one silent renewal and an immediate retry; if that fails
  the user is signed out. A 403 on the admin stream is final: no reconnect, and the
  admin UI is hidden (`isAdmin` set to false locally).
- The stream is opened first and `afterConnect` then loads the data, so results
  committed in the gap are not lost: `GET /api/chat/history?limit=100` and
  `GET /api/chat/kafka-status` for the public stream, and
  `GET /api/admin/moderation-log?limit=200` for the admin stream. The same reload runs
  on a server `resync` event (sent by the server after it reconnects its database
  notification listener).
- Public stream `/api/chat/stream` (no auth) events: `message` and `removed` go to
  `chatFeed`, `kafka` updates the Kafka status, `resync` reloads history. The admin
  stream `/api/admin/stream` (bearer) delivers `moderation` (new card and log row) and
  `resync`.
- `features/chatFeed.ts` de-duplicates by `messageId` (a `seen` set), so history, stream
  and own sends never produce two lines. A `removed` event for an unseen id becomes a
  system line "A message from <handle> was removed by moderation.". Admin rows are
  de-duplicated by `messageId:status`, newest first.
- Connection indicator (`connView`): `offline` before the first connection result,
  `reconnecting…` while the stream is down, `live · Kafka unavailable, messages delayed`
  (warning style) while the stream is up and the Kafka status is `DOWN`, otherwise
  `live`. A version label `v<version>` shows when `/api/config` supplied one.

#### Presence and users pane

`features/presence.ts`, `ui/UsersPanel.tsx`. Presence starts once the user has a handle.

- `POST /api/me/presence` immediately and then every 30 s (`HEARTBEAT_MS`); the response
  may carry an active ban, which starts the countdown. A `pageshow` event with
  `persisted` (back/forward cache restore) sends a heartbeat again.
- `GET /api/users/online` after the first heartbeat and then every 15 s. A 1 s tick
  runs only while some listed user is banned, to refresh "banned · 1m 5s" labels.
- Admins see a Ban button on every non-admin, non-self, non-banned user. After a
  `confirm()` (which names the ladder "1 min, 5 min, 30 min, …"), the UI posts
  `POST /api/admin/users/ban` with `{handle}`. Errors: 403 "You are not allowed to ban
  users.", 404 "@handle no longer exists.", 409 `CANNOT_BAN_ADMIN` "Admins cannot be
  banned.", 409 `ALREADY_BANNED` "@handle is already banned.". A generation counter
  discards responses that arrive after presence was stopped.
- Admin view (`ModerationRail.tsx`, `LogView.tsx`): a Chat / Admin log tab switch, a
  moderation rail of cards (handle, status pill, text truncated to 120 characters,
  "score 0.12 · strike n / threshold", ban end), a full moderation table (time, user,
  handle, status, score, text, reason, strikes, ban), and a "Load audit logs" button that
  fetches `GET /api/audit-logs` and lists the first 30 entries.

#### Theme and Content-Security-Policy

- Pre-paint theme: `src/theme/prepaint.ts` is a classic script (an IIFE, excluded from
  the app tsconfig and checked by `tsconfig.theme.json`). The Vite plugin
  `build-tools/themeScript.ts` transpiles it with TypeScript to ES2017 and emits it as
  `/theme.js` in the build (served from memory by the dev server). `index.html` loads it
  first in `<head>`, so `data-theme` on `<html>` is set before first paint: saved
  `localStorage["theme"]` (`light` or `dark`), else the OS `prefers-color-scheme`.
  `ThemeToggle.tsx` flips the attribute and saves the choice (`theme/theme.ts`).
- CSP: `build-tools/csp.ts` exports a static policy used only by `vite preview` (header
  `Content-Security-Policy`), so the Playwright suite runs under the same policy the
  server sends. The real policy is produced at runtime by `contentSecurityPolicy()` in
  `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/auth/SecurityConfig.kt`,
  which also adds the configured `messageApiBaseUrl` to `connect-src`. The two are
  "kept in sync" by comment only. The policy uses no hashes and no nonces: scripts are
  `'self'` plus `https://accounts.google.com/gsi/client`, which is why `theme.js` is an
  external file and not an inline script. Other directives: `frame-src` and `connect-src`
  allow `https://accounts.google.com/gsi/`, `style-src` allows `'unsafe-inline'` and
  Google's style URL, `img-src 'self' data: https:`, `object-src 'none'`,
  `base-uri 'self'`.

### Interfaces

Backend endpoints the frontend calls (contracts are described in the chapters of the
owning services):

| Service | Endpoint | Used for |
| --- | --- | --- |
| message-api | `POST /api/messages` (at `messageApiBaseUrl`) | send a message |
| message-persistence | `GET /api/config` | client ID, message-api base URL, version |
| message-persistence | `GET /api/chat/history`, `GET /api/chat/stream`, `GET /api/chat/kafka-status` | public feed (no auth) |
| message-persistence | `GET /api/me`, `PUT /api/me/handle` | profile, choose handle |
| message-persistence | `POST /api/me/presence`, `DELETE /api/me/presence`, `GET /api/users/online` | heartbeat, sign-out, users pane |
| message-persistence | `GET /api/admin/stream`, `GET /api/admin/moderation-log`, `POST /api/admin/users/ban`, `GET /api/audit-logs` | admin features |

`messageApiBaseUrl` may be empty; the base is then the page's own origin, and the
trailing slash is trimmed. Types in `src/api/types.ts` mirror the Kotlin DTOs of
`message-persistence`; instants are ISO-8601 strings.

NPM scripts (`frontend/package.json`, Node 24 or newer): `dev`, `build`, `preview`,
`typecheck`, `test`, `e2e`, `e2e:smoke`.

### Data read and written

- `sessionStorage["idToken"]`: the Google ID token (written on sign-in and renewal,
  removed on sign-out).
- `localStorage["theme"]`: `light` or `dark`.
- No other client persistence. Chat history, profile and presence are held in the
  in-memory store and reloaded from the backend.
- The app never reads or writes Kafka or the database directly.

### Dependencies

- Runtime: `react` and `react-dom` 19; Google Identity Services script from
  `accounts.google.com`.
- Tooling: Vite 8 with `@vitejs/plugin-react`, TypeScript 5.9, Vitest 4 with jsdom and
  Testing Library, Playwright (Chromium).
- Build integration: the Gradle `node-gradle` plugin downloads Node 24.15.0 and runs
  `npm ci` (`frontend/build.gradle.kts`).
- Backends: `message-persistence` (same origin, serves the UI) and `message-api`
  (sends).

### Build, dev server and tests

- **Build output.** `vite build` writes to `build/vite` (inside `frontend/`) (`base: '/'`, assets
  in `assets/`, no source maps, no module-preload polyfill). The Gradle task
  `:frontend:viteBuild` runs it (cached). `frontend/build.gradle.kts` is a `java`
  module whose `processResources` copies the output into `static/`; the
  `message-persistence` module has `runtimeOnly(project(":frontend"))`
  (`services/message-persistence/build.gradle.kts`), so the UI is served from
  `classpath:/static`. `SecurityConfig.kt` permits `/`, `/index.html`, `/theme.js` and
  `/assets/**` without authentication.
- **Dev server.** `npm run dev` in `frontend/` serves <http://localhost:5173> (the Vite
  default) and proxies `/api` to `http://localhost:8083` (`vite.config.ts`). Google
  sign-in needs that origin in the OAuth client's authorized JavaScript origins.
  `/api/config` returns the configured `messageApiBaseUrl`, so sending from the dev
  server needs the dev origin in message-api's `CORS_ALLOWED_ORIGINS`.
- **Type checking.** `npm run typecheck` runs four `tsc` projects: `tsconfig.json` (app,
  JSX, excludes `src/theme/prepaint.ts`), `tsconfig.node.json` (`vite.config.ts` and
  `build-tools`), `tsconfig.theme.json` (the classic pre-paint script, ES2017, no
  module) and `tsconfig.e2e.json` (`e2e` and the Playwright configs). All are `strict`
  with `noUncheckedIndexedAccess`. Gradle `check` depends on `typecheck` and `unitTest`.
- **Unit and component tests** (Vitest, jsdom): `src/**/*.test.{ts,tsx}` and
  `build-tools/**/*.test.ts`, with JUnit output in `build/test-results/vitest`. Services
  are tested headless through `createApp(fakeDeps)`: `src/test/fakes.ts` (fake fetch,
  SSE stream, Google, memory storage, controllable clock and timers),
  `src/test/harness.ts` (boot helpers, fake JWT) and `src/test/setup.ts` (jsdom
  `<dialog>` and storage polyfills). Components are tested with Testing Library.
- **Playwright e2e** (`frontend/e2e/*.spec.ts`, `npm run e2e`, Gradle
  `:frontend:e2eTest`): runs against `vite preview` of the production build on
  `127.0.0.1:4173` with the real CSP header, so a CSP violation fails a test. The
  backend is mocked: `e2e/support/mockApi.ts` answers every `/api/**` request through
  `page.route` and fails the test on unhandled requests; `fakeStreams.ts` replaces
  `fetch` for the two SSE endpoints with controllable streams; `fakeGoogle.ts` serves a
  fake GIS script; `fixtures.ts` and `token.ts` wire them together. Specs cover
  sign-in and handle, sending and retry, rejection, ban, admin, connection states,
  anonymous view, SSE network behaviour and theme. Chromium is installed by the Gradle
  task `installPlaywrightBrowsers`. The e2e task is not part of `./gradlew build`; CI
  runs it as a separate job.
- **Smoke test** (`playwright.smoke.config.ts`, `e2e/smoke/stack.spec.ts`,
  `npm run e2e:smoke`): runs against a real running stack at `SMOKE_BASE_URL` (default
  `http://localhost:8083`). It checks that the packaged page boots under the real CSP
  without console errors (apart from Google's), that history lines render, that the
  indicator reads `live…`, and that the composer is disabled when signed out. Signing
  in is not covered.

### Relevant files

| Path | Role |
| --- | --- |
| `frontend/src/main.tsx` | bootstrap, synchronous render, `pageshow` |
| `frontend/src/core/` | store, state, ctx, deps, selectors, `createApp` |
| `frontend/src/features/session.ts`, `gis.ts` | token, renewal, sign-out, Google sign-in |
| `frontend/src/features/sender.ts` | send, retry, pending lines |
| `frontend/src/features/connection.ts`, `chatFeed.ts`, `admin.ts` | streams, history, feed, admin log |
| `frontend/src/features/presence.ts`, `ban.ts`, `handleDialog.ts` | presence, ban countdown, handle |
| `frontend/src/sse/parser.ts`, `stream.ts` | SSE parser and fetch-based client |
| `frontend/src/api/client.ts`, `types.ts` | authed fetch, DTO types |
| `frontend/src/lib/` | `jwt`, `storage`, `retry`, `uuid`, `handle`, `format` helpers |
| `frontend/src/ui/` | React components |
| `frontend/src/theme/prepaint.ts`, `theme.ts` | pre-paint script and theme helpers |
| `frontend/build-tools/themeScript.ts`, `csp.ts` | Vite plugin for `theme.js`, preview CSP |
| `frontend/vite.config.ts`, `frontend/index.html` | build, dev proxy, preview, Vitest config |
| `frontend/build.gradle.kts` | Gradle tasks, packaging into the jar |
| `frontend/playwright.config.ts`, `frontend/playwright.smoke.config.ts` | e2e and smoke config |
| `frontend/e2e/` | Playwright specs and support (mock API, fake Google, fake streams) |
| `frontend/src/test/` | Vitest harness and fakes |

## Observability

### Purpose

Every application writes structured JSON logs to standard output. In the local
Compose environment these logs flow through Grafana Alloy into Loki, where
Grafana searches them. Kafka stays the event record; Loki is the diagnostic
record. A consumed Kafka event is not removed by log retention, and a log line
is not removed by a consumer committing its offset.

### Behavior and important logic

```mermaid
flowchart LR
    A[message-api<br/>validation-service<br/>message-persistence<br/>message-audit] -->|JSON on stdout| D[Docker json-file logs]
    D --> AL[Grafana Alloy]
    AL -->|push| L[(Loki)]
    G[Grafana] -->|LogQL| L
    P[message-persistence<br/>/api/audit-logs] -->|query_range| L
```

- **JSON format.** Each service sets `logging.structured.json.add` in its
  `application.yml` with `service` (`spring.application.name`), `environment`
  (`DEPLOYMENT_ENVIRONMENT`, default `local`) and `instanceId` (`INSTANCE_ID`,
  else `HOSTNAME`, else `local`). The JSON layout itself is Spring Boot's
  structured logging, switched on with `LOGGING_STRUCTURED_FORMAT_CONSOLE=logstash`
  (set in `compose.yaml` and `deploy/kubernetes/configmap.yaml`). Without that
  variable (for example `bootRun`), logs are plain text. There is no
  `logback-spring.xml`.
- **Per-message fields are key-values, not MDC.** The code does not use MDC.
  Listeners and `MessageController` log with the SLF4J fluent API
  (`logger.atInfo().addKeyValue(...)`), which Spring's JSON layout writes as
  top-level JSON fields: `eventId`, `eventType`, `messageId`, `correlationId`,
  `causationId` (consumers), `result`, `reason`, `profanityScore`, and Kafka
  `topic`, `partition`, `offset` (`message-api`, `message-persistence`,
  `message-audit`). `validation-service` uses `sourceTopic`/`sourcePartition`/
  `sourceOffset` and `targetTopic`/`targetPartition`/`targetOffset`.
  `message-persistence` and `message-audit` also log the message `text`;
  `message-audit` additionally logs `authorHandle`.
- **What message-audit logs.** `message-audit` consumes both `poc.messages.results.v1` and
  `poc.messages.submitted.v1-dlt`; DLT records are logged with `result=DLT`
  (`MessageAuditResultListener.kt`).
- **Log lines used as data.** `message-audit` writes the line "Message result
  received" for `VALIDATED` and `REJECTED` and "Received DLT event on type=..."
  for the submitted DLT (`result=DLT`). `message-persistence` queries Loki for
  exactly these messages; changing either side breaks `/api/audit-logs`
  (`AuditLogController.kt`, `MessageAuditResultListener.kt`).
- **Collection.** Compose gives the four application containers a `json-file`
  log driver with `max-size: 10m`, `max-file: "3"`. Alloy
  (`observability/alloy/config.alloy`) discovers containers through the Docker
  socket (refresh 5 s) and keeps only those in the Compose project `message-poc`
  whose service is `message-api`, `validation-service`, `message-persistence` or
  `message-audit` (message-audit is included). It sets labels `service`
  (Compose service), `container` and `environment=local`, and pushes to
  `http://loki:3100/loki/api/v1/push`. Alloy runs with `--storage.path=/var/lib/alloy/data`
  on the `alloy-data` volume, so read positions survive restarts. Applications
  started with Gradle (`bootRun`) are not collected.
- **Labels versus fields.** Only low-cardinality values are Loki labels
  (`environment`, `service`, `container`). `correlationId`, `messageId`,
  `eventId`, partition and offset stay JSON fields, parsed at query time with
  `| json`, so streams do not multiply per message.
- **Retention.** `observability/loki/config.yml` sets a single-node Loki
  (filesystem storage, TSDB schema v13, no auth) with
  `retention_period: 168h` (7 days) and the compactor enabled.
  `docker compose down --volumes` deletes the retained logs.
- **Grafana.** Provisioned datasource `Loki` (`uid: loki`, default, not
  editable) pointing at `http://loki:3100`
  (`observability/grafana/provisioning/datasources/loki.yml`). Compose enables
  anonymous access with the `Viewer` role, hides the login form and lets viewers
  edit (so Explore works); the port is published on `127.0.0.1:3000` only.
- **Azure variant.** The optional overlay in `deploy/azure/loki/` runs Loki,
  Alloy (Kubernetes pod discovery of the same four apps) and Grafana in the
  namespace; the app is pointed at it with `LOKI_URL`.

### Interfaces

- Grafana at `http://localhost:3000` (Explore, Loki datasource); Alloy UI at
  `http://localhost:12345`; Loki at `http://localhost:3100` (`/ready`,
  `/loki/api/v1/query_range`).
- `GET /api/audit-logs` (admin) in `message-persistence`: queries Loki
  `{service="message-audit"} |~ "..."` for the last 24 hours, limit 50, newest
  first. Returns `502` if Loki is unreachable. See
  [message-persistence](#message-persistence).
- Example queries (README "Search centralized logs"):
  `{environment="local", service="message-persistence"} | json` and
  `{environment="local"} | json | correlationId="<id>"`.

### Data read and written

Writes: container stdout (Docker log files), Alloy positions (`alloy-data`),
Loki chunks and index (`loki-data`), Grafana state (`grafana-data`). Reads:
`message-persistence` reads Loki through HTTP.

### Dependencies

Docker socket (read-only mount into Alloy), Loki 3.7.0, Alloy 1.18.0, Grafana
13.2.0 (versions from `compose.yaml`), `LOKI_URL` for `message-persistence`.

### Relevant files

- `observability/alloy/config.alloy`: container discovery, labels, push to Loki.
- `observability/loki/config.yml`: storage and 7-day retention.
- `observability/grafana/provisioning/datasources/loki.yml`: datasource.
- `compose.yaml`: log driver, `LOGGING_STRUCTURED_FORMAT_CONSOLE`, Loki, Alloy, Grafana.
- `services/message-api/src/main/resources/application.yml`: `logging.structured.json.add` (same block in every service).
- `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/chat/AuditLogController.kt`: Loki query.
- `deploy/azure/loki/loki.yaml`, `deploy/azure/loki/kubernetes.alloy`, `deploy/azure/loki/grafana.yaml`: Azure Loki, Alloy and Grafana manifests.

## Configuration

Spring Boot reads each setting from `application.yml` with the default shown;
an environment variable of the same name overrides it. Set variables in `.env`
(Compose reads it; see `.env.example`) or, for Kubernetes, in
`deploy/kubernetes/configmap.yaml` (patched per overlay, for example
`deploy/azure/kustomization.yaml`). `TYPESAFE_API_KEY`, `DB_PASSWORD` and
`SPRING_KAFKA_PROPERTIES_SASL_JAAS_CONFIG` come from the Kubernetes secret
`message-poc-secrets` (platform secret manager). The Google client ID is public
and safe to commit in deployment config; only `.env` stays local. Defaults apply
when a variable is unset. In the Kubernetes ConfigMap the empty values
`CORS_ALLOWED_ORIGINS` and `MESSAGE_API_BASE_URL` mean same-origin through the
Ingress.

| Variable | Used by | Default | Purpose |
| --- | --- | --- | --- |
| `GOOGLE_CLIENT_ID` | message-api, message-persistence | empty (all tokens rejected, a warning is logged) | OAuth Web client ID; required audience of Google ID tokens; also sent to the frontend by `/api/config` |
| `CORS_ALLOWED_ORIGINS` | message-api | `http://localhost:8083` (Compose also sets it); empty in Kubernetes | Comma-separated browser origins allowed to call `POST /api/messages`; empty means no CORS |
| `ADMIN_EMAILS` | message-persistence | see `services/message-persistence/src/main/resources/application.yml` | Comma-separated admin emails, inserted into `admin_user` at startup |
| `MESSAGE_API_BASE_URL` | message-persistence | empty (same origin); `http://localhost:8080` in Compose | Message API base URL sent to the frontend by `/api/config`; also added to the CSP `connect-src` |
| `MODERATION_WARNING_THRESHOLD` | message-persistence | `3` | Strikes that trigger a warning |
| `MODERATION_BAN_THRESHOLD` | message-persistence | `6` | Strikes that trigger a ban |
| `MODERATION_BAN_LADDER` | message-persistence | `1m,5m,30m,2h,12h,24h` | Ban durations by step; the last step repeats |
| `MODERATION_ESCALATION_WINDOW` | message-persistence | `1d` | Window after a ban in which the next ban escalates |
| `MODERATION_TECHNICAL_DLT_COUNTS_AS_STRIKE` | message-persistence | `false` | Whether technical DLT failures (no score) count as strikes. **Warning:** if `true`, a missing `TYPESAFE_API_KEY` or a Jev outage sends every message to the DLT and bans users after 6 messages |
| `PRESENCE_ONLINE_WINDOW` | message-persistence | `90s` | How recent a heartbeat must be for a user to count as online (must be positive) |
| `KAFKA_HEALTH_ENABLED` | message-persistence | `true` | Runs the Kafka write probe behind the chat's connection status; `false` turns it off. Spring relaxed binding of `kafka-health.enabled` |
| `MODERATION_REJECT_THRESHOLD` | validation-service | `0.65` | Jev probability above which a message is rejected |
| `MODERATION_DLT_THRESHOLD` | validation-service | `0.95` | Jev probability above which a message goes to the DLT |
| `TYPESAFE_API_KEY` | validation-service | empty (scoring fails, so messages go to the DLT) | TypeSafe API key for Jev; secret |
| `TYPESAFE_API_URL` | validation-service | `https://api.typesafe.ai/v1/systemone` | Jev endpoint |
| `KAFKA_BOOTSTRAP_SERVERS` | all four services | `localhost:9092` (Compose: `kafka-1:29092,kafka-2:29092,kafka-3:29092`; Kubernetes: `message-poc-kafka-bootstrap:9092`) | Kafka bootstrap servers |
| `JDBC_URL` | message-api, message-persistence | `jdbc:postgresql://${DB_HOST}:${DB_PORT}/${DB_NAME}` | Full JDBC URL; wins over the parts below (set in Kubernetes) |
| `DB_HOST` | message-api, message-persistence | `localhost` (Compose: `postgres`) | PostgreSQL host |
| `DB_PORT` | message-api, message-persistence | `5432` | PostgreSQL port |
| `DB_NAME` | message-api, message-persistence | `message_poc` | Database name |
| `DB_USER` | message-api, message-persistence | `message_poc` | Database user |
| `DB_PASSWORD` | message-api, message-persistence | `message_poc` | Database password; secret in Kubernetes |
| `LOKI_URL` | message-persistence | `http://localhost:3100` (Compose: `http://loki:3100`) | Loki base URL for `/api/audit-logs` |
| `SERVER_PORT` | all four services | `8080` message-api, `8081` validation-service, `8082` message-audit, `8083` message-persistence | HTTP port |
| `DEPLOYMENT_ENVIRONMENT` | all four services | `local` (ConfigMap: `poc`) | Value of the JSON log field `environment` |
| `INSTANCE_ID` | all four services | the value of `HOSTNAME`, else `local` | Value of the JSON log field `instanceId` |
| `HOSTNAME` | all four services | `local` if unset (the container sets it to the container or pod name) | Fallback for `INSTANCE_ID`; distinguishes replicas in logs |
| `LOGGING_STRUCTURED_FORMAT_CONSOLE` | all four services | unset (plain text); `logstash` in Compose and ConfigMap | Switches console logging to JSON |

Spring's relaxed binding also accepts overrides that the repository sets
without an `application.yml` placeholder: `SPRING_KAFKA_PROPERTIES_SECURITY_PROTOCOL`
(ConfigMap: `PLAINTEXT`), `SPRING_KAFKA_PROPERTIES_SASL_MECHANISM` and
`SPRING_KAFKA_PROPERTIES_SASL_JAAS_CONFIG` (managed Kafka), `SPRING_MAIN_BANNER_MODE`
(Compose), `JAVA_TOOL_OPTIONS` (ConfigMap: `-XX:MaxRAMPercentage=70`), and the other
`KAFKA_HEALTH_*` keys.

Properties without an environment placeholder (change `application.yml` or
use relaxed binding):

| Property | Used by | Default | Purpose |
| --- | --- | --- | --- |
| `message-api.kafka-send-timeout` | message-api | `5s` | How long `POST /api/messages` waits for the Kafka ack before answering `503 UNCONFIRMED` |
| `spring.kafka.producer.properties.max.block.ms` | message-api | `5000` | Bounds how long `send()` blocks on metadata |
| `kafka-health.interval` / `timeout` | message-persistence | `10s` / `5s` | Write probe period and timeout |
| `kafka-health.topic` | message-persistence | `poc.health.v1` | Health topic written by the probe |
| `kafka-health.replication-factor` / `min-insync-replicas` | message-persistence | `3` / `2` | Settings for the health topic |
| `kafka-health.failures-before-down` | message-persistence | `2` | Consecutive probe failures before status `DOWN` |
| `spring.task.scheduling.pool.size` | message-persistence | `2` | Scheduler threads, so a slow probe cannot delay SSE heartbeats |
| `spring.kafka.consumer.group-id` | validation-service, message-persistence, message-audit | `validation-service-v1`, `message-persistence-v1`, `message-audit-v1` | Consumer groups; `auto-offset-reset: earliest`, manual commit per record |

## Persistence and database schema

### Purpose

One PostgreSQL database holds users, admins, bans and every stored message result.
`message-persistence` owns the schema and migrates it with Flyway at startup
(`spring-boot-starter-flyway`, scripts in
`services/message-persistence/src/main/resources/db/migration`); Hibernate does not
change the schema (`ddl-auto: none`).

### Schema

Migrations are idempotent (`IF NOT EXISTS`) and applied in order:

| Version | File | Adds |
| --- | --- | --- |
| V1 | `V1__create_message_result_table.sql` | `message_result` |
| V2 | `V2__add_profanity_score.sql` | `message_result.profanity_score` |
| V3 | `V3__users_and_moderation.sql` | `app_user`, `admin_user`, `user_ban`; status `DLT`; author and strike columns |
| V4 | `V4__presence_and_manual_ban.sql` | `app_user.last_seen_at`, `user_ban.banned_by` |

**`message_result`**: one row per stored result.

| Column | Notes |
| --- | --- |
| `event_id` UUID | primary key |
| `event_type`, `event_version`, `occurred_at`, `producer` | copied from the event envelope |
| `message_id`, `correlation_id`, `causation_id` | UUIDs; `causation_id` nullable |
| `status` | check constraint: `VALIDATED`, `REJECTED`, `DLT` |
| `text` | message text (never sent to the public for rejected or DLT rows) |
| `reason` | rejection or DLT reason, nullable |
| `profanity_score` | double, nullable (V2) |
| `author_id`, `author_handle` | Google `sub` and handle at send time, nullable (V3) |
| `strike` | boolean, default false (V3) |
| `strikes_after` | strike count after this row, nullable (V3) |

Indexes: `message_id`, `correlation_id`, `occurred_at`, `status`, and
`(author_id, occurred_at)` for strike counting. There is no unique constraint on
`message_id`: uniqueness per message is enforced by `ModerationService` under the advisory lock.

**`app_user`**: `google_sub` (primary key), `email`, `handle` (nullable until chosen),
`created_at`, `last_login_at`, `last_seen_at` (V4, not indexed). Unique index
`app_user_handle_lower_idx` on `lower(handle)` makes handles unique case-insensitively.

**`admin_user`**: `email` (primary key, stored lowercased), `source` (default `ENV`),
`created_at`.

**`user_ban`**: `id` (bigserial), `user_id` -> `app_user.google_sub`, `step`,
`starts_at`, `ends_at`, `strikes_at_ban` (null for manual bans), `trigger_message_id`
(null for manual bans), `created_at`, `banned_by` (V4; admin email for manual bans, null for
automatic ones). Index `(user_id, ends_at DESC)` serves the "latest ban" and "active ban"
lookups.

### Access in code

- Entities in `services/message-persistence/src/main/kotlin/no/thurmann/messagepoc/persistence`:
  `MessageResult` (with factory functions per event type), `AppUser`, `AdminUser`,
  `UserBan`, and the Spring Data repositories `MessageResultRepository`,
  `AppUserRepository`, `AdminUserRepository`, `UserBanRepository`.
  `MessageResultRepository` offers history (all statuses, newest first), status-filtered
  queries for the moderation log, lookup by `messageId`, and strike counts per author
  (all time, or since an instant). Locks, `pg_notify`, presence and the user upsert use
  `JdbcTemplate` SQL.
- Writers: only `message-persistence`. `message-api` runs no migrations and reads
  `app_user` (handle), `user_ban` (active ban) and `admin_user` (admin flag) read-only
  through JDBC (`services/message-api/src/main/kotlin/no/thurmann/messagepoc/api/UserStatusLookup.kt`).
  This is a PoC shortcut; a service API or read model is the production alternative. If
  the database is unreachable, `message-api` answers `503` on posts.
- Connection settings (the full table is in the [configuration chapter](#configuration)):
  `JDBC_URL`, or `DB_HOST` (`localhost`), `DB_PORT` (`5432`), `DB_NAME` (`message_poc`),
  with `DB_USER` and `DB_PASSWORD` (both default `message_poc`). Both services use the same
  variables. `message-persistence` additionally needs the URL to be a direct (non-pooled)
  connection for `LISTEN`.
- Migration test: `services/message-persistence/src/test/kotlin/no/thurmann/messagepoc/it/MigrationIT.kt`.

## Security and authentication

- **Tokens.** Browsers sign in with Google and send the Google ID token as
  `Authorization: Bearer`. `message-api` and `message-persistence` each verify it
  as an OAuth2 resource server against Google's JWKS
  (`https://www.googleapis.com/oauth2/v3/certs`): signature, expiry, issuer
  (`https://accounts.google.com` or `accounts.google.com`) and audience equal to
  `GOOGLE_CLIENT_ID`. If the client ID is empty, every token is rejected
  (`GoogleJwtValidator.kt`). The two `GoogleJwtConfig`/`GoogleJwtValidator`
  copies are intentionally identical so the services deploy independently.
  Sessions are stateless and CSRF is disabled (no cookies).
- **Endpoint classes** (details in [message-api](#message-api) and
  [message-persistence](#message-persistence)):
  - public: the static frontend, `GET /api/config`, `/api/chat/history`,
    `/api/chat/stream`, `/api/chat/kafka-status`, and `/actuator/health` on every service;
  - signed in: `POST /api/messages` (message-api), `/api/me/**` and
    `/api/users/**` (message-persistence);
  - admin: `/api/admin/**` and `/api/audit-logs`.
  Everything else is denied.
- **Admins.** A token is admin only if `email_verified` is true and its email is
  in the `admin_user` table (looked up case-insensitively, cached 30 s).
  `ADMIN_EMAILS` is inserted into `admin_user` at startup; rows can also be added
  in the database. Admins cannot be banned, and `message-api` lets an admin post
  while a ban row exists.
- **CORS.** Only `message-api` has CORS: origins from `CORS_ALLOWED_ORIGINS`,
  methods `POST` and `OPTIONS`, headers `Authorization`, `Content-Type`,
  `X-Correlation-Id`, no credentials. `message-persistence` serves the frontend
  on its own origin and needs none.
- **Content Security Policy.** `message-persistence` sends a CSP that allows
  scripts and frames from Google sign-in only and adds `MESSAGE_API_BASE_URL` to
  `connect-src`. It must stay in sync with `frontend/build-tools/csp.ts`. See
  [frontend](#frontend-live-chat-and-google-sign-in).
- **Secrets.** `TYPESAFE_API_KEY` comes from `.env` locally (never committed)
  and from the platform secret manager (`message-poc-secrets`) in Kubernetes.
  The Google client ID is public. The local database credentials in
  `compose.yaml` are PoC defaults.
- **Privacy.** Emails stay in the database (`app_user`, `admin_user`) and are not
  put on Kafka; events carry the Google subject and the handle. Message text is
  sent to the TypeSafe API for scoring. Message text is also logged by
  `message-persistence` and `message-audit`, so Loki holds message text for 7
  days.
- **PoC shortcut.** `message-api` reads `app_user`, `user_ban` and `admin_user`
  directly from the database owned by `message-persistence` (read-only use,
  schema from `message-persistence` migrations) instead of calling it. This is a
  deliberate shortcut.

## Local environment

`compose.yaml` (project name `message-poc`) starts:

| Service | Image or build | Host port | Notes |
| --- | --- | --- | --- |
| `kafka-1`, `kafka-2`, `kafka-3` | `apache/kafka:4.3.1` | 9092, 9094, 9096 | KRaft, each node broker and controller; replication factor 3, `min.insync.replicas=2`, 3 default partitions, heap `-Xms256m -Xmx512m`; internal listener `kafka-N:29092` |
| `kafka-init` | `apache/kafka:4.3.1` | none | Creates the four topics (3 partitions, RF 3, min ISR 2), then exits |
| `postgres` | `postgres:17-alpine` | 5432 | Database, user and password `message_poc` |
| `kafka-ui` | `ghcr.io/kafbat/kafka-ui:v1.5.0` | 8085 | Kafka inspection |
| `message-api` | built from `Dockerfile` | 8080 | |
| `message-persistence` | built from `Dockerfile` | 8083 | Also serves the chat UI |
| `validation-service` | built from `Dockerfile` | none | |
| `message-audit` | built from `Dockerfile` | none | |
| `loki`, `alloy`, `grafana` | Grafana images | 3100, 12345, 127.0.0.1:3000 | See [Observability](#observability) |

Applications depend on healthy brokers and a completed `kafka-init`. Named
volumes: `kafka-1-data`, `kafka-2-data`, `kafka-3-data`, `postgres-data`,
`loki-data`, `alloy-data`, `grafana-data`. Variables come from `.env` (copy
`.env.example`).

- `Dockerfile`: one file for all services; build arg `SERVICE` selects
  `:services:<SERVICE>:bootJar`. `JAR_SOURCE=build` (default) compiles inside
  Docker with `eclipse-temurin:25-jdk`; `JAR_SOURCE=prebuilt` copies jars from a
  `--build-context jars=<dir>` (used by CI). The runtime image is
  `eclipse-temurin:25-jre-alpine`, running as user 1001. `RELEASE_VERSION` sets
  the jar version.
- `scripts/reset-local.sh`: stops the four application services, deletes and
  recreates the four topics (`--partitions N`, default 3), removes the three
  consumer groups, optionally resets the PostgreSQL `public` schema
  (`--database`) and restarts the services (`--no-restart`, `--yes`).
- `scripts/kafka-failover-test.sh`: failover test of the AKS Strimzi cluster
  (not the local one): one broker down keeps `acks=all` writes working, two
  down refuses them, then restores.
- `sendmessage.sh "<text>"`: `POST`s `{"text": ...}` to `MESSAGE_API_URL`
  (default `http://localhost:8080/api/messages`) with `Authorization: Bearer
  $ID_TOKEN`; it does not send a `messageId`.

## Build and test

- **Gradle.** `settings.gradle.kts` includes `contracts`, `frontend`,
  `services:message-api`, `services:validation-service`,
  `services:message-persistence` and `services:message-audit`. The root
  `build.gradle.kts` pins Kotlin 2.4.21, Spring Boot 4.2.0, the
  `io.spring.dependency-management` plugin and the node-gradle plugin 7.1.0
  (wrapper: Gradle 9.9.2), sets the Java 25 toolchain and `-Xjsr305=strict` for
  Kotlin projects, and takes the project version from `-PreleaseVersion`
  (default `0.1.0-SNAPSHOT`). `gradle.properties` enables the configuration
  cache, the build cache and parallel execution.
- **`./gradlew build`** compiles, runs the unit tests, the Testcontainers
  integration tests and the frontend `check` tasks. Run it with a Java 25 JDK.
  `message-persistence` packages the built frontend (`viteBuild` output) into its
  jar under `static/`.
- **Integration tests** (`*IT` classes in `message-persistence` and
  `message-api`) start a PostgreSQL 17 container with Testcontainers.
  They are annotated `@Testcontainers(disabledWithoutDocker = true)`, so without
  Docker they are skipped and only unit tests run. They never use the Compose
  Kafka or PostgreSQL (Kafka is mocked), so they can run while the stack is up.
  Coverage:
  - Flyway migrations to the latest version, including upgrading an old row
    (`MigrationIT`);
  - strikes, warnings and escalating bans, admin exemption, redelivered events
    stored once, concurrent results and bans producing exactly one ban, manual
    bans (`ModerationServiceIT`);
  - LISTEN/NOTIFY delivery to the SSE broadcaster (`NotifyIT`);
  - security rules for public, signed-in and admin endpoints, token audience and
    issuer, handles, presence, CSP and the packaged index (`SecurityIT`);
  - `message-api` posting checks (401, 409 no handle, 403 ban, 400 invalid
    `messageId`, `503 UNCONFIRMED`/database failure), the published event and
    CORS (`MessageControllerIT`, `UserStatusLookupIT`).
  `message-api` tests migrate the schema from the `message-persistence`
  migration files (`persistence.migration.dir`).
- **Frontend tasks** (`frontend/build.gradle.kts`, Node 24.15.0 downloaded by the
  node-gradle plugin, `npm ci`): `viteBuild` (`vite build`), `typecheck` (four
  `tsc` projects) and `unitTest` (Vitest). `typecheck` and `unitTest` are part of
  `check`; `e2eTest` (Playwright against `vite preview` with the production CSP
  and mocked APIs, downloads Chromium via `installPlaywrightBrowsers`) is not,
  and CI runs it in a separate job. A smoke test against the running Compose
  stack is `playwright.smoke.config.ts`.
- **Script tests.** `bash scripts/tests/azure-scripts-test.sh` tests the Azure
  scripts offline with stubbed `az`, `kubectl`, `helm`, `gh` and others.

## CI/CD and deployment

- `.github/workflows/ci.yml`, `.github/workflows/release.yml` and
  `.github/workflows/deploy.yml`: build, test, release and deploy pipeline,
  described in [docs/ci-cd.md](docs/ci-cd.md).
- Portable Kubernetes base (Kustomize, Strimzi Kafka, ConfigMap, Ingress):
  [deploy/kubernetes/README.md](deploy/kubernetes/README.md).
- AKS overlay: [deploy/azure/README.md](deploy/azure/README.md).
- Full Azure walkthrough and the scripted showcase (`scripts/azure-up.sh`,
  `scripts/azure-down.sh`, `scripts/lib/azure-common.sh`,
  `scripts/azure.env.example`): [docs/deploy-to-azure.md](docs/deploy-to-azure.md).
- `.github/dependabot.yml`: monthly grouped dependency updates for Gradle, npm
  (`frontend/`), Docker and GitHub Actions.
