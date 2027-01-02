# Knowledge Provider Contracts

原件与读法分别由 `user-data/v2` 和 `reading-orders/v1` 约束。KnowBase 在本人有权使用的正文读法获准后，按读法版本分别建立网页和证据索引。调用方无权提交任意存储引用建索引。

## 资料库网页的读取回执

KnowBase 资料详情页以本人会话请求 `/api/web/v1/library` 下的 `GET /materials/{material_id}/reads`（所有者）或 `GET /my-reads?material_id=…`（本人取得）。两者都要传 `version_no`。默认查询选中版，显式查看全部版本才传 `all`。授权页的本人总表可省略资料与版本。翻页沿用原条件和末条回执号 `before`，不接受重复、未知条件或越界游标。

版本下的人员查阅数只计该过程、该版的内容回执，格式查询单列。撤回预览汇总整个过程的交付与在途记录。资格检查、签出授权、任务绑定与归档许可限制均不能证明内容已经交付。

本人在「使用记录」或资料详情展开智能整理读取时，沿原回执查看费用。`reading.kind=organization` 的 `bill` 仅在本人、版本和摘要、读取号、任务、请求、修订及已确认的用量依据相符时返回 `currency` 和 `billing_reference`。其余返回 `null`，保留读取回执并提示待核。所有者查看他人的使用时不返回 `reading` 内容。和整理详情共用 `knowservice.usage`，点开时只交账单引用、币种、账务页签和来源应用，KnowService 重新核对当前本人。重查不重复派工或计量。

## 原文检索

阅读页只查本人打开的版本。会话与专家通过工作台的 `search_evidence` 请求本次范围内的原文证据，查询定义和版本由 `knowbase-backend/app/scripts/export_query_bindings.py` 导出。业务接口不接收搜索引擎的数据集编号或外部文档编号。读法授权和证据位置按原资料版本复核。

## User data v4 (`user-data/v2`, SDD 0043)

KnowBench reads the current `GET /resolutions/{id}?upload_for={task_uuid}`
with the owner's exchanged token. The service rejects a historical revision or
a different consumer. Only a missing document with a subject and a source
policy allowing a personal upload can receive a link. A source query excludes
upload. `upload_refs` maps zero-based item positions to 15-minute references.
The map is empty on ordinary reads. References are excluded from review
digests and confirmation requests.

The upload page sends only `from=knowbench` and `ref` through login.
`GET /api/web/v1/cross-app/uploads/{ref}` checks the session owner, application,
current revision and item. It returns the prefill, expiry and optional configured
return URL. Missing, expired and inaccessible links yield 404. A temporary 503
can be checked again using the same link. Neither lookup nor return creates an
access grant, changes display or confirms the request.

KnowMart uses its exchanged user token for GET /public-cards (name filter,
one-based page, up to 20 cards), POST /favorites (operation, material_id,
version_no and expected revision) and GET /favorites/{operation}. All paths
are relative to /api/internal/v2/user-data. Each response is private and
uncacheable. KnowBase returns the original receipt on an identical decision.
A lookup never repeats it. A favorite locator confers no access, does not
create a holding and is removed only from the owner's library. The additions
to the schema are PublicCard, PublicCards, FavoriteDecision and FavoriteReceipt.

KnowBench checks GET /reading-references/{reference} with the same user's
exchanged token. ReadingReference identifies one purpose and content version.
Original tables retain their sheet and row. ReadingPin pins page or text
revisions and supports a half-open Unicode range. For a processed table the
personal reader must supply the returned row_id together with its read_id and
number. KnowBase checks that row against the original holder, version and
approved table revision. The resulting kind is facts. FactPin identifies the
revision, digest, raw or standard layer and immutable row_id. The displayed
number cannot select another row. Sheet and range are null. Checking a
reference returns no values, text or notes and grants no right to disclose
data or execute a task. A reference expires after 15 minutes and can be
withdrawn.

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
- Internal paths are under `/api/internal/v2/user-data`. Materials are no longer
  partitioned by app: a user token's `azp` only names the app acting for the
  user, and what an app sees is governed by the user's consent (`app:<app>`).

Append, replacement, refresh and confirmation check the list revision in the
write transaction. A stale write returns HTTP 409 `resolution_changed`. Read the
original list before making a new decision. After an interrupted append, check
the original need keys and revision without resending the operation.

The owner's KnowBase web session handles personal uploads. App tokens can
read authorized materials and versions. They cannot create or append a
personal file. The file picker and version detail share one intake flow
under `/api/web/v1/library/uploads`.

1. `POST /{batch}/{item}` reserves a relative path, byte length and SHA-256
   digest. From version detail, `base` identifies the owner's original
   `material_id` and `version_no` even when the new file has another name.
   These values are fixed for that item. `PUT /{batch}/{item}/parts/{index}`
   fills a missing part.
2. `GET /{batch}/{item}/review?page=0` compares the complete file with
   accessible versions. Confirm a separate copy, a reference to identical
   content or an append to the selected current version. Send the review
   digest, page, choice and destination to `POST /{batch}/{item}/save`.
   An append requires the chosen material and expected version.
3. A changed comparison returns HTTP 409. Keep the uploaded item, review
   the updated choices and obtain a fresh decision. If the outcome is
   unknown, read `GET /{batch}` and match the original item before taking
   any further action. Its saved receipt identifies the actual version.

The owner reviews description changes in the KnowBase web session. Under
`/api/web/v1/library/materials/{material_id}/description`, `POST /preview`
checks the current version, description revision, proposed fields and affected
uses. For changes to identity, the owner must review the differences and give
a reason. `POST /changes` checks the same inputs and preview digest again,
and records one decision per operation. If the response is lost, use
`GET /changes/{operation}` to recover the original receipt. An app's user
token cannot edit a material's description. The web history provides the
operation number only for entries with a recorded decision. Older entries
remain readable and have no receipt.

Only the owner's KnowBase web session can change display preferences. The
internal account routes and both unused account shapes have been removed.
A decision covers newly uploaded or privately collected materials for each
selected app. It does not change earlier versions or grant runtime access.

| Caller | Authorization | What |
| --- | --- | --- |
| The user, via an app backend | user token | read materials, versions and descriptions, licences, shelf, uses (`app:*`, `market`, `expert:*`), platform consents (items may be empty: an account-level consent to the process), subscriptions (knowfeed only), run grants (delegation, session, incubation), conversion of outputs, reads log, renditions, lookup, resolutions, confirmations, preferences (read only) |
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

The same service scope and generated model include `CopyCheck` and
`CopyReceipt`. Only KnowFeed can call `GET /supply-checks` (exclusive UUID
cursor `after`, `limit` 1–200). A check binds a disposal record and revision,
step operation, request time, collected owner, material, numbered edition,
arrival, original handoff, source revision and content digest. It permits no
read of the user's bytes and no early retirement. Check the matching verified
delivery and its own storage generation. Leave a missing or ambiguous match
pending. Send the complete check, delivery and generation UUIDs and observation
time once to `POST /supply-checks/{operation}`. A retained copy requires a
verified future retention deadline. A cleared copy requires the original
retirement UUID and verified absence of that generation. KnowBase holds the
edition until each affected handoff is confirmed. An identical receipt
returns the recorded result. Conflicting and withdrawn requests return 409.
After an uncertain response only `GET /supply-checks/{operation}` can be used.
A null result is still unconfirmed. The owner's progress shows the result
and any independent retention term without the supplier's identifiers.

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

Market fact and metric queries select editions before ranking or computing
values. KnowBase uses the authenticated application to distinguish workbench
execution and lab testing. No client supplies a purpose. If the publication
chain or applicable policy cannot establish the requested edition, the service
returns `409 edition_unverified`. If a matching publication was corrected
and the selected edition lacks an available table, the result is
`409 reading_pending`. The function boundary reports a resource
refusal. Reading an exact fact reference or a pinned input still checks the
current entitlement without switching editions.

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

## Evidence for a requested edition

KnowBench delegations and KnowLab trials use the same `selection` on document
and fact requests. A fixed edition pins the material, version and digest.
An as-of selection requires continuous history through the offset-qualified
instant. Latest checks the published policy and the requested maximum lag,
including zero. A subscription identifies the subscription, round, delivery
revision and member. An ordinary request without a selector still goes through
KnowBase's edition check. The version number alone never establishes freshness.

`user-data/v2` returns a finding for each candidate. Only a satisfied candidate
under a current authorization can be bound to a grant. An unverified result
does not justify collection. `awaiting_reading` means the required reading or
fields are missing. The original is already available. Only eligible gaps can
reach `to_confirm`. The consumer queries its own KnowFeed demand for progress.

`POST /confirmations` requires both `resolution_id` and the integer `revision`
for a list. Independent KnowFeed requests omit both. A confirmation lasts
seven days. An executor can use the original approved gaps and unchanged
bindings. Added items and changed editions require a new decision. The grant
carries the reviewed list identity and revision, which consumers must check.
On an owner refresh, KnowBase may propose a corrected edition in a new
revision. Background refresh cannot replace a bound edition.

The owner's library reads `GET /api/web/v1/library/verifications/{id}.{revision}.{position}`
or the paged history at `GET /api/web/v1/library/materials/{id}/versions/{n}/verifications`.
Position is zero-based. Current access is checked even for historical evidence.
Opening either view never initiates acquisition, processing or a charge.

KnowFeed provides source observations with the handoff under
[original-evidence/v1](original-evidence/v1/origin.json). After delivery it
records the actual members in `RoundDelivery` and sends the frozen proof once
to `POST /supply-checks/rounds/{event}` under the internal user-data prefix.
A lost response permits only `GET` at the same path. Match the
`RoundAcceptance` against the original event and proof. A missing response
remains unresolved. The operation cannot start a subscription or a fetch.

### Returning to a signed material use (`user-data/v2`)

KnowBench resolves the owner's original task or session. The executor uses
the owner's exchanged token and
`GET /run-grants/{grant_id}/materials/{material_id}/versions/{version_no}/use`
to verify a single signed input. `RunUse` identifies its process, reference,
revision, deadline, and impact on released reads, pending reads, other items
and separate authorizations. To withdraw this item append `/withdraw` to the
same path and POST `ReadWithdrawal` with `operation_id`, `revision` and
`preview_id`. A changed preview requires a new decision. Recover an uncertain
response by reading the same item and matching `withdrawal_id` to the original
operation. Other items keep their own version requirements. First-read session
authorization cannot be renewed automatically after withdrawal. The version
is an integer from 1 through 2147483647. Both item routes and the method
withdrawal route reject query parameters. KnowLab test and platform grants
are returned by their issuer through the service API. Personal incubation
grants are scoped to KnowLab and cannot be returned through that API.

### KnowBench formal-method reads (`user-data/v2`)

The material owner approves one invocation with
`POST /method-read-consents` and a `MethodParentRequest` pinning the task,
method path, material, version, SHA-256 and expiry. Only a matching method
invocation may use the parent grant. Look up the original receipt with
`GET /method-read-consents/{call_id}`. Withdraw that leaf with
`POST /run-grants/{grant_id}/method-read-consents/{call_id}/withdraw`
and `ReadWithdrawal`. Only the specified leaf ends. The parent and leaf must
both be active at release. After a lost reply, check the original call and
operation against the receipt before relying on the result.

The data MCP tool `read_method_input` takes `material_id` and `version_no`. The short-lived KnowBench token must name only this tool and sign the task, exact method invocation path, purpose and pinned input. Its structured result contains `text` and a `source` receipt with `material_id`, `version_no`, full `sha256`, `grant_id` and `method_call_id`. This operation supports a displayed, owner-held UTF-8 text original up to 16,000 bytes.


## Object governance in the unified data desk

The KnowBase admin page `/user-data/objects` uses the current staff session.
All paths below are relative to `/api/admin/v1/user-data/objects`. There is no
customer identifier, operator override or private graph on these routes.

- `GET /api/admin/v1/user-data/objects` lists explicitly assigned domains. A knowledge
  governance role alone yields an empty list. Each assignment has its own
  ID, edit, review and publication rights. Replace the assignment ID on transfer.
- `GET /{domain}/rules` returns that assignment, its approved channel and
  publication type pairs, the active rule, any pending draft, and the latest
  published definition from which the editor can propose a new revision.
  Shared role and term references come only from current public releases.
  A local label alone cannot supply a method or data exchange with semantics.
- `POST /{domain}/rules/preview` evaluates a save, publication, or retirement
  against the expected revision, assignment, public source versions, original
  fields and business time. The digest covers the specific evidence. Counts of
  reliable identifiers refer to eligible fields, not proven entities. An
  issuer, document subject or explicitly selected dimension is interpreted only
  in the registered namespace and source. A day must fit the validity interval
  in full in the named time zone.
- `POST /{domain}/rules` takes the same command, impact digest, reason and a
  fresh operation UUID. Only save carries a definition. Publication requires
  independence from draft participants, rechecked with KnowService and again
  under the domain lock. Retirement preserves history. Reinstatement is a
  separate draft and independent decision. These actions never run extraction.
- `GET /receipts/{operation}` returns the caller's decision while still
  assigned. Resolve an interrupted response with that ID. Unknown outcomes
  stay pending. A changed assignment, rule or preview requires fresh review.

The request and response models live in `app/domain/object_rules.py`. The
admin client validates server replies in `contracts/object-rules.ts`. The
generated staff action names and separation checks come from the shared roles
catalog and its `standard_check.py.in` template.


### Public identity evidence

The same assigned staff page opens the identity queue for a domain. Browser
models in `contracts/object-identities.ts` validate the replies defined in
`app/domain/object_identities.py`.

- `GET /{domain}/identities` lists visible candidates with optional `q`,
  `status` and one-based `page`. It includes current coverage and a preview
  of up to 16 eligible editions for the next explicit scan. New public
  arrivals register automatically under the active rule.
- `GET /{domain}/identities/{candidate}` compares the exact edition, field,
  rule and business interval with current supporting decisions and returns
  its decision history and a fresh digest. For a pending, returned or
  matched candidate, the identity desk can search `/{domain}/records`
  by entity and preview `?identity=<uuid>`. This reads a live approval
  of the same entity type in the assigned domain. It does not change the
  automatic match or expand the list of same-identifier conflicts.
- `POST /{domain}/identities` requires an operation UUID, assignment, digest
  and reason. An editor can `scan` the preview for a rule or `submit` a
  proposal for an exact candidate revision. A reviewer can `approve`,
  `return` or `reject` a named submission after an independent staff
  check. A publisher can `withdraw` one approved or linked item. Decisions
  are append-only. Only approval can establish an identity.
- `GET /identity-receipts/{operation}` resolves the operator's original
  decision after an interrupted response. Scan receipts include current
  progress. Leave unresolved actions pending and check the same ID again.

To associate new evidence with a stable identity, review `impact.kind=attach`,
including the source edition, other names, relationships and prior references.
Submit the comparison digest, `impact.digest` as `impact` and the selected
approval operation as `claim.basis`. A bare decision reference is insufficient,
even when identifiers match. The write endpoint does not take an identity ID.
The reviewer rechecks the same approval and impact. If the approval disappears,
return or reject the proposal. Independent approvals keep their own periods
and original evidence. Reusing a reliable code for a different identity in
an overlapping period remains prohibited.

The same comparison opens a correction to a publicly approved name or
interval with `impact.kind=correct`. It shows the current approval, other supported names,
affected public assertions with their own time zones, and references to the
original approval. The identity queue distinguishes editions even when the
identifier and version numbers coincide. A correction uses the existing
`submit` action. Send the reviewed impact digest as `impact` and that approval
as `claim.basis`. A new or unrelated identity, a missing or changed digest
or a no-op correction is rejected. Initial claims cannot send an impact digest.

While the independent review is pending, a return or a rejection leaves the
current name in force. Approval requires the same impact and records the new
term on the same identity. A changed impact requires another comparison and
submission. A publisher can withdraw the underlying evidence during review,
which also invalidates the proposed change. Public search, matching and
personal evidence use the current approval, while prior decisions retain
their original numbers and terms. Only a new approval or withdrawal schedules
a link check. No private records enter the impact preview.

The KnowBase delivery worker examines registered editions and reconciles
links after evidence changes. A unique reliable match must cover the entire
business interval. An unknown end cannot establish coverage. A link carries
no independent authority. A missing grant or source excludes the evidence.
These actions neither read private files nor schedule processing or billing.


### Public reading in the record browser

The intake desk uses `GET /api/admin/v1/user-data/records/{edition}`. The
`read_access` value is `view` for a currently readable public edition,
`receipt` for a public version where the operator can only verify past reads,
and `none` when neither control is available. Only the first case supplies
rendition pins. The desk drops content when its current proof no longer
matches. `POST /{edition}/read` checks the edition, public gate, active basis
and any reading approval before and after reading. A duplicate read ID never
replays the bytes. Use `GET /reads/{operation}` for the original operator's
receipt under the same records prefix.


### Reviewing public relations and attributes

In the same desk the assigned operator opens a domain to review assertions.
These routes use the object governance prefix above.

- `GET /{domain}/sources` lists eligible public versions. For an exact arrival
  and assignment, `POST /{domain}/sources/{edition}/read` pins an original or
  an approved rendition, part and read UUID. The matching operator uses
  `GET /{domain}/source-reads/{operation}` for a receipt without content.
  Appending `/facts` with the current assignment lists mapped observations
  for the table rows in that delivery.
- `GET /{domain}/records` and `GET /{domain}/records/{identity}` show scoped
  objects and naming evidence. `GET /{domain}/assertions` supports one-hop
  navigation and a review queue. Append `/{assertion}` to compare evidence,
  decisions, conflicts and adoption progress.
- `POST /{domain}/assertions/preview` checks the operator's read, one-based
  line, evidence direction, effective interval, rule and named endpoints or
  typed value. A standardized observation must match that table and row.
  `POST /{domain}/assertions` binds an operation UUID, assignment, digest,
  expected revision and reason. Submit a new proof or correct a returned
  one. An independent reviewer reads the source and explicitly names the
  proposal to approve, return or reject. Withdrawal names one approved proof.
  Resolve an uncertain response with `GET /assertion-receipts/{operation}`.
  The existing delivery worker advances adoption monotonically.

### Object browser in the personal library

Under `/api/web/v1/library/objects` the authenticated customer lists available
domains and uses the record and assertion GET paths above. Search accepts
`q`, `entity`, a zoned instant `at` and a scoped cursor. Assertion lists
require an identity and can restrict direction, predicate and time. Only
current, adopted public support contributes to these views. Withdrawal
updates the visible revision immediately. Pending proposals and staff
identifiers stay in the desk.

From the explanation, `POST /{domain}/assertions/{assertion}/read` supplies
the evidence ID, digest, optional instant and a new operation ID. The service
rechecks the edition, read permission and current relationship before
returning one line. Recover an interrupted read through
`GET /reads/{operation}`, which only returns the customer's own receipt.

The server models are in `app/domain/object_assertions.py`. The library owns
the shared browser view, query types and `contracts/object-view.ts`.
`scripts/export_browser_views.py` generates their admin copies. The desk
validates its additional fields in `contracts/object-assertions.ts`.


### Reporting a public relationship or attribute

The report form in the personal library uses the object browser prefix above.
The authenticated user reviews a public citation, the displayed statement and
their own message. `POST /{domain}/assertions/{assertion}/feedback` accepts
`operation`, `expected` (the published revision), `support`, `digest`, optional
`at`, `message` and explicit `disclose: true`. A change to the visible evidence
requires a fresh comparison. Private material and identity fields are rejected.

The user opens `GET /feedback` (optionally by `assertion` and `cursor`) or
`GET /feedback/{key}`. A request for details allows a personal response at
`POST /feedback/{key}` with the current case revision in `expected`, its digest,
a fresh operation, a message and disclosure confirmation. The original
correspondence remains available if the public evidence is no longer visible.

The governance desk uses `/api/admin/v1/user-data/objects`. Authorized reviewers
open `GET /{domain}/feedback` (cursor, open by default, `open_only=false` for all)
and `GET /{domain}/feedback/{key}`. A response at `POST /{domain}/feedback/{key}`
adds the current assignment and an action (`accept`, `request` or `resolve`) to
the response fields above. A reviewer cannot decide their own report.
An answer does not change the published statement. A correction goes through
the separate evidence review.

Each side uses `GET /feedback-receipts/{operation}` under its own prefix to
recover an interrupted submission. The receipt identifies the case, domain,
action, revision, operation and decision time. The desk checks the original
domain assignment again. A lookup never submits a response.
`app/domain/object_feedback.py` owns the HTTP models. The browser export above
shares the thread, receipts and response controls with the desk.

Each reviewer decision records a `knowledge.object_feedback.v1` task containing
only the event ID. The existing reading notice service uses that operation to
check delivery. The inbox returns to `/library?feedback={key}`. A request for
details also appears in the owner's pending work until the response is saved.
Reading the notice does not close the task.


### Reviewing personal links to library objects

The material detail, organization result and personal graph share these routes under
`/api/web/v1/library/objects/personal`. The owner always comes from the web
session. These routes have no admin, service or public consumer. They do not
request a reading, run a model, grant a right or change a public assertion.

- `GET` lists links for current holdings. Supply both `material` and `version`
  to open the sheet for an exact edition, `pending=true` for the review list,
  or `identity` for the reverse lookup from an object. An optional `at` checks
  a half-open time interval. An unknown end cannot imply ongoing validity.
  To review one suggested entity or directed relation, the organization result supplies the exact
  edition plus both `work` and zero-based `position`. Each matching candidate
  carries a `clue.citation` with the original task reference, reading, edition,
  read receipt and authorized evidence line. For a relation the citation also
  gives the proposed `pair`. The two labels do not establish either identity.
  A lost release or mismatch hides
  the evidence and its private names. A targeted lookup then returns 404.
  The opaque `cursor` covers the current owner, selection and visible revisions.
- `GET /graph/records` powers **My linked objects**. Only currently authorized
  automatic and confirmed associations contribute names, types, ordering and
  counts. Filter with `q`, `entity` and `at`. Exact identifiers precede
  substring matches. The most recent linked material update sorts first,
  with identity as the tie breaker. The returned types describe the personal
  scope at that time. Private names use the personal object ID as the display
  identifier. Public names keep their namespace and domain.
- `GET /graph/records/{identity}` opens that object's profile and the
  applicable public name history. `GET /graph/assertions` expands one hop
  for `identity`, optionally narrowed by `direction`, `predicate` and `at`.
  The timeline uses the same descending effective dates. Both lists accept
  `cursor`. Changing users, filters or visible membership invalidates the page.
  Selecting a relation reads its original line via the reverse lookup above,
  supplying `candidate` and `revision` together with `identity` and the same
  time selection. A changed decision or missing endpoint closes the detail.
  Conflicts remain for review outside confirmed results. Public counts and
  order are independent of all these personal results.
- `GET /objects` accepts `q` and `cursor`. Select a specific identity and
  authority from current, allowed results. A name alone does not identify
  an object. Creating a private name does not create a public alias.
  In the relation editor, send `rule`, `predicate` and `side` together to
  restrict results to one endpoint type before paging. The side must be
  `source` or `target`.
- `GET /predicates` supplies current published directions, endpoint types,
  time zones and effective periods visible to the owner. An unpublished or
  retired definition cannot be used for a new decision.
- `POST` applies one `link`, `create`, `connect`, `defer`, `exclude` or `unlink`.
  Supply the material, version, operation, evidence digest, candidate and
  expected personal revision. A new manual link uses the sheet digest,
  a null candidate and revision zero. The new candidate ID is the operation.
  Linking records a role and a term. Use the current object's time zone for
  date precision and UTC for a new private object. Corrections revise the
  original candidate. A stale decision returns a conflict.
  For an organization suggestion include a nonblank `reason` of up to 500
  characters. The server resolves the work and position from the candidate
  and verifies the reading, excerpt and current decision again under lock.
  Do not send a work ID, position or excerpt in the decision.
  For a relation, `connect` identifies both `source` and `target` by identity,
  authority revision and domain. Also supply the relationship domain, published
  rule, predicate and effective term. The server checks both ends, direction,
  precision and current rules. Only the owner can see this link. Both ends
  support reverse lookup. Overlapping exclusive claims are returned as
  `conflict` for review, without modifying public results. Loss of access to
  an endpoint removes the connection from both directions.
- `GET /operations/{operation}` returns the owner's original decision number,
  action, time and revision without content. After an uncertain response
  check only this operation. Reopening sources always requires current access.

The personal view matches explicit identifiers from permitted originals or
confirmed descriptions against approved identifiers at the evidence date.
There is no write on browsing. Name matches, ambiguity and missing dates
cannot create an automatic link. Exclusion applies to one evidence pair.
Model suggestions always require personal review. An edit in
the organization result replaces the suggestion. Discarding it removes it
from review. Neither adoption nor review performs the other action.
Unlinking keeps the original. Personal decisions participate in the owner's
removal preview and are cleared in the edition's existing relations step.
`app/domain/personal_objects.py` defines the requests and responses.
`contracts/personal-objects.ts` in the web client validates the responses.
