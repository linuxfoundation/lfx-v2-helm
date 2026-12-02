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
  handles it.
- `variant` is one optional token that acts as an argument to the method and
  is the scope used for access control (for example the object type).

Examples:

| Subject | Collection | Method | Variant |
|---|---|---|---|
| `lfx.indexer.index.committee` | `indexer` | `index` | `committee` |
| `lfx.access_check.request` | `access_check` | `request` | — |

### Event namespace: `lfx-events.`

Every notification:

```text
lfx-events.<source>.<event>[.<variant>]
```

- `source` is the function that publishes. Only the service that owns a
  source may publish under it. This is the one place where the producer is
  part of the subject.
- `event` is the past-tense name of what happened (`created`, `updated`,
  `deleted`, `email_added`).
- `variant` is one optional token, usually the object type.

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

## 3. Delivery

- `lfx-events.>` is always JetStream-backed, read through a durable consumer
  with explicit acknowledgement. It is never used for request/reply.
  Publishers use a JetStream publish and check the acknowledgement, so an
  event that no stream captured fails at the publisher instead of being
  silently dropped.
- Streams bind only subjects under `lfx-events.>`.
- The RPC namespace (`lfx.`) is core NATS. No stream may bind a subject under
  `lfx.`: a stream that matches an RPC subject makes JetStream answer the
  requester with its own publish acknowledgement instead of the handler's
  reply. Listed exceptions, until their migrations finish:
  - `lfx.index.>`, captured by the indexing stream until the producers have
    moved to `lfx.indexer.index.<object_type>`.
  - `lfx.user-email.changed`, which moves to the event namespace.
- Every RPC that changes platform state replies `OK` or
  `ERROR: <class>: <text>`, where `class` is:
  - `transient`: the caller retries.
  - `rejected`: the caller must not retry.
- An RPC with no reply is allowed only for idempotent, loss-tolerant actions
  such as cache hints.

## 4. Access control

- **RPC subscribe:** only the owner of a collection may subscribe to
  `lfx.<collection>.>`. Callers publish to it and receive replies on their
  own `_INBOX.>`. A service that could subscribe to a request subject could
  forge success replies and clear a producer's durability marker.
- **RPC publish** is scoped by variant: a service may publish
  `lfx.indexer.index.<type>` only for the object types it owns. For example,
  only the meeting service may publish `lfx.indexer.index.meeting`.
- **Event publish:** a service may publish only under
  `lfx-events.<its-source>.>`. The indexer is the only publisher under
  `lfx-events.indexer.>`.
- **Event subscribe:** any service granted read access may consume, through a
  durable consumer whose filter subject limits what it reads (for example
  `lfx-events.indexer.*.committee_member`).

### Example permission sets

These allow-lists are a template for per-service NATS authorization. They
assume one stream per event source (see section 6): `indexer_events` binds
`lfx-events.indexer.>`. Consumers are durable and created by the consuming
service; JetStream API subjects are scoped to the stream and durable name the
service owns.

Publishers that use a JetStream publish receive the acknowledgement on their
`_INBOX.>`; no `$JS.API` permission is needed to publish.

**Indexer**

```yaml
publish:
  allow:
    - "lfx-events.indexer.>"
    - "lfx.access_check.>"           # Example of an RPC the indexer calls.
    - "$JS.API.CONSUMER.INFO.index-events.indexer"
    - "$JS.API.CONSUMER.MSG.NEXT.index-events.indexer"
    - "$JS.ACK.index-events.indexer.>"
subscribe:
  allow:
    - "lfx.indexer.>"
    - "lfx.index.>"                  # Grandfathered, until retired.
    - "_INBOX.>"
```

**committee-service**

```yaml
publish:
  allow:
    - "lfx.indexer.index.committee"
    - "lfx.indexer.index.committee_member"
    - "lfx.indexer.index.committee_settings"
    - "$JS.API.CONSUMER.CREATE.indexer_events.committee-service.lfx-events.indexer.*.meeting"
    - "$JS.API.CONSUMER.INFO.indexer_events.committee-service"
    - "$JS.API.CONSUMER.MSG.NEXT.indexer_events.committee-service"
    - "$JS.ACK.indexer_events.committee-service.>"
subscribe:
  allow:
    - "lfx.committee.>"              # Collection owned by committee-service.
    - "_INBOX.>"
```

**meeting-service**

```yaml
publish:
  allow:
    - "lfx.indexer.index.meeting"
    - "lfx.indexer.index.past_meeting"
    - "lfx.committee.get"            # Example of an RPC it calls.
    - "$JS.API.CONSUMER.CREATE.indexer_events.meeting-service.lfx-events.indexer.*.committee_member"
    - "$JS.API.CONSUMER.INFO.indexer_events.meeting-service"
    - "$JS.API.CONSUMER.MSG.NEXT.indexer_events.meeting-service"
    - "$JS.ACK.indexer_events.meeting-service.>"
subscribe:
  allow:
    - "lfx.meeting.>"                # Collection owned by meeting-service.
    - "_INBOX.>"
```

What these show:

- The meeting service cannot publish `lfx.indexer.index.committee`; only its
  own object types are listed.
- No service except the indexer can publish under `lfx-events.indexer.>`.
- Only the indexer subscribes to `lfx.index.>` and `lfx.indexer.>`.
- A consumer's filter subject is part of the `CONSUMER.CREATE` subject, so a
  service can only create a consumer that reads the object types it was
  granted.

To derive the allow-list for a new service:

1. Subscribe to `lfx.<collection>.>` for each collection it owns, plus
   `_INBOX.>`.
2. Publish to each RPC subject it calls, and to
   `lfx.indexer.index.<type>` for each object type it owns.
3. Publish to `lfx-events.<source>.>` for each event source it owns.
4. For each durable consumer, allow `CONSUMER.CREATE` with its filter,
   `CONSUMER.INFO`, `CONSUMER.MSG.NEXT` and `$JS.ACK` for that stream and
   durable name.

## 5. Classification of existing subjects

| Subject | Status |
|---|---|
| `lfx.index.<object_type>` | No collection; grandfathered. Remains JetStream-captured until producers have moved to `lfx.indexer.index.<object_type>`, then retired. |
| `lfx.indexer.index.<object_type>` | New. Conforms. |
| `lfx.v1.index.>` | To be removed. |
| `lfx.access_check.request`, `lfx.access_check.read_tuples`, `lfx.auth-service.*` | Conform to the grammar. The collection names are components, not functions, and are not renamed. |
| `lfx.lookup_v1_mapping` | No collection; grandfathered, not renamed. |
| `lfx.fga-sync.update_access`, `.delete_access`, `.member_put`, `.member_remove` | Conform to the grammar. Replaced by `lfx.indexer.index.<object_type>` and then retired. |
| `lfx.<object_type>.<action>` (indexer events, for example `lfx.committee.created`) | Migrate to `lfx-events.indexer.<action>.<object_type>`. The indexer publishes both forms until every consumer has moved. |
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
  exactly one publisher, so the stream owner is never ambiguous.
- There is no shared `lfx-events.>` stream, and lfx-v2-helm defines no event
  stream.
- Event streams use limits-based retention (age and size), three replicas,
  and are kept on chart uninstall (`helm.sh/resource-policy: keep`).
- The owning service sets the maximum age for its source based on how long
  its consumers may need to catch up. For example, `identity` keeps at least
  7 days, and `indexer` may use about 72 hours.
- Consumers are durable. A consumer that starts late, or resumes after
  downtime, continues from its last acknowledged message as long as that
  message is still within the stream's retention. A new consumer chooses its
  deliver policy (`all`, or `new` when history is not needed).
- Read limits within a source use the consumer filter subject and the
  permissions in section 4.

## 7. Related

- `/lfx-skills:lfx-platform-architecture` for how NATS fits into platform
  write, read and access-check flows.
