<!-- Copyright The Linux Foundation and each contributor to LFX. -->
<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# NATS Subject Conventions

This document defines how LFX V2 services name NATS subjects, how each subject
is delivered, who may publish or subscribe to it, and who defines the
JetStream streams for events. It applies to every new subject. Existing
subjects are listed in [Classification of existing subjects](#5-classification-of-existing-subjects)
with their target shape; this document does not rename them.

The goals are:

- Callers of an RPC do not need to know which component handles it.
- The token that carries authority (the object type, or the event source) is
  in a fixed position, so publish and subscribe permissions are short,
  enumerable allow-lists.
- Notifications are always durable, and request/reply subjects can never be
  captured by a stream.

## 1. Two namespaces

### RPC namespace: `lfx.`

Every request, whether it fetches data or performs an action:

```text
lfx.<collection>.<method>[.<variant>]
```

- `collection` is required for every new subject. It names a platform
  function (`indexer`, `fga`, `identity`) or, only where the service is the
  function, a service. New subjects name the function, not the deployable.
  The owner of a collection is the only service that may subscribe to
  `lfx.<collection>.>`.
- `method` names what is done. The caller does not care which component
  handles it. Retrieval methods support name resolution, ID mapping or
  existence checks (`get_name`, `lookup_v1_mapping`, `is_excluded`), not
  full object payloads; full objects must be read via the published API
  (using machine accounts as needed for FGA enforcement).
- `variant` is one optional token that acts as an argument to the method and
  is the scope used for access control (for example the object type).

Examples:

| Subject | Collection | Method | Variant |
|---|---|---|---|
| `lfx.indexer.index.committee` | `indexer` | `index` | `committee` |
| `lfx.access_check.request` | `access_check` | `request` | — |
| `lfx.surveys.is_excluded` | `surveys` | `is_excluded` | — |

`lfx.surveys.is_excluded` is an illustration of a new entity collection and
does not exist.

### Event namespace: `lfx-events.`

Every notification:

```text
lfx-events.<source>.<event>[.<variant>]
```

- `source` is the function that publishes. Only the service that owns a
  source may publish under it. This is the one place where the producer is
  part of the subject. Each source has exactly one owning service, but a
  service may own more than one source when its events fall into separate
  groups (for example, with different consumers or retention needs).
- `event` is the past-tense name of what happened (`created`, `updated`,
  `deleted`, `email_added`).
- `variant` is one optional token, usually the object type.

Whether an event has a variant is fixed by the source owner for each event:
either every subject for that event carries a variant, or none does. An event
that has variants is never published or consumed in its bare form, so
`lfx-events.indexer.created` does not exist. This matters because `>`
matches one or more tokens, never zero: the filter
`lfx-events.indexer.created.>` would not match a bare
`lfx-events.indexer.created`. Indexer events always carry the object type.

The indexer owns the source `indexer`, which carries all notifications about
tracked entities. Services do not publish entity events themselves. Example:
`lfx-events.indexer.created.committee`.

Consumers filter on event and variant:

- `lfx-events.indexer.*.committee` is every event about committees.
- `lfx-events.indexer.created.>` is every creation.

## 2. Tokens

- Allowed characters are lowercase letters, digits, `_` and `-`. Words inside
  a token are joined with `_` in new subjects. Existing hyphenated names are
  not renamed.
- A token never contains a dot, so an object type is always exactly one
  token. Object types that share a prefix (`committee`, `committee_member`,
  `committee_settings`) are separate tokens. NATS wildcards match whole tokens
  only, so a permission lists each variant a service owns; there is no
  `committee_*`.
- RPC subjects are parsed by position: the token after `lfx` is the
  collection, the next is the method, and an optional third is the variant.
  Subjects that predate this rule and have no collection (`lfx.index.<type>`,
  `lfx.lookup_v1_mapping`) are grandfathered. Every new subject has a
  collection.
- A collection named after an entity is the plural of its top-level entity,
  with words joined by `_` (for example a new survey-service collection is
  `lfx.surveys.>`, with RPCs about responses and templates under it). Object
  types are always singular, so an entity collection never collides with
  legacy `lfx.<object_type>.<action>` events or with the streams that capture
  them, such as `committee_events`. A collection named after a function
  (`indexer`, `identity`, `fga`) must not be an object type name. Existing
  component-named collections (`committee-api`, `meeting-service` and others
  in section 5) are grandfathered.
- Inbox prefixes are an exception to the `_` rule: `<client-name>` in
  `_INBOX.<client-name>` is the Kubernetes deployment name verbatim, hyphens
  included, because it also identifies the client's NATS connection and NKey
  user. It must be a single token, so a deployment name used as a client name
  must not contain dots. Client names must be unique across the NATS account;
  this presupposes unique deployment names, which the NKey user names enforce.

## 3. Delivery

- `lfx-events.>` is always JetStream-backed, read through a durable consumer
  with explicit acknowledgement. It is never used for request/reply.
  Publishers use a JetStream publish and check the acknowledgement, so an
  event that no stream captured fails at the publisher instead of being
  silently dropped.
- A stream binds `lfx-events.<source>.>` for a single source (or a narrower
  subject within it). No stream binds `lfx-events.>` itself.
- The RPC namespace (`lfx.`) is core NATS. No stream may bind a subject under
  `lfx.`: a stream that matches an RPC subject makes JetStream answer the
  requester with its own publish acknowledgement instead of the handler's
  reply. Streams outside both namespaces, such as KV bucket streams
  (`KV_<bucket>`) and internal pipelines, are not covered by these rules.
  Listed exceptions, until their migrations finish:
  - `lfx.index.>`, captured by the indexing stream until the producers have
    moved to `lfx.indexer.index.<object_type>`.
  - `lfx.user-email.changed`, which moves to the event namespace.
  - `lfx.committee.>`, `lfx.committee_member.>` and
    `lfx.committee_settings.>`, captured by `committee_events` until
    consumers have moved to `lfx-events.indexer.>`.
- Every RPC that changes platform state replies `OK` or
  `ERROR: <class>: <text>`, where `class` is:
  - `transient`: the caller retries.
  - `rejected`: the caller must not retry.
- An RPC with no reply is allowed only for idempotent, loss-tolerant actions
  such as cache hints.

## 4. Access control

- **RPC subscribe:** only the owner of a collection may subscribe to
  `lfx.<collection>.>`. A service that could subscribe to a request subject
  could forge success replies and clear a producer's durability marker.
- **RPC publish** is scoped by variant: a service may publish
  `lfx.indexer.index.<type>` only for the object types it owns. For example,
  only the meeting service may publish `lfx.indexer.index.meeting`.
- **Event publish:** a service may publish only under
  `lfx-events.<its-source>.>`. The indexer is the only publisher under
  `lfx-events.indexer.>`.
- **Event subscribe:** a service reads events only through the durable
  consumers provisioned for it (see section 6), whose filter subject limits
  what it reads (for example `lfx-events.indexer.*.committee_member`).

### Inboxes and replies

Replies to RPCs, JetStream publish acknowledgements and pulled consumer
messages are all delivered to the caller's inbox.

- Every service sets a per-service inbox prefix, `_INBOX.<client-name>`, and
  may subscribe only to `_INBOX.<client-name>.>`. `<client-name>` is the
  service's Kubernetes deployment name, which it also sets as its NATS
  connection name (see section 2 for the token exception). In Go:

  ```go
  nc, err := nats.Connect(url,
      nats.Name("lfx-v2-committee-service"),
      nats.CustomInboxPrefix("_INBOX.lfx-v2-committee-service"),
  )
  ```

  The `jetstream` package uses the connection's inboxes, so this covers
  JetStream publish acknowledgements and consumer fetches too. The prefix
  must be dotted: NATS wildcards match whole tokens only, so `_INBOX.>`
  matches `_INBOX.<client-name>.<random>` but would not match a
  single-token prefix such as `_INBOX_<client-name>`.
- A service that answers RPCs may publish to `_INBOX.>`. Each inbox ends in
  a random token that only the caller and the collection owner (the only
  subscriber to the request subject) see, so another service cannot target a
  reply it has not received. Together with the per-service subscribe limit,
  this keeps replies private without per-request response permissions.
- Granting `_INBOX.>` for subscribe is never allowed: it would let a service
  read every other service's replies and consumer deliveries in the same
  account.

### JetStream permissions

- Publishing to a stream needs only publish permission on the event subject
  and the service's inbox for the acknowledgement. No `$JS.API` permission is
  needed.
- Consumers on event streams are created by NACK, not by the service
  (section 6), so a consuming service needs only these subjects for each
  event consumer:
  - `$JS.API.CONSUMER.INFO.<stream>.<durable>`
  - `$JS.API.CONSUMER.MSG.NEXT.<stream>.<durable>`
  - `$JS.ACK.<stream>.<durable>.>`, and `$JS.ACK.*.*.<stream>.<durable>.>`
    for the domain-and-account acknowledgement format of newer servers.
- Services are never granted a consumer create or update subject for an
  event stream. Wildcards in a create permission act as permission
  wildcards, not literal filter text, so a create grant can admit a broader
  filter than intended (for example a grant ending in `lfx-events.indexer.*`
  admits the filter `lfx-events.indexer.>`).
- KV buckets are outside these rules. A KV watch or key listing creates a
  short-lived consumer on the bucket's `KV_<bucket>` stream at runtime, so a
  service that uses a bucket is granted that bucket's subjects, including
  consumer creation scoped to `KV_<bucket>`. The KV subject rules are
  documented with the NATS authentication manifest format
  (linuxfoundation/lfx-self-serve-ops#1955).

### Example permission sets

These allow-lists are a template for per-service NATS authorization. They
cover RPCs and events only; add each service's KV bucket permissions
separately. They assume `indexer_events` binds `lfx-events.indexer.>`
(section 6), and each consumer's durable name is the consuming service's
name.

**Indexer**

```yaml
publish:
  allow:
    - "lfx-events.indexer.>"
    - "lfx.*.created"                # Grandfathered events, until consumers move.
    - "lfx.*.updated"
    - "lfx.*.deleted"
    - "lfx.access_check.>"           # Example of an RPC the indexer calls.
    - "_INBOX.>"                     # Replies to lfx.indexer.> and lfx.index.> requests.
    - "$JS.API.CONSUMER.INFO.index-events.indexer"      # Grandfathered stream.
    - "$JS.API.CONSUMER.MSG.NEXT.index-events.indexer"
    - "$JS.ACK.index-events.indexer.>"
    - "$JS.ACK.*.*.index-events.indexer.>"
subscribe:
  allow:
    - "lfx.indexer.>"
    - "lfx.index.>"                  # Grandfathered, until retired.
    - "_INBOX.lfx-v2-indexer-service.>"
```

**committee-service**

```yaml
publish:
  allow:
    - "lfx.indexer.index.committee"
    - "lfx.indexer.index.committee_member"
    - "lfx.indexer.index.committee_settings"
    - "_INBOX.>"                     # Replies to lfx.committee-api.> requests.
    - "$JS.API.CONSUMER.INFO.indexer_events.committee-service"
    - "$JS.API.CONSUMER.MSG.NEXT.indexer_events.committee-service"
    - "$JS.ACK.indexer_events.committee-service.>"
    - "$JS.ACK.*.*.indexer_events.committee-service.>"
subscribe:
  allow:
    - "lfx.committee-api.>"          # Grandfathered collection (section 5).
    - "_INBOX.lfx-v2-committee-service.>"
```

**meeting-service**

```yaml
publish:
  allow:
    - "lfx.indexer.index.meeting"
    - "lfx.indexer.index.past_meeting"
    - "lfx.committee-api.get_name"   # Example of an RPC it calls.
    - "_INBOX.>"                     # Replies to lfx.meeting-service.> requests.
    - "$JS.API.CONSUMER.INFO.indexer_events.meeting-service"
    - "$JS.API.CONSUMER.MSG.NEXT.indexer_events.meeting-service"
    - "$JS.ACK.indexer_events.meeting-service.>"
    - "$JS.ACK.*.*.indexer_events.meeting-service.>"
subscribe:
  allow:
    - "lfx.meeting-service.>"        # Grandfathered collection (section 5).
    - "_INBOX.lfx-v2-meeting-service.>"
```

What these show:

- The meeting service cannot publish `lfx.indexer.index.committee`; only its
  own object types are listed.
- No service except the indexer can publish under `lfx-events.indexer.>`.
- Only the indexer subscribes to `lfx.index.>` and `lfx.indexer.>`.
- No service can create a consumer or change a consumer's filter; what each
  service reads is fixed by the consumer NACK provisions for it.
- Each service subscribes only to its own inboxes.
- committee-service and meeting-service own grandfathered, component-named
  collections. A new collection follows section 2, for example
  `lfx.surveys.>`.

To derive the allow-list for a new service:

1. Subscribe to `lfx.<collection>.>` for each collection it owns, and to
   `_INBOX.<client-name>.>`. Configure the client with the same inbox prefix.
2. If it owns a collection, publish to `_INBOX.>` so it can reply.
3. Publish to each RPC subject it calls, and to
   `lfx.indexer.index.<type>` for each object type it owns.
4. Publish to `lfx-events.<source>.>` for each event source it owns (a
   service may own more than one).
5. For each consumer provisioned for it, allow `CONSUMER.INFO`,
   `CONSUMER.MSG.NEXT` and both `$JS.ACK` forms for that stream and durable
   name.


## 5. Classification of existing subjects

| Subject | Status |
|---|---|
| `lfx.index.<object_type>` | No collection; grandfathered. Remains JetStream-captured until producers have moved to `lfx.indexer.index.<object_type>`, then retired. |
| `lfx.indexer.index.<object_type>` | New. Conforms. |
| `lfx.v1.index.>` | To be removed. |
| `lfx.access_check.request`, `lfx.access_check.read_tuples`, `lfx.auth-service.*` | Conform to the grammar. The collection names are components, not functions, and are not renamed. |
| `lfx.lookup_v1_mapping` | No collection; grandfathered, not renamed. |
| `lfx.committee-api.*`, `lfx.projects-api.*`, `lfx.mailing-list-api.*`, `lfx.email-service.*`, `lfx.forwards-service.*`, `lfx.invite-service.*`, `lfx.meeting-service.*` | Component-named collections. Conform to the grammar; grandfathered, not renamed. They cannot collide with object type names. |
| `lfx.fga-sync.update_access`, `.delete_access`, `.member_put`, `.member_remove` | Conform to the grammar. Replaced by `lfx.indexer.index.<object_type>` and then retired. |
| `lfx.<object_type>.<action>` (indexer events, for example `lfx.committee.created`) | Migrate to `lfx-events.indexer.<action>.<object_type>`. The indexer publishes both forms until every consumer has moved. The `committee_events` stream that captures the old form is defined in the lfx-v1-sync-helper chart; the new stream is defined by the indexer. |
| `lfx.user_profile.updated` | Migrate to `lfx-events.identity.profile_updated`. |
| `lfx.user-email.changed` | Migrate to `lfx-events.identity.email_added`, `lfx-events.identity.email_removed` and `lfx-events.identity.primary_email_changed`. |
| `lfx.v1-sync-helper.user.deleted` | Unchanged; retired with v1-sync-helper. |

## 6. Stream ownership

JetStream does not allow two streams to bind overlapping subjects, so the
event namespace uses **one stream per source**:

- The service that owns an event source defines the stream binding
  `lfx-events.<source>.>` in its own Helm chart
  (`templates/nats-streams.yaml`; see
  [service-chart-patterns.md](service-chart-patterns.md)). Each source has
  exactly one owning service, so the stream owner is never ambiguous. A
  service that owns several sources defines one stream per source.
- There is no shared `lfx-events.>` stream, and lfx-v2-helm defines no event
  stream.
- Event streams use limits-based retention (age and size), three replicas,
  and are kept on chart uninstall (`helm.sh/resource-policy: keep`).
- The owning service sets the maximum age for its source based on how long
  its consumers may need to catch up. For example, `identity` keeps at least
  7 days, and `indexer` may use about 72 hours.
- Consumers on event streams (the per-source streams above) are created as
  NACK `Consumer` custom resources in the consuming service's Helm chart, not
  dynamically at service startup. The resource sets the durable name, filter
  subject, deliver policy and acknowledgement policy, so what a service reads
  is reviewed in its chart and cannot be widened at runtime (section 4).
- Consumers are durable. A consumer that starts late, or resumes after
  downtime, continues from its last acknowledged message as long as that
  message is still within the stream's retention. A new consumer chooses its
  deliver policy (`all`, or `new` when history is not needed).
- The consumer resource names the source's stream, which is defined in
  another service's chart. NACK reconciles the consumer once that stream
  exists.

## 7. Related

- `/lfx-skills:lfx-platform-architecture` for how NATS fits into platform
  write, read and access-check flows.
