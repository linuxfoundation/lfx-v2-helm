<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Platform Chart (`charts/lfx-platform`)

This file documents the platform/umbrella chart composition that this repo
owns. For local bring-up commands see `local-platform-getting-started.md`.
For service-local chart conventions see `service-chart-patterns.md`.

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
├── heimdall/               # Shared Heimdall middleware, signer cert/bundle, service-token RuleSet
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

## Service tokens

A service that must call another platform component with its own service
identity (for example the committee service's audit relay publishing to the
indexer) should not hold Heimdall's signing key. When
`lfx.serviceTokens.enabled` is true, `templates/heimdall/service-token-ruleset.yaml`
renders one Heimdall rule (`POST lfx.serviceTokens.path`, default
`/internal/service-token`) used by every service:

1. The caller POSTs its projected Kubernetes service-account token, with audience
   `lfx-v2-heimdall`, to Heimdall's decision port. The `k8s_sa` authenticator
   validates it against the cluster's service-account issuer
   (`SERVICE_TOKEN_SA_ISSUER` in `heimdall.env`, set per environment).
2. The `service_token_policy` authorizer allows only the service accounts listed in
   `lfx.serviceTokens.entries`; anything else is denied.
3. The `create_jwt` finalizer issues a Heimdall JWT whose `principal` and `aud`
   come from the matching entry (`subject`, `principal`, `audience`) and never from
   the request. The token is returned in the `Authorization` response header as
   `Bearer <jwt>`; callers strip the prefix.

The rule must only be reachable in-cluster: do not add an HTTPRoute for
`lfx.serviceTokens.path`. Keep `SERVICE_TOKEN_SA_ISSUER` defined in `heimdall.env` even
when the rule is disabled, because the `k8s_sa` authenticator is always loaded.

Adding a service is one `entries` item; it needs no new rule. The consumer of the
token (for example the indexer) still configures its own accepted principal and
audiences. Environments that override `heimdall.mechanisms.authenticators` must
keep the `k8s_sa` authenticator when enabling the rule.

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
