# Manual NDM capture matching

Development implementation for the admin panel, 8 December 2026. Writes belong to the Treetracker service; Admin API only forwards the original verified bearer identity. The standalone module lives in `server/matching` with its own pinned Node 22 dependencies. It does not start or expose the legacy unauthenticated/gateway-dependent routes.

## Review policy

The upstream matching tool compares captures with nearby trees, supports matching/new-tree decisions and shows observation history. Its repository uses a six-metre radius; its materialized unmatched queue also applies a thirty-day age rule. This manual NDM implementation makes the policy explicit: active approved unmatched captures, trees within six metres, at least thirty days since the tree's first active observation, and an incoming observation newer than every existing active observation. Suggestions are not automatic matches and GPS distance alone is not identity evidence.

Select one active Stakeholder organization. A capture's planting organization determines matching scope; project is recorded for context and can change between observations. Grower primary membership does not determine scope. A grower can belong to many organizations. A candidate tree must have all active observations associated with the selected organization. Its observations may belong to different projects, including null-project sessions. Trees with mixed/unknown organization history are excluded for reconciliation rather than exposing another organization's images. Matching never merges across organizations, reassigns a tree, rematches a capture or transfers assets. Unmatched token-linked captures are blocked.

A verifier can also mark a capture as the first observation of a distinct tree during approval. After approval commits, the matching owner creates that tree using the persisted verification intent and capture version. The flag is explicit, defaults off, and is available per capture or as a confirmed session-wide default with individual exceptions. It is independent of the tree's age.

A verifier uses the existing `verify_captures` organization permission; organization SaaS administrators and platform administrators have the established administration exemption. The owning endpoint independently checks RS256 signature, issuer, expiration, authorized client and numeric organization claim → active Stakeholder mapping. No new Keycloak role or configuration mutation is performed.

## Commands and audit

`GET /admin/matching` accepts bounded pagination and optional session/project/capture/date filters. `GET /:captureId` returns the current capture, policy and up to fifty candidates; truncation is explicit. `GET /:captureId/trees/:treeId/history` returns scoped paginated observation photos. `GET /history` lists organization-scoped matching audit. `POST /:captureId/decision` requires a request UUID, capture version, and either a candidate tree UUID/version or explicit distinct-new-tree confirmation.

The transaction locks idempotency, organization matching scope, involved session allocation keys, capture and target tree. It rechecks approval, versions, organization scope, date and distance after locks. Project changes do not disqualify an otherwise eligible same-organization tree. Existing-tree matching updates `capture.tree_id` and the tree's latest observation snapshot atomically. Unknown incoming species/morphology/age do not erase known tree values, and existing tree attributes are preserved. New-tree matching creates one tree and association atomically. Stale or changed decisions fail instead of overwriting another reviewer. Request hashes protect retries; each capture has one immutable matching event. Corrections need a separate reviewed workflow rather than editing history.

`20261208120000-capture-matching-audit` creates `treetracker.capture_matching_event`, recording actor, source versions, previous latest-capture pointer, organization/project, reason, policy, distance, decision and time. The migration is schema-only, with no backfill or automatic matching. It was rehearsed/applied only in verified dev. Existing capture IDs, ownership, token links and contract/payment allocations are preserved.

```mermaid
erDiagram
    TREE ||--o{ CAPTURE : observed_by
    CAPTURE ||--o| CAPTURE_MATCHING_EVENT : reviewed_once
    TREE ||--o{ CAPTURE_MATCHING_EVENT : chosen
    SESSION ||--o{ CAPTURE : contains
    PROJECT ||--o{ SESSION : scopes
```

## Publication and other writers

New-tree creation records a raised `TreeCreated` outbox event in the existing owner format. This module does not publish it, issue tokens or send money. Existing-tree matching does not fabricate another TreeCreated event. CaptureCreated publisher/reconciliation remains separate pending work. The manual module's retries are safe, but this is **not** a claim that unrelated old automatic matchers or legacy Tree PATCH/create callers are idempotent with it. Coordinate those writers, honor existing associations and adopt shared locks before production rollout. Keep old automatic publishers/matchers out of this manual demo deployment; do not enable generic outbox delivery as part of this change.

The Admin API session-project correction path shares the matching organization/session locks and refuses corrections to sessions with active tree-matched captures. This prevents a routine project edit from silently splitting an existing physical tree's history. Existing contract-capture protections remain. The old legacy service has not been exposed as a fallback.

## UI and fixtures

The NDM screen keeps side-by-side photographs, dates/distances, observation history, skip/pagination, date/project/session/capture filters, grower-profile access and location links. It adds an optional matching note, distinct-tree confirmation and paginated audit trail. Entry points preserve organization plus relevant session/project/capture context: Verify success and unmatched approved cards, Tracking Sessions, grower-session rows and Projects. Dashboard/Captures queue links do not reinterpret legacy numeric capture IDs as NDM UUIDs.

`synthetic-matching-20261208-v1` adds separate labelled examples to the existing FCC and 00ESEA demo projects: three eligible revisits and one distinct-tree example per organization. Baseline 4 November, revisit 7 December; dates are after synthetic registration/enrollment. No existing observations are rewritten. See Admin API `dev/fixtures/matching-observations.cjs`; it defaults to rollback and requires explicit verified-dev application.

## Run and verify

```sh
cd server/matching
npm ci --ignore-scripts
npm test
# PostgreSQL fixture needs private DATABASE_URL / PGSSLROOTCERT supplied externally.
node postgres-fixture.cjs
```

The PostgreSQL fixture refuses other databases, runs inside an outer transaction and rolls back all rows, trees, events and audit records. It covers radius/age exclusions, same-organization cross-project eligibility, approval requirement, existing/new tree commands, latest pointer, stale versions, idempotency/hash conflicts and token reconciliation. Auth tests cover signature/client/issuer, organization scope, verifier permission, explicit platform organization and read-only refusal.

The demo package adds a fifth loopback-only owner container; no new public port. Configuration stays outside images. `MATCHING_DATABASE_URL` optionally supplies a dedicated credential. The demo root API points at loopback port 3009; native local testing uses 3019. Plesk must be rebuilt separately; a GitHub push or local native test does not update containers. Production rollout and full legacy integration tests remain separate.

The legacy root CI does not automatically execute this nested Node 22 suite. `docs/ndm-matching-ci.patch` is a maintainer-applicable standalone CI job; current credentials lack workflow write scope, so workflow files are unchanged.


## Review aids and optional notes — 10 December 2026

The client displays a ten-segment 1–10 **proximity** score for each eligible candidate and the selected candidate on the capture side. It uses distance alone within the six-metre radius; date order and organization ownership remain eligibility rules. Project does not restrict candidate eligibility. It is not an image-similarity score, calibrated probability, or automatic matching decision. Close but visibly different demo candidates deliberately demonstrate this limitation.

Dragging a current candidate photo onto the capture selects it; the verifier must still press Confirm match. The payload includes both IDs and versions; stale or unrelated drags are ignored. Click selection remains available.

Migration `20261210120000-optional-matching-note` makes audit `reason` nullable and bounds any supplied note to 2,000 trimmed characters. Omitted, empty and whitespace-only notes normalize to NULL and share the same idempotency hash. Actor, decision, versions, timestamp, organization/project, distance and policy remain mandatory audit evidence. Existing reasons are preserved. The down migration refuses to fabricate notes if NULL entries already exist. Apply this migration before deploying the optional-note owner/client; the original migration is unchanged.

## Operator review queues — 16 December 2026

`GET /admin/matching` additionally accepts `reviewMode=all|candidates|unregistered`. The API defaults to `all` for backward compatibility; the updated client defaults to `candidates`, except an explicitly deep-linked capture opens in `all`. The response echoes `reviewMode` and `sort=oldest_first`. `candidates` requires an eligible earlier tree; `unregistered` is the complementary no-candidate queue, **not proof of a new tree**. Scope, date/capture/session filters and pagination apply to each task.

The eligible-tree SQL is shared with detail/decision revalidation, including all-active-history organization checks. Project filters still select which incoming captures appear in the queue; they do not constrain a candidate tree's prior project history. The companion Admin API forwards the task choice to this owner. PostgreSQL rollback fixtures check that a valid revisit from another project appears in candidates, a far observation appears only in unregistered, and invalid task values fail closed.

The client provides a responsive two-photo comparison, enlargement/history, one candidate at a time, explicit selection and confirmation, optional collapsed notes, contextual save feedback and stable retry IDs. Candidate reordering or source-version changes cannot silently substitute the reviewed evidence. Browser acceptance is tracked in the client `docs/capture-matching-operator-review.md`; it remains pending until manual reauthentication and local owner reload are complete.

## First observations from Verify

The Verify flag means **a distinct tree is being tracked for the first time**, not a young tree. Individual flags and a session-wide draft default (with individual exceptions across pages) require explicit approval confirmation. Unflagged approvals remain unmatched; rejections create no tree. Multiple photographs of one tree must not be bulk-marked as distinct first observations.

The Admin API saves per-capture intent and the exact processed-capture version in `field_data.capture_verification.annotations`. It then forwards the original bearer to `POST /admin/matching/first-observations`, identified by verification request and organization UUID. The owner independently authenticates/authorizes, reads approved persisted flags and delegates each tree creation to the existing locked/versioned matching workflow. Matching audit policy records the verification request; one raised TreeCreated event is retained. No publisher, token or payment is triggered.

Interrupted registration is visible as pending after a successful approval. The approved capture list and approval notice offer retry without another approval. Stable command IDs and prior audit recognition prevent duplicate trees; a source edited since approval needs reconciliation instead of a silently refreshed version. Work per owner call is time-bounded; unfinished observations can be retried. This is deliberately not a distributed all-or-nothing approval/tree transaction. A capable owner is checked before flagged approval. Existing unflagged request fingerprints are preserved.

No new columns or migration are introduced. The existing verification-audit migration and read access to that table are prerequisites for the owner. Deploy client, Admin API and matching owner together. The new-tree-first suggestion workflow remains separate work.
