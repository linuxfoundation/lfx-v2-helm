<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Platform Chart (`charts/lfx-platform`)

This file documents the platform/umbrella chart composition that this repo
owns. For local bring-up commands see `local-platform-getting-started.md`.
For service-local chart conventions see `service-chart-patterns.md`. For the
separate `charts/lfx-crds` chart, see "Second chart: `charts/lfx-crds`" below.

## Chart composition

`charts/lfx-platform/` is an umbrella chart that aggregates platform
infrastructure subcharts and pins LFX service subcharts to their OCI chart
versions. See `Chart.yaml` for the authoritative list. As of writing it
includes:

- Infrastructure subcharts:
  - `traefik` (Gateway API ingress)
  - `openfga` + `fga-operator`
  - `heimdall` (auth/authz middleware)
  - `nats` + `nack` (JetStream + KV operator)
  - `opensearch`
  - `mailpit`, `authelia` (local-only auth surface)
  - `external-secrets`
  - `cert-manager` + `trust-manager`
- LFX service subcharts pinned to GHCR OCI versions:
  - `lfx-v2-query-service`
  - `lfx-v2-project-service`
  - `lfx-v2-fga-sync`
  - `lfx-v2-access-check`
  - `lfx-v2-indexer-service`
  - `lfx-v2-committee-service`
  - `lfx-v2-meeting-service`
  - `lfx-v2-mailing-list-service`
  - `lfx-v2-auth-service`
  - `lfx-v2-voting-service`
  - `lfx-v2-survey-service`
  - `lfx-v2-email-service`
  - `lfx-v2-invite-service`
  - `lfx-v1-sync-helper`
  - `lfx-v2-forwards-service`
  - `lfx-v2-member-service`
  - `lfx-v2-newsletter-service`
  - `lfx-v2-persona-service`

Service subchart versions in `Chart.yaml` are platform-side **defaults**.
Deployed dev/staging/prod chart pins are owned by `lfx-v2-argocd`'s
ApplicationSets, not by this chart.

## Repo-owned templates

This repo also ships templates rendered directly by the umbrella chart:

```text
charts/lfx-platform/templates/
├── gateway.yaml            # Shared Gateway API Gateway
├── openfga/
│   ├── model.yaml          # Shared OpenFGA authorization model
│   └── db-secrets.yaml
├── heimdall/               # Shared Heimdall middleware + signer cert/bundle
├── authelia/               # Local-only auth
├── mailpit/                # Local-only email capture
├── swagger_ui/             # Aggregated OpenAPI viewer (incl. its RuleSet)
└── whoami/                 # Diagnostic (incl. its RuleSet)
```

The OpenFGA model is the single most important shared template: every
service's RuleSet `openfga_check` calls authorize against the types,
relations, and inheritance defined in
`charts/lfx-platform/files/model.fga` (injected into the Kubernetes
`AuthorizationModelRequest` by `charts/lfx-platform/templates/openfga/model.yaml`).

`charts/lfx-platform/templates/cloudnativepg/cluster.yaml` renders a
CloudNativePG `Cluster` custom resource (gated by `cloudNativePG.enabled`,
default `true`) -- the shared local-development Postgres cluster that
per-service charts' "database" mode targets via a CloudNativePG `Database`
CR. This is a plain CR template, not a subchart: the CloudNativePG operator
and its CRDs live in the separate `charts/lfx-crds` chart below, and must
be installed first.

OpenFGA is the first consumer of the shared cluster: rather than patching
the OpenFGA chart's own bundled `postgresql.*` (Bitnami) values, its
`values.yaml` entry disables that subchart (`postgresql.enabled: false`)
and integrates via OpenFGA's `extraObjects` escape hatch, rendering a
CloudNativePG `Database` CR against the shared cluster. The connection
string is built in `extraEnvVars` from the CloudNativePG operator's
generated `<clusterName>-app` secret (`PGHOST`/`PGPORT`/`PGUSER`/
`PGPASSWORD` composed into `OPENFGA_DATASTORE_URI`) rather than via
`datastore.uri`/`uriSecret`/`existingSecret`, so no separate credentials
secret is needed. Deployed environments override all
of `datastore`, `extraEnvVars`, and `extraObjects` to keep using external
RDS -- see `lfx-v2-argocd`'s `values/global/lfx-platform.yaml`.

### Upgrading an existing local install

An install that predates the shared CloudNativePG cluster stores OpenFGA's
data in the bundled Bitnami PostgreSQL. After the upgrade, OpenFGA points at a
new, empty CloudNativePG `openfga` database: the fga-operator re-creates the
store and authorization model, but existing relationship tuples are not
carried over. Either treat local state as disposable (see below), or carry
the data across. The Bitnami pod is removed by the upgrade, so dump the
database **before** upgrading:

```bash
# Before upgrading: dump the Bitnami OpenFGA database.
PGPASSWORD="$(kubectl -n lfx get secret openfga-postgresql-server \
  -o jsonpath='{.data.password}' | base64 -d)"
kubectl -n lfx exec lfx-platform-postgresql-0 -- \
  env PGPASSWORD="$PGPASSWORD" \
  pg_dump -U openfga -d openfga --clean --if-exists --no-owner --no-acl \
  > openfga-dump.sql

# Upgrade lfx-crds, then lfx-platform (see install order below).

# After upgrading: stop OpenFGA, restore into the CloudNativePG database,
# then start it again.
kubectl -n lfx scale deployment lfx-platform-openfga --replicas=0
kubectl -n lfx exec -i lfx-postgres-1 -- \
  env PGOPTIONS="-c role=app" \
  psql -U postgres -d openfga -v ON_ERROR_STOP=1 < openfga-dump.sql
kubectl -n lfx scale deployment lfx-platform-openfga --replicas=1
```

The restore runs with the role set to `app` so the restored tables belong to
the user OpenFGA connects as. The dump and restore preserve the store ID and
tuples together, so no further changes are needed. Resource names assume the
default release name `lfx-platform` and namespace `lfx`.

To treat local state as disposable instead, reset the old PostgreSQL volume
and also delete the fga-operator's `Store`, `AuthorizationModelRequest`, and
`AuthorizationModel` resources (all named `lfx-core` by default). The operator
otherwise reuses them, leaving clients referencing store and model IDs that do
not exist in the new database. The `AuthorizationModelRequest` is rendered by
the `lfx-platform` chart and the operator does nothing when it is absent, so
rerun the `lfx-platform` Helm upgrade with the same chart and values to
recreate it. Then verify that clients pick up the new IDs before your
services write their tuples again.

```bash
kubectl -n lfx delete authorizationmodelrequest,authorizationmodel,store lfx-core
# Rerun the same helm upgrade command you used for lfx-platform.
```

## Second chart: `charts/lfx-crds`

`charts/lfx-crds` is a second, independent chart in this repo (not a
dependency of `lfx-platform`) that installs operators and their CRDs --
starting with the CloudNativePG operator. It exists as a separate chart
because the pinned `cloudnative-pg` dependency (`~0.29.0`) defines its CRDs
as regular templates under `templates/crds/` rather than in a `crds/`
directory, so Helm does not apply its built-in "install CRDs first and wait
for them to be established" handling here. The operator (and its CRDs)
must therefore be installed standalone, ahead of `lfx-platform`, instead of
relying on Helm's dependency-CRD ordering.

**Local-development only.** Deployed environments (dev/staging/prod) do not
install this chart; see `lfx-v2-argocd`'s environment values for how
`cloudNativePG.enabled` is set to `false` there instead.

Install order for a fresh local cluster:

```bash
kubectl create namespace lfx

helm dependency update charts/lfx-crds
# --wait ensures the operator Deployment (and its admission webhooks) is
# ready before the lfx-platform install below, whose CloudNativePG
# Cluster resource depends on it.
helm install -n lfx lfx-crds ./charts/lfx-crds --wait

helm dependency update charts/lfx-platform
helm install -n lfx lfx-platform ./charts/lfx-platform
```

`charts/lfx-crds` must land first: `lfx-platform`'s CloudNativePG `Cluster`
resource assumes the operator (and its CRDs) it installs already exist.

Releasing `charts/lfx-crds` uses its own tag prefix,
`lfx-crds-vX.Y.Z` -- bare `vX.Y.Z` tags continue to mean `lfx-platform`,
matching this repo's tagging convention from before `charts/lfx-crds`
existed. See `.github/workflows/release.yaml`.

## OpenFGA model: worked edit

Scenario: add a new relation `auditor` to type `committee`.

1. Edit `charts/lfx-platform/files/model.fga` and add the relation
   (including any inheritance from `project` per the existing convention).
   Then bump the version in `charts/lfx-platform/templates/openfga/model.yaml`.
2. Update `@fgadoc:jtbd` annotations on the new relation so the rendered
   permissions table reflects the actual job-to-be-done.
3. Re-render `PERMISSIONS.md`:

   ```bash
   # follow .agents/skills/render-permissions/SKILL.md
   ```

4. If a service emits or consumes this relation, update that service's
   `ruleset.yaml` (`object: "committee:..."` + `relation: auditor`) and its
   FGA-sync message shape. Coordinate with `lfx-v2-fga-sync` if the generic
   handler expectations change, and with `lfx-v2-query-service` if
   query-time filtering changes.
5. Re-run `helm dependency update charts/lfx-platform` only if a subchart
   version changed — model edits alone do not require it.

## `helm dependency update` failure modes

Common failures and how to read them:

- **`Error: no repository definition for ...`** — a subchart repo isn't
  registered in your local Helm config. Either add it with `helm repo add`
  using the URL from `Chart.yaml`, or rely on the OCI/HTTPS URLs already
  inlined in dependency `repository:` entries (Helm 3.8+ supports both).
- **`failed to download ... from oci://`** — usually a transient registry
  blip or, for private images, missing `helm registry login ghcr.io`. Retry
  after login.
- **`version "~X.Y.Z" not found`** — the subchart was yanked or the upstream
  range no longer matches. Bump the constraint in `Chart.yaml` and re-run.
- **`Chart.lock` drift** — if multiple developers run `dependency update`
  in parallel and commit lock files, expect merge conflicts. Resolve by
  re-running `helm dependency update charts/lfx-platform` and committing
  the regenerated `Chart.lock`.
- **Service subchart not pulling** — check the `condition:` flag in
  `Chart.yaml` against `values.yaml` / your local override. If `enabled`
  is false the subchart is skipped silently.

## Worked example: editing a service-subchart pin

Scenario: bump the platform's default `lfx-v2-meeting-service` chart pin
from `~0.8.0` to `~0.9.0`.

1. Edit `charts/lfx-platform/Chart.yaml`:

   ```yaml
   - name: lfx-v2-meeting-service
     repository: oci://ghcr.io/linuxfoundation/lfx-v2-meeting-service/chart
     version: ~0.9.0
     condition: lfx-v2-meeting-service.enabled
   ```

2. Run `helm dependency update charts/lfx-platform`. Confirm `Chart.lock`
   updates and `charts/lfx-platform/charts/lfx-v2-meeting-service-*.tgz`
   refreshes.
3. Re-test local install per `local-platform-getting-started.md`.
4. If staging/prod should follow, open a matching PR in `lfx-v2-argocd` to
   bump the chart pin in `apps/<env>/lfx-v2-applications.yaml`. This repo
   only changes the local/default; deployed environments are not affected
   by `Chart.yaml` changes alone.

## Validation commands

Use the repo's existing workflow docs (`.github/workflows/`) and this
`docs/` guidance as the source of truth. Common quick checks:

```bash
helm dependency update charts/lfx-platform
helm template lfx-platform charts/lfx-platform --values charts/lfx-platform/values.local.yaml | less
helm lint charts/lfx-platform
```

Do not invent additional Helm or cluster commands from central guidance.

## Boundary

This repo owns the shared platform chart and the shared OpenFGA model.
Service-local routes, env vars, probes, RuleSets, KV buckets, and
ExternalSecret template shape stay in the owning service repo. Deployed
environment values, chart pins, image tags, and ApplicationSets stay in
`lfx-v2-argocd`. See
`/lfx-skills:lfx` and its `deployment-routing.md` reference
for the cross-repo split.
