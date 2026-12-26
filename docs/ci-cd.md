# CI, releases and deployment

Three GitHub Actions workflows live in `.github/workflows`:

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `ci.yml` | Pull requests, pushes to `main`, manual | `./gradlew build` (unit and Testcontainers integration tests), a Docker build of each of the four service images from the jars that build packaged (not pushed), and a `kubectl kustomize` render of `deploy/kubernetes`, `deploy/kubernetes/kafka` and `deploy/azure`, the `Browser tests` job (Playwright against the production frontend build with the backend mocked, `./gradlew :frontend:e2eTest`, no Docker), and the `Azure scripts` job (ShellCheck and the stub-based tests of the Azure up/down scripts, no Azure access). On `main`, it then tags the next version and calls `release.yml` |
| `release.yml` | Called by `ci.yml`, or tags `v*.*.*` pushed by hand | Builds the jars (without running the tests again when called by CI, since CI has just tested the same commit; a tag pushed by hand runs the full build and tests), pushes the images built from those jars to GHCR, creates the GitHub release, and deploys stable releases to AKS when deployment is enabled |
| `deploy.yml` | Called by `release.yml`, or run manually with a version | Imports a released version's images into ACR and applies `deploy/azure` from that release tag to AKS |

## Build once

CI runs Gradle once per run. The image jobs don't compile the services again:
they package the jars from the build job, through the Dockerfile's
`JAR_SOURCE=prebuilt` option and the `jars` build context. The release does the
same with the jars it builds, and it doesn't retest a commit that CI has just
tested. `docker compose up --build` and a plain
`docker build --build-arg SERVICE=<service> .` still compile inside Docker, so
they work without a prior Gradle build.

## Cut a release

Every push to `main` that passes CI is released. The `Tag release` job in `ci.yml`
bumps the patch version of the latest stable tag (`v0.1.0` → `v0.1.1`), pushes the
tag, and calls the release workflow. For a minor or major release, run **CI** from
the Actions tab on `main` and choose `minor` or `major`.

The tag job waits for the build, image, browser test, manifest and script jobs, so a
failing browser test blocks the release. When `main` has moved on by the time those
jobs finish (another pull request was merged meanwhile), the tag job tags nothing:
the newer push's run releases both. So pull requests merged while CI is still
running get one release without any marker. A run whose newer push skips the build
with `[skip bygg]` (below) is not tagged either; the next push without the marker
releases them all.

The tag is pushed with `GITHUB_TOKEN`, so no personal access token is needed.
Tags pushed with that token do not start other workflows, which is why CI calls
`release.yml` directly instead of relying on its tag trigger. If a tag ruleset
protects `v*` tags, allow GitHub Actions to bypass it.

### Merge several pull requests with one build

To merge several pull requests in a row without building `main` after each one,
put `[skip bygg]` (or `[bygg skip]`) in a commit message of every pull request
except the last. When a push to `main` contains a commit with the marker, CI skips
the build, image, manifest and script jobs, so nothing is tagged, released or
deployed. Merge the last pull request without the marker: its run builds `main`
with all the changes and releases them.

- Pull requests always build; the marker only has an effect on pushes to `main`.
- It works with every merge method. With squash or merge commits, the marker
  can go in the merge commit message instead; with rebase, put it in a commit on
  the branch.
- The skipped commits are only built on their pull request branches, so a
  conflict between two pull requests shows up in the final build.
- If the last merge skipped by mistake, run **CI** on `main` from the Actions tab.

A tag on `main` pushed by hand is still released, which is how to cut a
prerelease. CI does not tag a commit that already has a release tag:

```bash
git switch main
git pull
git tag -a v0.2.0-rc.1 -m "v0.2.0-rc.1"
git push origin v0.2.0-rc.1
```

For `v0.2.0`, the release workflow then:

1. Builds and tests with `-PreleaseVersion=0.2.0`, so the service jars are named
   `<service>-0.2.0.jar` (without the property, the version stays `0.1.0-SNAPSHOT`).
   The image builds package these jars, so the version is already in them.
   Called from CI, this step only builds the jars, since CI has tested the commit.
2. Builds the four images for `linux/amd64` and pushes them to
   `ghcr.io/<owner>/message-poc/<service>` with the tags `0.2.0`, `0.2` and `latest`.
3. Creates the GitHub release `v0.2.0` with generated notes, the image list and the
   four service jars attached.
4. Deploys `0.2.0` to AKS, if `DEPLOY_TO_AKS` is `true` (see below).

A tag with a suffix, such as `v0.2.0-rc.1`, becomes a prerelease. Its images are
tagged only `0.2.0-rc.1` (no `latest`, no `0.2`), and it is not deployed
automatically. To deploy one anyway, run the Deploy workflow manually.

The workflow refuses a tag that is not on `main`, or whose version is not higher
than the latest stable release (`v0.1.5` after `v0.3.0`, or `v0.3.0-rc.1` after
`v0.3.0`), so an old version cannot take over `latest` or be deployed over a newer
one. To roll back, run the Deploy workflow manually with the older version.

If a release run fails before the GitHub release is created, re-run the failed jobs
if the failure was transient. Otherwise fix the problem on `main`; the push is
released as the next version. Do not move an existing tag.

The first time an image is published, check its visibility under the
repository's Packages. AKS pulls from ACR, not from GHCR, so the packages can be
private.

## Enable deployment to AKS

The Deploy workflow assumes the first deployment has been done by hand, following
[deploy-to-azure.md](deploy-to-azure.md): the cluster exists with ACR attached,
Strimzi and cert-manager are installed, the namespace `message-poc` and the
`message-poc-secrets` Secret exist, and the ClusterIssuer has been applied. The
workflow does not create these.

It deploys `deploy/azure` as it is at the release tag. The workflow sets the
image names and tags itself, so the `<your-acr>` placeholders and `newTag` values
in the overlay are ignored. It fills `<pg-server>`, the `example.com` hosts and
`ADMIN_EMAILS` from the environment variables in step 3. Any `<...>` placeholder
or `example.com` value left after that stops the deployment, so a deployment
never resets the live Ingress or ConfigMap to placeholder values.

The workflow signs in to Azure with OpenID Connect, so no Azure secret is stored
in GitHub.

1. Create an app registration (or a user-assigned managed identity) for GitHub
   Actions, and add a federated credential with:
   - Issuer: `https://token.actions.githubusercontent.com`
   - Subject: the repository's subject prefix followed by `:environment:production`
     (see below)
   - Audience: `api://AzureADTokenExchange`

   The subject must match the token exactly. Look up the prefix first:

   ```bash
   gh api repos/<owner>/<repo>/actions/oidc/customization/sub
   ```

   If the result has `"use_immutable_subject": true`, GitHub uses the immutable
   format with the numeric owner and repository IDs, for example
   `repo:<owner>@<owner-id>/<repo>@<repo-id>:environment:production`. Use the
   `sub_claim_prefix` from the result. Otherwise the subject is the classic
   `repo:<owner>/<repo>:environment:production`. With the wrong format,
   `azure/login` fails with `AADSTS700213: No matching federated identity record
   found`, and the log prints the subject GitHub actually sent.

   For the scripted showcase, put a user-assigned managed identity in the
   persistent resource group, so it survives `azure-down.sh` (a managed identity
   is free):

   ```bash
   az identity create -g rg-message-poc-persistent -n id-message-poc-github -l <location>
   az identity federated-credential create \
     -g rg-message-poc-persistent --identity-name id-message-poc-github \
     --name github-production \
     --issuer https://token.actions.githubusercontent.com \
     --subject "<sub_claim_prefix>:environment:production" \
     --audiences api://AzureADTokenExchange
   az identity show -g rg-message-poc-persistent -n id-message-poc-github \
     --query "{clientId:clientId, principalId:principalId}" -o table
   ```

   `clientId` is `AZURE_CLIENT_ID` in step 3. Set `principalId` as
   `GITHUB_DEPLOY_PRINCIPAL_ID` in `scripts/azure.env`.
2. Grant the identity:
   - **Contributor** on the container registry (`az acr import` needs the import action, which `AcrPush` does not include)
   - **Azure Kubernetes Service Cluster User Role** on the AKS cluster. If the
     cluster uses Microsoft Entra ID authentication instead of local accounts,
     also grant a Kubernetes role that can apply the overlay in `message-poc`
     (for example **Azure Kubernetes Service RBAC Writer**), and add
     `kubelogin convert-kubeconfig -l azurecli` after `az aks get-credentials` in `deploy.yml`.
3. In GitHub, create the environment `production` (Settings → Environments). Add
   required reviewers there if each deployment should wait for approval.
   Automatic deployments run from `main` (through CI) or from a release tag
   pushed by hand, so leave the deployment branch/tag policy unset, or allow
   `main` and the tag pattern `v*`. Add these environment variables:

   | Variable | Value |
   | --- | --- |
   | `AZURE_CLIENT_ID` | Client ID of the identity |
   | `AZURE_TENANT_ID` | Tenant ID |
   | `AZURE_SUBSCRIPTION_ID` | Subscription ID |
   | `AZURE_RESOURCE_GROUP` | Resource group of the AKS cluster |
   | `AKS_NAME` | AKS cluster name |
   | `ACR_NAME` | Registry name, without `.azurecr.io` |
   | `PG_SERVER` | PostgreSQL server name (fills `<pg-server>` in the overlay) |
   | `HOST` | Frontend host (fills `messages.example.com`) |
   | `API_HOST` | API host (fills `api.messages.example.com`) |
   | `ADMIN_EMAILS` | Comma-separated admin emails (fills `you@example.com`) |
   | `GOOGLE_CLIENT_ID` | Optional; overrides the overlay's committed client ID |

   The last five fill the overlay's placeholders when the workflow renders it, the
   same way `scripts/azure-up.sh` does, so the hosts and emails do not have to be
   committed. Values committed in the overlay still work; the workflow fails if a
   placeholder is left after the substitution.

4. Add the repository variable `DEPLOY_TO_AKS` with the value `true`
   (Settings → Secrets and variables → Actions → Variables). Without it, releases
   are published but not deployed.

**Showcase environments.** If you create and delete the environment with
[`scripts/azure-up.sh` and `scripts/azure-down.sh`](deploy-to-azure.md), note
the following:

- The role assignments of the GitHub identity are scoped to the registry and the
  cluster, which live in the ephemeral resource group, so they vanish with it.
  `azure-up.sh` grants them again (Contributor on the registry and Cluster User
  Role on the cluster) when `GITHUB_DEPLOY_PRINCIPAL_ID` is set in
  `scripts/azure.env` to the object id of the identity. The federated credential
  and the identity itself are not affected.
- Keep the environment variables `AZURE_RESOURCE_GROUP`, `AKS_NAME` and
  `ACR_NAME` equal to `EPHEMERAL_RG`, `AKS_NAME` and `ACR_NAME` in
  `scripts/azure.env`. The scripts re-create the resources under the same names.
- Set `DEPLOY_TO_AKS` to `false` between showcases. While the cluster does not
  exist, a deployment from `main` or from a tag fails. Set it back to `true`
  after `azure-up.sh` has finished. The scripts only read this variable and
  warn; they never change GitHub settings.
- Both `azure-up.sh` and `deploy.yml` fill in the overlay placeholders (ACR,
  PostgreSQL server, hosts, emails) when they render the manifests, so the
  committed overlay keeps them. Keep the environment variables above equal to
  the values in `scripts/azure.env`.
- If the cluster or registry does not exist, `deploy.yml` stops early with an
  error that points to `azure-up.sh` and `DEPLOY_TO_AKS`.

To deploy, or roll back to, an existing release, run **Deploy** from the Actions
tab and enter its version without the `v` (for example `0.1.0`).

## Dependency updates

Dependabot (`.github/dependabot.yml`) also updates the actions used by these
workflows. CI runs on its pull requests like on any other.
