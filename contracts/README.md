# Knowledge Provider Contracts

This directory is the only editable source of truth for Knowledge ingestion and
retrieval provider contracts. Generated fixtures and downstream client models
must not be edited as substitute schemas.

## Artifact ingestion

- Current compatible major: `artifact/v1`
- Request schema: `artifact/v1/knowfeed-knowbase-artifact.schema.json`
- Release manifest and digest: `artifact/v1/contract-manifest.json`
- Producer: Knowfeed App
- Provider/consumer: Knowledge App

The v1 contract accepts exactly one immutable, versioned `s3://` object. The
provider resolves it with its own read-only identity and verifies storage
version, size, media type and SHA-256 before any RAGFlow upload. Database IDs are
lineage only; the provider never calls back into the Info database to resolve an
artifact.

Breaking changes require a new major directory and a dual-version migration
window. CI publishes the schema together with its SHA-256 digest.

## Retrieval and citation

- Current compatible major: `retrieval/v1`
- Request schema: `retrieval/v1/knowledge-retrieval-request.schema.json`
- Provider response schema: `retrieval/v1/knowledge-retrieval-response.schema.json`
- Browser-safe citation schema: `retrieval/v1/citation.schema.json`
- Release manifest and digests: `retrieval/v1/contract-manifest.json`
- Provider: Knowledge App
- Service consumer: Research App

Clients submit stable `dataset_key` values only. RAGFlow dataset, document and
chunk identifiers are private provider bindings and are never domain identity.
Every Evidence item is traceable through a stable Knowledge document/version
to an Info document/version. Browsers receive only the citation projection,
including an authorized same-origin source path instead of a raw provider URL.

Breaking changes require a new major directory. Additive optional response
fields remain compatible, but consumers must pin the manifest digests and run
consumer-driven contract tests before accepting a provider release.

## User data v4 (`user-data/v2`, SDD 0043)

KnowMart uses its exchanged user token for GET /public-cards (name filter,
one-based page, up to 20 cards), POST /favorites (operation, material_id,
version_no and expected revision) and GET /favorites/{operation}. All paths
are relative to /api/internal/v2/user-data. Each response is private and
uncacheable. KnowBase returns the original receipt on an identical decision.
A lookup never repeats it. A favorite locator confers no access, does not
create a holding and is removed only from the owner's library. The additions
to the schema are PublicCard, PublicCards, FavoriteDecision and FavoriteReceipt.

KnowBench checks GET /reading-references/{reference} with the same user's
exchanged token. ReadingReference and ReadingPin identify the original version,
reading, row and optional half-open Unicode range for one purpose. The reference
expires after 15 minutes and can be withdrawn. Checking it returns no text or
notes and grants no right to disclose data or execute a task.

For original delivery, KnowFeed verifies `PublicOriginalRead` or one
`CollectedOriginalRead` per beneficiary and demand item. Both attest to the
accepted material, version, creation flag and SHA-256. The private receipt also
identifies the beneficiary and item. Neither attests to any reading. Public
references accept only the subject and item reference. KnowFeed verifies the
recorded count in `ReferencesRead` before requesting processing.

- Schema: `user-data/v2/user-data.schema.json`, generated from
  `knowbase-backend/app/app/interfaces/schemas/` (`user_library.py`,
  `user_runs.py`, `user_resolution.py`) and the shared models in
  `app/domain/processing_order.py`. `tests/test_user_library_contract.py`
  keeps it byte-identical. `user-data/v1` (per user x app partitions, SDD 0042)
  was removed on 2026-10-28 (decisions ⑰); all apps call v2.
- All paths are under `/api/internal/v2/user-data`. Materials are no longer
  partitioned by app: a user token's `azp` only names the app acting for the
  user, and what an app sees is governed by the user's consent (`app:<app>`).

Resolution append, replacement and refresh commit only against the revision read before
resolving. If another write wins, the provider returns HTTP 409 `resolution_changed`
without creating a revision or overwriting the winner. Callers must reload before
retrying; this is not a completed proposal or a confirmation. Request/response schemas
are unchanged: the expected base revision is an internal repository condition, not a
new client field. This guards overlapping resolution work, not a user's edits based on
an old page after the other write has already finished. It also does not make a timed-out
append idempotent: replaying an existing need key still returns `need_key_taken`.

Only the owner's KnowBase web session can change display preferences. The
internal account routes and both unused account shapes have been removed.
A decision covers newly uploaded or privately collected materials for each
selected app. It does not change earlier versions or grant runtime access.

| Caller | Authorization | What |
| --- | --- | --- |
| The user, via an app backend | user token | materials, versions, descriptions, licences, shelf, uses (`app:*`, `market`, `expert:*`), platform consents (items may be empty: an account-level consent to the process), subscriptions (knowfeed only), run grants (delegation, session, incubation), conversion of outputs, reads log, renditions, lookup, resolutions, confirmations, preferences (read only) |
| knowlab | `knowbase:user-data-grant-test` | test and platform run grants (a machine rerun grant may also carry the test set's public originals, the author's references and frozen bindings next to the `platform:knowlab:rerun:` items, and may carry none of the latter: `platform_use` names the process then, and the user's consent to that process must still be live; an operator grant carries platform items only), ending platform processes, reading whether a process's consent is still there (`GET /service/platform-processes/{kind}/{ref}?subject=`, read-only, `live` = how many items are still consented; 0 means the user withdrew it in knowbase) |
| knowlab | `knowbase:user-data-directory` | pushing the expert directory, freezing bindings at delivery (each frozen item comes back with its pinned version's `sha256` and the licence at that moment, for the manifest v2 `bindings`; a version is frozen once: freezing it again returns what was frozen the first time, version, licence and digest alike; `preview: true` returns what would be frozen without writing, for the pre-check), checking the bindings before review (`/service/expert-bindings/check`, read-only; items may carry `basis_ref` = `expert:<id>@<version>` to also get the licence frozen with it as `frozen_license`); voiding a freeze that never reached knowmart (`POST /experts/{id}/versions/{v}/freeze/void`, refused with 409 `frozen_in_use` once anyone but the author was granted on it); raising a frozen licence when turning own use public (`POST /experts/{id}/versions/{v}/frozen/{material}/license` with `{author, license, attest: true}`: upward only, the current licence must reach the target, logged in the material's licence history) |
| knowbench, knowlab | `knowbase:user-data-output` | writing the output zone |
| knowfeed | `knowbase:user-data-supply` | handoff checks, pending processing, processing grants, renditions, checking confirmations, checking a subscription scope consent is still live before making new requests |
| knowbench, knowlab, knowfeed | `knowbase:user-data-read` | reading by run grant, releasing grants |
| knowmart | `knowbase:user-data-purchase` | recording a purchase as a holding, checking the exact active trade lines for either party in batches of up to 200 (`POST /service/purchases/check`, read-only, no grants), checking in bulk whether listed material is still offered (`/service/market-offers/check`, read-only); checking an expert's bindings when a manifest arrives and in the periodic sweep (`/service/expert-bindings/check`, read-only: per item `live` / `deleted` / `disabled` / `gone`, the author's licence, the frozen licence when `basis_ref` is given, and `shareable` = live and at least `via_expert`, the frozen licence included; SDD 0043 section 4.3) |

The user-token `POST /resolutions/{id}/refresh` rechecks a resolution owned by
both the authenticated subject and the acting app (knowbench or knowlab). It
uses the same resolver as the service-token `/service/resolutions/{id}/refresh`:
settled selections stay pinned, unmet needs are checked again, and unchanged
results return the current revision. It neither confirms a list nor grants or
collects data. An unknown or differently owned resolution returns 404
`resolution_not_found`; a missing HTTP route is an infrastructure failure, not
an invalid user choice. The response remains `ResolutionRead` in `user-data/v2`.

User tokens may be acting for knowbench, knowlab, knowmart or knowfeed
(`USER_TOKEN_APPS_JSON`). knowfeed only forwards the user's consent to a
subscription's scope (SDD 0043 section 10, 0045 section 2.1): a token acting for
knowfeed reaches `GET /subscriptions` and `PUT`/`DELETE
/subscriptions/{id}/revisions/{n}` only, and gets 403 `user_token_app_denied`
everywhere else.

For private uploads the KnowBase web client uses the owner's session at
`/api/web/v1/library/materials/{material_id}/versions/{version_no}/processing`.
GET lists each reading, rule and current result. POST accepts one free offer with
its quote and a fresh operation UUID. DELETE on `/{operation}` withdraws that
attempt. GET with `?operation=` retrieves the original receipt. The upload
checkbox requests only applicable body and page text. Table extraction needs
separate approval.

A quality return pauses that reading. The owner's library lists the most recent
30 batches plus every batch with a pending request at
`GET /api/web/v1/library/uploads`. Each entry gives `batch` and `pending`.
Read `GET /api/web/v1/library/uploads/{batch}` for each item's `returns`.
Submit a requested explanation once under
`POST /api/web/v1/library/uploads/{batch}/{item}/returns/{request}` with
a fresh `operation` UUID and `answer` (1–240 characters). If the response is
lost, read the same batch and match the request and reply operation. This
does not replace the original, request a reading or reopen an authorization.

For each disclosed or collected delivery the KnowFeed fetch worker and its
scheduled checks call `GET /processing/handoffs/{handoff}` with
`knowbase:user-data-supply`. Send the ASCII JSON `HandoffItem` in
`X-SunMoon-Item` with the same handoff, subject, item reference, material,
version, digest, requested reading kinds and any required facts.
`HandoffResult` binds the request digest to a result per kind. A ready reading
identifies the approved operation, rule, edition and digest. A table under
review reports evidence, balance, mapping or missing fields. Verify both the
request digest and the complete set of requested kinds. Only an explicit
`missing` with a matching rule can lead to a new order. The scheduled check
only reads. It never resubmits a delivery, issues a grant or orders a file.

For channel returns KnowFeed's scheduler also reads
`GET /processing/returns?after={sequence}&limit={limit}` with
`knowbase:user-data-supply`. Start at zero and use a limit of 1–200.
Only advance after persisting the strictly increasing `SourceReturn` records.
Match the return operation, original reading operation (`source`), handoff,
material version, digest, kind and rule to one retained delivery and fetch
attempt. A mismatch stays unresolved. Only the active assignee may inspect
the original attempt. A returned reading reports `review` with reason
`source` and keeps its prior edition when known. Other readings are unchanged.
A return never permits another fetch, grant or charge.

KnowFeed consumes [reading-orders/v1](reading-orders/v1/orders.json) with
`knowbase:user-data-supply`. All sources use a single `ProcessingOrder` with
owner, material ID, version number, operation UUID, reading kind and rule.
For uploads and approved retries, take the complete order from
`GET /processing/pending`. Keep the handoff on a retry of a supplied reading.
Read only the authorized original. Do not contact the channel or reissue the
failed operation. For initial disclosure and collected originals, persist the
operation before claiming, include the accepted delivery's `handoff` UUID and verify the demand still needs
this reading. Send the order once to `POST /processing/grants`. The grant covers
only the original and one result with that reading and rule. If the demand
is withdrawn, submit the same order to `POST /processing/withdrawals`.
The owner can inspect and withdraw a collected attempt in the web client.

After a lost response use only `GET /processing/attempts/{operation}` and
match the returned order. Hold unresolved operations and legacy attempts for
review. Retry a recorded failure only with a fresh authorization and operation.
Run `python -m scripts.export_original_evidence --write` from the backend app
to update the schema, KnowFeed model and lock together.

KnowFeed uses the claimed grant to post UTF-8 to
`/processing/grants/{grant}/renditions/text` with optional `title` and
`published_on`, or page-numbered rows to `.../renditions/pages`. Keep an
empty text for a page without words. Page numbers start at one and are unique.
Use `.../renditions/table` with `failed_reason` only for an extraction failure.

For table results, KnowFeed posts `SourceRowsIn` to `.../facts`. Send the
authorized `processor_version`, `raw` evidence and extraction `problems`.
Each printed amount retains the statement, row, page, unit, currency, period
and scope. Wrapped labels carry the page, row and printed fragment of each part.
KnowBase validates the source, applies its approved mapping once, records missing
evidence and runs the applicable checks. Caller-supplied standard rows are
rejected, including an empty list. A ready table can have missing standard
values. Check each requested field. A duplicate delivery must match the original
source digest even after a rule change. Check an uncertain write by operation.
The rendition hash covers the canonical raw and derived values and their lineage.
Reading a pinned rendition by grant returns the text, or the pages in the same JSON
shape.

The version's `GET .../renditions` returns `ReadingEdition` rows for the library
and the owner API. Only an approved, ready edition marked `current` is the
default for a given version and reading. A larger edition number conveys no
approval. If selection is unresolved, no edition is the default. An explicit
pin can still open an approved historical edition under a live grant. Fact
references resolve the original rows under the same access checks, including
the exact material version and any reading pin. Each fact and metric input
includes `reading_status`. A `corrected` row has a different approved default.
An `unconfirmed` row has no confirmed default. Both retain the cited value,
edition and location. Selection never changes the
`RenditionRead` returned for the original processing operation.

KnowBench uses `GET /outputs/available` with the existing output-service identity and
the original beneficiary, task ref, run ref and filename to check a previously
released output. It returns the exact material ID, version and hash only while the
output is live and the beneficiary still holds that version. `GET /outputs/lookup`
returns the original write receipt for idempotent recovery. To use a released
output as a method input the owner converts it to data and confirms its use.

When the workbench queries facts, reads references or calculates a metric, the
registered operations `query_facts`, `read_facts` and `query_metric` require
revision 2. Their `/api/internal/v1/functions/{name}/2` responses carry
`source.reading_status` on each value, including each metric input. Unsupported
revisions are rejected before a library read. Use
`python -m scripts.export_query_bindings --write` in the provider backend to
refresh the workbench binding. The function center stores the immutable
descriptor and digest. After an uncertain registration, reconcile by GET on
that same name and revision and verify the digest before using it.

Service scopes follow the cross-app `<target>:<relation>` convention. knowbase
checks each relation per caller: `SERVICE_AUTH_<RELATION>_CALLERS` lists the
callers and each caller has `SERVICE_AUTH_<RELATION>_<CALLER>_AUDIENCE` (its
client id), `_SUBJECT_ALLOWLIST` and `_REQUIRED_SCOPE` (`knowbase:<relation>`);
the hyphens in a relation become underscores
(`SERVICE_AUTH_USER_DATA_READ_CALLERS`).

## Standardization in the data administration console

The admin browser uses `/api/admin/v1/user-data/standards` with the selected
KnowBase staff identity. This is separate from the KnowFeed delivery contract.
Intake and standards staff use `GET /fields` and `GET /fields/{row}` to check
accessible public source rows, comparisons and conversion inputs. The item ID,
version, table edition and row ID must stay together. Private tables are outside
this view.

Standards staff use `GET /rules`, `GET /choices/{row}` and
`GET /drafts/{draft}` to review definitions, current edits and the most recent
trial for the exact revision. Saving with `POST /drafts` or testing with
`POST /trials` additionally requires current draft authority. Supply the base
revision and table digest for edits, and the saved version, digest and independent
expectations for a trial. A trial never changes an official fact. A change of
draft invalidates prior trial evidence for release. On a lost reply the original
operator uses `GET /receipts/{operation}` and keeps the same operation ID.
Recheck the source and the current revision before another decision.

After a successful trial including the historic row, the console calls
`GET /impact/{draft}?offset=0`. Each page contains up to 20 accessible
disclosure versions, their original and table digests and covered periods.
The scope digest covers the complete list, including other pages,
comparative columns and each table’s ordered source rows. The reviewer calls
`POST /reviews` with the operation ID,
draft, version, base rule, draft digest, trial ID, scope digest, decision
(`accept`) and reason. A return or approval records a single decision for
that trial and scope. Neither changes facts or initiates processing.
Changed evidence requires a fresh preview. The same receipt lookup applies.

KnowBase uses the dedicated `knowservice:standard-conflict` service
identity to check the current operator against actual draft and trial
contributors. The two APIs share the definition generated from
`sunmoonun/scripts/roles/standard_check.py.in`. An unavailable, missing or
stale relationship cannot authorize the operation. The browser receives
eligibility and the decision without staff identifiers.

The publication operator submits `POST /releases` with the six reviewed
references (draft, version, base, digest, trial and scope), the accepted
review ID, a reason and a new operation ID. The rule and its batch are
recorded together. New public disclosures use the published rules. Existing
tables keep their approved result until their own checks pass. The worker
reuses the exact stored source rows and requests no processing grant.

The same console uses `GET /releases` and `GET /releases/{publication}` to
inspect batches and individual attempts. `POST /controls` requires the
publication, its last observed decision ID in `expected`, an operation ID,
action and reason. Pause and resume apply to unsent items. A retry requires
a confirmed failed attempt in `failure`. For rollback the operator checks
`GET /releases/{publication}/rollback` page by page and submits that preview’s
`scope`. A new publication or a change in eligible results invalidates it.
Only verified, applicable earlier results can be restored. The original
operator retrieves any lost decision with `GET /receipts/{operation}`.

## Data request (`data-request/v1`, SDD 0043 section 3.1)

- Schema: `data-request/v1/data-request.schema.json`, generated from
  `knowbase-backend/app/app/interfaces/schemas/data_request.py`; the vocabulary it
  draws its types and formats from is `data-request/v1/vocabulary.json`, the chart
  of accounts `data-request/v1/chart-of-accounts.json`; digests in
  `data-request/v1/contract-manifest.json`
  (`tests/test_data_request_contract.py` keeps them byte-identical).
- This is the one definition of "one item of data a task needs": subject (or none),
  type, period rule, edition, topics, industry, formats, counts, reading, why, and
  whether it is essential. Since 2026-10-28 (decisions ⑭) the expert manifest no
  longer declares data needs: step 0 of each task, run by the user's own model,
  proposes these items from the expert's logic and the user's question, and the user
  confirms or edits them. knowbench (tasks) and knowlab (tests) write the same models
  and pin the schema digest in a lock; knowfeed pins the vocabulary and the chart. A
  vocabulary change changes the digest.
- Replaces `knowbot-data-needs/v2` (never released).

## Confirmation versus collection progress

A user-data confirmation is an authorization snapshot with a seven-day validity,
not proof that a supply job was submitted or remains active. Resolution returns
`to_confirm` while the requested material/reading is absent; it must not infer
`waiting` from another task's unexpired confirmation. The consuming application
tracks its own demand ID and polls Knowfeed for actual progress. Existing
confirmations remain valid for authorized admission and grant renewal; this fix
does not delete confirmation records or change the wire schema. Legacy stored
`waiting` results should be refreshed before a new task proceeds.

### KnowBench formal-method reads (`user-data/v2`)

An authenticated material owner using KnowBench can post a `MethodParentRequest` to `/method-parent-grants` to pin one task, original version, SHA-256 and expiry. This grants access exclusively through an approved method invocation. To reuse an existing owner-issued delegation, its reference must be bound to the same formal task. An owner posts `MethodReadConsent` to `/run-grants/{grant_id}/method-read-consents` and can revoke it with DELETE at the same path followed by `/{method_call_id}`. The parent and leaf grants must both be active when the bytes are released.

The data MCP tool `read_method_input` takes `material_id` and `version_no`. The short-lived KnowBench token must name only this tool and sign the task, exact method invocation path, purpose and pinned input. Its structured result contains `text` and a `source` receipt with `material_id`, `version_no`, full `sha256`, `grant_id` and `method_call_id`. This operation supports a displayed, owner-held UTF-8 text original up to 16,000 bytes.
