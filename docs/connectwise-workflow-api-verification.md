# ConnectWise PSA workflow-rule API — endpoint verification (WP-1321)

Checked on **2026-12-02** against ConnectWise's own published API definition, for the
workflow-rule tools proposed in the "workflow rule tools for connectwise-manage-mcp"
build brief. Nothing here was tried against a live ConnectWise instance — there is no
sandbox tenant (confirmed by Brian, 2026-12-01), and no request was made to any tenant
or data endpoint.

## How this was verified, and what could not be

The HTML REST reference at `developer.connectwise.com/Products/ConnectWise_PSA/REST`
**cannot be read anonymously**: it returns the Developer Network sign-in page, and
`developer.connectwise.com/Best_Practices/Getting_Started` states that documentation is
"gated within the developer network based on your registration approvals". The product
docs at `docs.connectwise.com` redirect to ConnectWise SSO, and web.archive.org was
returning "Internet Archive services are temporarily offline" while this was checked.
**So no row below is backed by a developer.connectwise.com page**, and none claims to be.

What *is* available without credentials is the machine-readable definition that the gated
reference renders — ConnectWise publishes it per API module:

| Item | Value |
| --- | --- |
| Source | `https://api-na.myconnectwise.net/v4_6_release/services/ApiTools/ApiDocumentation/json/System.json` |
| Fetched | 2026-12-02, HTTP 200, 1,182,597 bytes, `application/json` |
| sha256 | `34b34b794a155537866c0c83774a67b96123cbb6338a5e744b00ee2fb4ab185b` |
| Declares | `swagger: 2.0`, `info.title: "System API"`, `info.description: "ConnectWise System API"`, `info.version: "2026.17"`, `info.contact: ConnectWise <platform@connectwise.com>` |
| `host` / `basePath` | `api-na.myconnectwise.net` / `/v4_6_release/apis/3.0` (matches the base path `src/api-client.ts` builds) |
| `securityDefinitions` | `BasicAuth` — "Basic authentication. Must be formatted as [companyName]+[publicKey]:[privateKey]" |

Reproduce with:

```sh
curl -s https://api-na.myconnectwise.net/v4_6_release/services/ApiTools/ApiDocumentation/json/System.json -o System.json
sha256sum System.json   # 34b34b79… if ConnectWise has not republished since 2026-12-02
```

Read "verified" in the tables below as **"declared by that definition, at the JSON
pointer given"** — a vendor artefact, not a page a human at ConnectWise wrote for this
purpose, and not behaviour observed on a live tenant. The spec is not vendored into this
repo (it is ConnectWise's copyrighted material); field names are quoted here as needed.

As a sanity check that this definition is the one the ecosystem builds against, the path
set below matches two independently generated clients: `HealthITAU/pyconnectwise`
(generated, per its README, "from the ConnectWise Manage and ConnectWise Automate OpenAPI
schemas" — the same workflow route tree and the same segment casing
`tableTypes`/`notifyTypes`/`workflowActions`/`userdefinedfields`, including `copy`,
`test` and the per-workflow `triggers`/`notifyTypes` lookups; it predates the flat
`/system/workflows/events*` reads and `testDraft`, which it does not carry) and `christaylorcodes/ConnectWiseManageAPI`
(`Get-CWMWorkflow` documents `GET /system/workflows`, `/{id}`, `/count` with
`conditions`/`orderBy`/`childConditions`/`customFieldConditions`/`page`/`pageSize`).
Those are third-party and are not evidence on their own; they are quoted only as
agreement.

Paths are written as the spec writes them. The spec uses `{id}`, `{parentId}` and
`{grandparentId}` as template names rather than `{workflowId}`/`{eventId}`, so
`/system/workflows/{grandparentId}/events/{parentId}/actions/{id}` is the same route the
build brief calls `/system/workflows/{id}/events/{eventId}/actions/{actionId}`.

All list `GET`s below declare exactly these query parameters: `conditions`, `orderBy`,
`childconditions`, `customfieldconditions`, `page`, `pageSize`, `pageId` — note the
lowercase `childconditions`/`customfieldconditions`, and that `pageId` exists alongside
`page`. Every operation declares `401` (schema `Error`) as its only documented failure;
`200`/`201`/`204` as listed. Writes declare `consumes: application/json`; reads declare
`produces: application/vnd.connectwise.com+json; version=2026.17`.

## 1. The endpoints the build brief asked us to verify

| Brief's expectation | Verdict | Verified method + path | Request shape | Response shape |
| --- | --- | --- | --- | --- |
| `/system/workflows` GET list (conditions, orderBy, page, pageSize) | **Verified, brief incomplete** | `GET /system/workflows` | query: `conditions`, `orderBy`, `childconditions`, `customfieldconditions`, `page`, `pageSize`, `pageId` (the brief named only four) | `200` `Workflow[]`, plus `Link` pagination header |
| `/system/workflows` POST create | **Verified** | `POST /system/workflows` | body `workflow`, required, schema `Workflow`; `Workflow.required = ["name", "tableType"]` — `tableType` is required, which the brief does not mention | `201` `Workflow` + `Location` header |
| `/system/workflows/{id}` GET | **Verified** | `GET /system/workflows/{id}` | path `id` (int32) | `200` `Workflow` |
| `/system/workflows/{id}` PATCH (JSON Patch) | **Verified** | `PATCH /system/workflows/{id}` | body `operations`, required, `PatchOperation[]` where `PatchOperation = { op: string, path: string, value: object }` | `200` `Workflow` |
| `/system/workflows/{id}` PUT | **Verified** | `PUT /system/workflows/{id}` | body `workflow`, required, schema `Workflow` (full replace) | `200` `Workflow` |
| `/system/workflows/{id}` DELETE | **Verified** | `DELETE /system/workflows/{id}` | path `id` only — no confirmation parameter exists server-side, so the brief's `confirm: true` guard has to live in the tool layer | `204`, empty body |
| `/system/workflows/{id}/events` GET list | **Verified** | `GET /system/workflows/{parentId}/events` | path `parentId` + the seven list query params | `200` `WorkflowEvent[]` |
| `/system/workflows/{id}/events` POST create | **Verified** | `POST /system/workflows/{parentId}/events` | body `workflowEvent`, required, schema `WorkflowEvent`; `required = ["eventCondition"]` | `201` `WorkflowEvent` |
| `/system/workflows/{id}/events/{eventId}` GET | **Verified** | `GET /system/workflows/{parentId}/events/{id}` | path `parentId`, `id` | `200` `WorkflowEvent` |
| `/system/workflows/{id}/events/{eventId}` PATCH | **Verified** | `PATCH /system/workflows/{parentId}/events/{id}` | body `operations`, `PatchOperation[]` | `200` `WorkflowEvent` |
| `/system/workflows/{id}/events/{eventId}` DELETE | **Verified** | `DELETE /system/workflows/{parentId}/events/{id}` | path only | `204` |
| (not in the brief) `/system/workflows/{id}/events/{eventId}` PUT | **Verified, extra** | `PUT /system/workflows/{parentId}/events/{id}` | body `workflowEvent`, schema `WorkflowEvent` | `200` `WorkflowEvent` |
| `/system/workflows/{id}/events/{eventId}/actions` GET list | **Verified** | `GET /system/workflows/{grandparentId}/events/{parentId}/actions` | path `grandparentId`, `parentId` + list query params | `200` `WorkflowAction[]` |
| `/system/workflows/{id}/events/{eventId}/actions` POST create | **Verified** | `POST /system/workflows/{grandparentId}/events/{parentId}/actions` | body `workflowAction`, required, schema `WorkflowAction`; `required = ["notifyType"]` | `201` `WorkflowAction` |
| `/system/workflows/{id}/events/{eventId}/actions/{actionId}` GET | **Verified** | `GET /system/workflows/{grandparentId}/events/{parentId}/actions/{id}` | path triple | `200` `WorkflowAction` |
| `/system/workflows/{id}/events/{eventId}/actions/{actionId}` PATCH | **Verified** | `PATCH /system/workflows/{grandparentId}/events/{parentId}/actions/{id}` | body `operations`, `PatchOperation[]` | `200` `WorkflowAction` |
| `/system/workflows/{id}/events/{eventId}/actions/{actionId}` DELETE | **Verified** | `DELETE /system/workflows/{grandparentId}/events/{parentId}/actions/{id}` | path triple | `204` |
| (not in the brief) same path PUT | **Verified, extra** | `PUT /system/workflows/{grandparentId}/events/{parentId}/actions/{id}` | body `workflowAction` | `200` `WorkflowAction` |
| "A copy endpoint for workflows if one exists" | **Verified — it exists** | `POST /system/workflows/{id}/copy` | path `id` only; **no body parameter is declared** | `200` `Workflow` (note: `200`, not `201`) |
| (not in the brief) copy one event | **Verified, extra** | `POST /system/workflows/{parentId}/events/{id}/copy` | path only, no body | `200` `WorkflowEvent` |

Every row in this table is at JSON pointer `#/paths/<path>/<method>` of the System.json
described above.

## 2. The lookups

| Lookup the brief asked about | Exists? | Where | Shape |
| --- | --- | --- | --- |
| Table types | Yes | `GET /system/workflows/tableTypes`, `GET /system/workflows/tableTypes/{id}`, `GET /system/workflows/tableTypes/count`; also an "info" variant `GET /system/workflows/tableTypes/info`, `/info/count`, `/{id}/info` | `WorkflowTableType` = `{ id, identifier (readOnly), name (readOnly), connectWiseID (readOnly), _info }`. `WorkflowTableTypeInfo` drops `connectWiseID`. A workflow's own `tableType` is a `WorkflowTableTypeReference` = `{ id, identifier, name (readOnly), _info }` |
| Triggers | Yes, in three places | per workflow: `GET /system/workflows/{parentId}/triggers` and `/triggers/count`; global catalogue: `GET /system/workflows/triggers`; per table type: `GET /system/workflows/tableTypes/{id}/triggers` | `WorkflowTrigger` = `{ id, name, description, hasOptionsFlag, hasOperatorFlag, customField (UserDefinedFieldReference), expectedType, connectWiseID, parentId, parentConnectWiseId, _info }` — every field except `id` is `readOnly` |
| Trigger options | Yes, in three places | `GET /system/workflows/{grandparentId}/triggers/{parentId}/options` (+ `/count`); global `GET /system/workflows/triggers/options`; per table type `GET /system/workflows/tableTypes/{id}/triggers/{parentId}/options` | `WorkflowTriggerOption` = `{ value, name, customField, connectWiseID, parentId, grandParentId, parentConnectWiseId, grandParentConnectWiseId, _info }`, all `readOnly`. There is **no `id`** on this entity — it is keyed by `value` |
| Notify types (action types) | Yes | per workflow: `GET /system/workflows/{parentId}/notifyTypes`, `/{id}`, `/count`, plus "info" variants `/info`, `/info/count`, `/{id}/info`; global: `GET /system/workflows/notifyTypes`, `/notifyTypes/{id}` | `WorkflowNotifyType` = `{ id, identifier, name, isSetupFlag, externalFlag, connectWiseID, parentId, parentConnectWiseId, _info }`, all but `id` `readOnly`. `externalFlag` is documented as "If the current action effects external objects e.g. integrations or sending an email" — **this is the flag to surface in tool descriptions as the "this can email customers" signal**. Quirk: the global `GET /system/workflows/notifyTypes/{id}` is declared as returning an **array** of `WorkflowNotifyType`, while the per-workflow `…/{parentId}/notifyTypes/{id}` returns a single object |
| User-defined field options | **No such lookup exists.** Corrected below | There is no `…/userdefinedfieldoptions` route anywhere in the System API. Two different things exist instead: (a) UDF *options* are embedded in the UDF entity — `GET /system/userDefinedFields` returns `UserDefinedField.options: UserDefinedFieldOption[]`, `UserDefinedFieldOption = { id, optionValue, defaultFlag, inactiveFlag, sortOrder }`; (b) a separate workflow-action UDF sub-tree, listed in §3 | — |
| Global flat reads (not in the brief, worth having) | Yes | `GET /system/workflows/events`, `GET /system/workflows/events/{id}`, `GET /system/workflows/events/actions`, `GET /system/workflows/events/actions/{id}` | `WorkflowEvent[]` / `WorkflowEvent` / `WorkflowAction[]` / `WorkflowAction`. These read events and actions **without** needing the parent workflow id, which makes a flat `cw_list_workflow_actions` possible. All read-only — no POST/PATCH/PUT/DELETE at these flat paths |

## 3. Workflow endpoints that exist but the brief did not list

| Method + path | Request | Response | Why it matters here |
| --- | --- | --- | --- |
| `GET /system/workflows/count` | — | `200 Count = { count: int32 }` | Cheap total for `cw_search_workflows` paging |
| `GET /system/workflows/{parentId}/events/count` | path | `Count` | Same for events |
| `GET /system/workflows/{grandparentId}/events/{parentId}/actions/count` | path | `Count` | Same for actions |
| `GET /system/workflows/{parentId}/events/{id}/test` | path | `200` array of `Dictionary<string, object>` | "What would this event match?" — a read-only dry-run of a *saved* event. Description: "Get workflow test results" |
| `POST /system/workflows/testDraft` | body `WorkflowTestDraftRequest = { workflow: Workflow, event: WorkflowEvent, testOptions: WorkflowTestDraftOptions }` | `200 WorkflowTestDraftResponse = { Results: Dictionary<string,object>[], totalCount: int32 }` | Tests an **unsaved** draft header + event. Described as "Test workflow event conditions for an unsaved workflow (draft header and one event)". This is a genuine server-side preview and is the closest thing the API offers to the brief's `dryRun` for creates — a POST, but it persists nothing per its own description |
| `GET /system/workflows/{parentId}/attachments`, `/count`, `/{id}`; `GET /system/workflows/attachments`, `/attachments/{id}` | path / list params | `WorkflowAttachment` (`{ id, name, connectWiseID, parentId, parentConnectWiseId, _info }`, all but `id` readOnly). Quirk: the nested `/{parentId}/attachments/{id}` returns a single object, but the flat `/attachments/{id}` is declared as returning an **array** | Read-only. Attachments are *referenced* on an action by `WorkflowAction.attachments: int[]` |
| `GET /system/workflowActions/automateParameters`, `/automateParameters/{id}` | list params / path | `WorkflowActionAutomateParameter[]` / one | Flat reads of Automate script parameters |
| `GET  /system/workflowActions/{parentId}/automateParameters` (+`/count`), `POST` same path, and `GET`/`PUT`/`PATCH`/`DELETE /system/workflowActions/{parentId}/automateParameters/{id}` | `WorkflowActionAutomateParameter = { id, name (required), value, connectWiseID, parentId, parentConnectWiseId, _info }`; PATCH takes `PatchOperation[]` | `200`/`201`/`204` | Note the resource is `/system/workflowActions/…` (camelCase, no `s` before `Actions`), **not** nested under `/system/workflows` |
| `PUT` and `PATCH /system/workflows/userdefinedfields/{id}` | `WorkflowActionUserDefinedField` / `PatchOperation[]` | `200 WorkflowActionUserDefinedField` | Sets the value a workflow action writes into a UDF. Only `value` and `overwriteFlag` are writable; every other field is `readOnly` |
| `POST /system/workflows/userdefinedfields/events/{grandparentId}` | body `workflowActionUserDefinedField` | `201` | Note: the path declares `{grandparentId}` but the operation's own parameter list names the path parameter `parentId` — an inconsistency in the vendor spec, flagged as TODO-6 |
| `GET /system/workflows/userdefinedfields/events/{grandparentId}/actions/{parentId}`, `GET /system/workflows/userdefinedfields/events/actions` | path + list params | `WorkflowActionUserDefinedField[]` | — |
| `DELETE /system/workflows/userdefinedfields/actions/{parentId}` | path | `204` | Note it is keyed by the *action* id, lowercase `userdefinedfields` (unlike the camelCase `/system/userDefinedFields` resource) |

## 4. Payload shapes for the five entities the tools will write

`Workflow` — required `name`, `tableType`:

| Field | Type | Notes from the spec |
| --- | --- | --- |
| `id` | int32 | |
| `name` | string, maxLength 100 | required |
| `tableType` | `WorkflowTableTypeReference` | required |
| `location` | `SystemLocationReference` | "If a department is set, a location that contains it must be set" |
| `department` | `SystemDepartmentReference` | "Must belong to the specified location" |
| `activateFlag` | boolean | "Batches can not be turned on until after the workflow is created and it has atleast one event associated with it". **This is the active flag — there is no `inactiveFlag` and no `active` field**, so `cw_set_workflow_active` patches `/activateFlag` |
| `batchInterval` | int32 | |
| `batchFrequencyUnit` | enum `Minutes`/`Hours`/`Days` | "If not specified, defaults to Minutes. Months is not supported as month length varies" |
| `batchLastRan` | date-time, readOnly | |
| `batchSchedule` | enum `AnyTime`/`MyCompanyOfficeHours`/`SlaHours` | "If activateFlag is true, batchSchedule is required" |
| `board` | `BoardReference` | |
| `connectWiseID` | string, readOnly | |
| `accessType` | enum `PSA`/`Platform` | |
| `_info` | `Metadata`, readOnly | |

`WorkflowEvent` — required `eventCondition`:
`id`, `name` (**readOnly** — a caller cannot name an event), `eventCondition` (string, the
condition SQL), `frequencyUnit` (enum `Minutes`/`Hours`/`Days`/`Months`),
`frequencyOfExecution` (int32), `maxNumberOfExecution` (int32), `executionTime` (enum
`Once`/`MultipleTimes`/`Continuously`, "Defaults to Once when not specified"),
`dateTestedUTC`, `testRecordsMatched`, `copiedFromEventId`, `connectWiseID` (readOnly),
`parentId`/`grandParentId`/`parentConnectWiseId` (readOnly), `grandParentConnectWiseId`,
`_info`. The conditional-requirement notes are: `frequencyUnit` and
`frequencyOfExecution` "Required when exectionTimes is set to MultipleTimes or
Continuously" (vendor's typo), `maxNumberOfExecution` "Required when exectionTimes is set
to MultipleTimes".

**There is no active/inactive flag on `WorkflowEvent`** — see TODO-1.

`WorkflowAction` — required `notifyType`. 47 fields; the ones with conditional
requirements spelled out in the spec:

| Field | Required when `notifyType` / `notifyWho` / `notifyFrom` is |
| --- | --- |
| `notifyWho` | notifyType ∈ "Create Activity", "Send Email", "Add Follower", "Assign Resource", "Close Survey" |
| `specificMemberTo` | notifyWho = "Specific Member" (spec's description is truncated mid-list) |
| `emailRecipient` (maxLength 250) | notifyWho = "Email Address" |
| `notifyFrom` | notifyType ∈ "Create Activity", "Send Email", "Assign Resource" |
| `specificMemberFrom` | notifyFrom = "Specific Member" |
| `emailFrom` (maxLength 250) | notifyFrom = "Email Address" |
| `activityStatus`, `activityType` | notifyType = "Create Activity" |
| `attachedTrack` | notifyType = "Attach Track" |
| `board`, `boardStatus` | notifyType = "Change Board"; `boardStatus` also for "Change Ticket Status" |
| `group` | notifyType = "Add to Group" |
| `serviceTemplate` | notifyType = "Create a Service Ticket" |
| `automateScript`, `scriptSuccessStatus`, `scriptFailStatus` | notifyType = "Run Connectwise Automate Script" |
| `servicePriority` | notifyType = "Change Ticket Priority" |
| `salesOrderStatus` | notifyType = "Change Sales Order Status" |
| `projectStatus` | notifyType = "Change Project Status" |
| `companyStatus` | notifyType = "Change Company Status" |
| `configurationStatus` | notifyType = "Change Configuration Status" |
| `attachConfigurationsFor` (enum `Company`/`Contact`) | notifyType = "Attach Configuration" |

Remaining `WorkflowAction` fields: `subject` (maxLength 100), `notes`, `ccContact`,
`bccContact`, `daysToExecute`, `serviceType`, `serviceSubType`, `serviceItem`,
`invoiceMinDays`, `detailNotesFlag`, `internalNotesFlag`, `auditNotesFlag`,
`updateOwnerFlag`, `attachments: int[]`, `serviceSurvey`, `specificTeamTo`,
`configurationType`, and the readOnly `connectWiseID`/`parentId`/`grandParentId`/
`parentConnectWiseId`/`grandParentConnectWiseId`/`_info`.

`WorkflowActionUserDefinedField` — writable: `value`, `overwriteFlag`. Everything else
(`id`, `eventId`, `actionId`, `caption`, `userDefinedFieldId`, `podDescription`,
`fieldTypeId`, `entryTypeId`, `requiredFlag`, `inactiveFlag`, parent ids) is `readOnly`.

`WorkflowActionAutomateParameter` — required `name`; writable `name`, `value`.

## 5. The API member security role

| Claim in the brief | Verdict |
| --- | --- |
| "Note the API member security role needed (System > Workflow Rules access) in the README" | **TODO — could not be confirmed, and could not be corrected either.** What the vendor definition *does* say: every workflow **read** operation carries `security: [ { BasicAuth: [] }, { SetupTable: ["True"] } ]`, while every **write** (POST/PUT/PATCH/DELETE) carries only `{ BasicAuth: [] }`. `SetupTable` is used by operations but is **not declared in `securityDefinitions`** (which contains `BasicAuth` only), so the definition marks these as setup-table resources without naming the role or module. The string "Workflow Rules" appears nowhere in the definition. See TODO-5 |

Two related facts that *are* verified: authentication is HTTP Basic as
`[companyName]+[publicKey]:[privateKey]` (`#/securityDefinitions/BasicAuth`), and this
server additionally sends a `clientId` header (`src/api-client.ts:162`) which the
definition does not model at all.

## 6. Open TODOs — what is still missing, and the question to put to Brian

**TODO-1 — "created inactive by default" is not expressible for events.**
`Workflow` has `activateFlag`, so "new workflows are created inactive unless the caller
asks otherwise" is implementable (omit or send `activateFlag: false`). `WorkflowEvent`
has **no** active/inactive field in the spec, and `WorkflowAction` has none either.
*Question:* for events and actions, should the safety requirement be met by refusing to
create them on an already-active workflow, by creating the parent workflow inactive and
making the caller flip it, or is the requirement dropped for events? Needs a product
decision, not more research.

**TODO-2 — is `fields=` supported on workflow GETs?**
The System API definition declares no `fields` parameter anywhere (the shared parameter
set is `conditions`, `orderBy`, `childconditions`, `customfieldconditions`, `page`,
`pageSize`, `pageId`), yet this repo already relies on `fields=` for tickets
(`cw_search_tickets`, CHANGELOG v1.18.3). *Missing:* whether `fields=` is honoured but
simply undeclared for `/system/workflows`. Answerable only against a tenant, or from the
gated reference page.

**TODO-3 — does `POST /system/workflows/{id}/copy` take a body?**
The spec declares the path parameter only, and returns `200` with a `Workflow`. *Missing:*
whether a name (or target table type / board) can be supplied so the copy does not collide
with the source's name, and what the copy's `activateFlag` ends up as. A copy that
inherits `activateFlag: true` would make a live rule with one call, which matters for the
safety requirements.

**TODO-4 — `GET /system/workflows/tableTypes/{id}/triggers` and
`…/triggers/{parentId}/options` parameter locations look wrong in the vendor spec.**
Their descriptions say "Omit optional query parameters for the broadest catalog" and
"Pass optional parameters…", but the extra parameters (`srBoardRecId`, `ownerLevelRecId`,
`billingUnitRecId` on the first; `boardId`, `locationId`, `departmentId`, `customFieldId`
on the second) are declared `in: path, required: true`. *Missing:* whether these are in
fact optional query parameters. Until that is settled, prefer the per-workflow routes
`/system/workflows/{parentId}/triggers` and
`/system/workflows/{grandparentId}/triggers/{parentId}/options`, which take only the
normal list parameters.

**TODO-5 — the exact security role name to document in the README.**
*Missing:* the ConnectWise role/module wording. The definition only flags these as
setup-table resources (`SetupTable: ["True"]` on reads) and never names a module.
Unblocked by either an approved developer.connectwise.com login (its reference pages carry
the required-permission wording) or one look at Setup Tables → Security Roles in any
tenant. Do not write "System > Workflow Rules" into the README as fact until then.

**TODO-6 — vendor spec inconsistency on
`POST /system/workflows/userdefinedfields/events/{grandparentId}`.**
The path template names `{grandparentId}` but the operation's parameter list declares
`parentId`. *Missing:* which id the route actually wants (event id is the likely reading).
Low priority — not needed for any tool in the brief's list.

**TODO-7 — region coverage of the definition.**
This was read from the NA host (`api-na.myconnectwise.net`). *Missing:* confirmation that
EU/AU/on-premise deployments expose the same `info.version` and the same workflow paths.
Expected to be identical since the path set is per release, not per region.

## 7. Endpoint-to-tool map for the tools the brief proposes

| Proposed tool | Endpoint it should call | Status |
| --- | --- | --- |
| `cw_search_workflows` | `GET /system/workflows` (+ `GET /system/workflows/count`) | Verified |
| `cw_get_workflow` | `GET /system/workflows/{id}`; with `includeEvents`: `GET /system/workflows/{id}/events`, then per event `…/events/{id}/actions` | Verified. There is no `?expand=`-style include, so "include events and actions" costs 1 + 1 + n calls |
| `cw_list_workflow_events` | `GET /system/workflows/{parentId}/events`, or flat `GET /system/workflows/events` | Verified |
| `cw_get_workflow_event` | `GET /system/workflows/{parentId}/events/{id}`, or flat `GET /system/workflows/events/{id}` | Verified |
| `cw_list_workflow_actions` | `GET /system/workflows/{grandparentId}/events/{parentId}/actions`, or flat `GET /system/workflows/events/actions` | Verified |
| `cw_list_workflow_table_types` | `GET /system/workflows/tableTypes` | Verified |
| `cw_list_workflow_triggers` | `GET /system/workflows/{parentId}/triggers` (per workflow) or `GET /system/workflows/triggers` (global) | Verified |
| trigger options | `GET /system/workflows/{grandparentId}/triggers/{parentId}/options` | Verified |
| notify types | `GET /system/workflows/{parentId}/notifyTypes` or `GET /system/workflows/notifyTypes` | Verified |
| `cw_create_workflow` | `POST /system/workflows` | Verified; `tableType` required as well as `name` |
| `cw_update_workflow` | `PATCH /system/workflows/{id}` with `PatchOperation[]` | Verified |
| `cw_delete_workflow` | `DELETE /system/workflows/{id}` → `204` | Verified; no server-side confirm |
| `cw_create_workflow_event` | `POST /system/workflows/{parentId}/events` | Verified; `eventCondition` required, `name` is readOnly |
| `cw_update_workflow_event` | `PATCH /system/workflows/{parentId}/events/{id}` | Verified |
| `cw_delete_workflow_event` | `DELETE /system/workflows/{parentId}/events/{id}` → `204` | Verified |
| `cw_create_workflow_action` | `POST /system/workflows/{grandparentId}/events/{parentId}/actions` | Verified; `notifyType` required |
| `cw_update_workflow_action` | `PATCH /system/workflows/{grandparentId}/events/{parentId}/actions/{id}` | Verified |
| `cw_delete_workflow_action` | `DELETE /system/workflows/{grandparentId}/events/{parentId}/actions/{id}` → `204` | Verified |
| `cw_set_workflow_active` | `PATCH /system/workflows/{id}` with `[{ "op": "replace", "path": "/activateFlag", "value": true\|false }]` | Verified; the field is `activateFlag`, and `batchSchedule` is required when it is true |
