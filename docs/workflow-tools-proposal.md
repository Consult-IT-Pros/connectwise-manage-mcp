# Workflow rule tools — pattern study and proposal

**Status: proposal. Awaiting Brian's go-ahead before any tool code is written.**
(WBS 1.3 of epic 1.0. The build brief says: "Explore and propose the file layout and tool list
first, and wait for my go-ahead before writing all the code.")

This document is the deliverable of the exploration step. It does two things:

1. Records how a complete CRUD domain is actually built in this repository, naming the files the
   pattern was read from, so a reviewer can open each one and check.
2. Proposes the file layout, the final tool list, and the conventions the workflow tools will
   copy — plus an explicit list of the places where the build brief does **not** fit an existing
   pattern and therefore needs a decision rather than a guess.

Endpoint paths and payload shapes are **out of scope here**. They are the sibling package's work
(WBS 1.4, "verify the workflow endpoints against developer.connectwise.com"). Where this document
has to name an endpoint it writes it as `per 1.4` and does not assert it. At the time of writing,
1.4's findings have not landed on `dev`, so every endpoint in the tables below is the build brief's
expectation, not a verified fact.

---

## 0. Baseline this study was done against

Done against `dev` at `e51a14e` (upstream `v1.18.3` plus Consult IT's checks workflow and issue
template). Verified in-container before reading anything:

| Command | Result |
| --- | --- |
| `npm ci` | clean |
| `npm run typecheck` (`tsc --noEmit`) | pass |
| `npm run lint` (`eslint src`) | pass |
| `npx vitest run` | 27 files, 546 tests, all pass |
| `npm run build` (`tsc`) | pass |

Two notes about running the checks, both facts about the repo rather than about this change:

- `vitest.config.ts` defines **no `projects`**, so there is no `--project pure` / `--project e2e`
  split here. `npx vitest run` is the whole unit suite, and it is what `.github/workflows/consult-it-checks.yml`
  runs for a pull request.
- That same workflow's full (nightly / `ci:run-e2e`) tier runs `npm run test:e2e`, and
  `package.json` **has no `test:e2e` script**. The nightly full tier will fail on that step until
  either the script is added or the workflow is changed. Pre-existing, outside this package's
  scope, flagged here because it is the gate the workflow tools will eventually be judged by.

---

## 1. How a complete CRUD domain is built here

### 1.1 Files read

| File | What it demonstrates |
| --- | --- |
| `src/tools/catalog.ts` | The plainest complete domain: search / get / create / patch plus three lookup tools, all in one `registerCatalogTools`. |
| `src/tools/agreements.ts` | A domain with a sub-resource (agreement additions), a `dryRun` patch tool, and a second module registered from inside it. |
| `src/tools/invoices.ts` | The safety-first write tool: JSON Patch path allow-list, pre-flight validation, local `dryRun` preview, single retry, sanitised error result. |
| `src/tools/time-entries.ts` | The only existing `delete` tool (`cw_delete_time_entry`), and the "destructive because it may touch other records" annotation reasoning. |
| `src/tools/procurement.ts` | Lookup tools over setup tables, the exported `fetchAllPages` helper, and `cw_close_adjustment` — the nearest thing the repo has to a guarded irreversible write. |
| `src/tools/annotations.ts` | The three annotation constants every tool must carry. |
| `src/cw-security.ts` | Path → ConnectWise security-role permission mapping used to explain a 403. |
| `src/api-client.ts` | `CwManageClient` (`get`/`post`/`patch`/`delete`), `CwApiError`, no retry at this layer. |
| `src/safe-error.ts` | Redaction and the reference-id log line: why no tool ever logs a body. |
| `src/mcp-server.ts` | Where a domain's `register*Tools` is wired in. |
| `src/__tests__/invoices.test.ts`, `src/__tests__/agreement-additions.test.ts` | The tool test harness: stub `fetch`, drive the real MCP server over the Worker gateway, assert on URL / method / body. |
| `src/__tests__/tool-annotations.test.ts` | The repo-wide registry test with hard-coded tool-name sets and counts. |
| `src/__tests__/cw-security.test.ts` | How the permission mapping is pinned. |

### 1.2 The shape of a tool

Every tool is one `server.tool(name, description, zodShape, annotations, handler)` call inside a
`register<Domain>Tools(server: McpServer, client: CwManageClient)` function exported from
`src/tools/<domain>.ts` (`src/tools/catalog.ts:14`, `src/tools/agreements.ts:68`). There is no
class, no service layer, no decision-tree/navigation tool — the `.github/copilot-instructions.md`
file in this repo is a WYRE-wide template that describes a different generation of their servers
(it mentions Jest, `@wyre-ai/node-*` client libraries and a navigation tool, none of which exist
here). **Follow the code, not that file.**

Conventions visible in every domain:

- Input schemas are a plain object of Zod fields, each with `.describe(...)`. Read tools take
  `conditions` / `page` / `pageSize` / `orderBy`, defaulted in the handler as
  `page ?? 1, pageSize ?? 25` and described as "default: 25, max: 1000"
  (`src/tools/catalog.ts:22-37`). Search tools that support custom fields add
  `customFieldConditions: customFieldConditionsSchema` from `src/tools/custom-field-conditions.ts`.
- Ids are `z.number()` (`src/tools/catalog.ts:46`); the stricter write tools use
  `z.number().int().positive()` (`src/tools/invoices.ts:240`).
- Every handler returns `{ content: [{ type: "text", text: JSON.stringify(result, null, 2) }] }`.
  A handled failure returns the same shape with `isError: true` (`src/tools/invoices.ts:221-224`).
- Creates build the body field by field, only assigning when the caller supplied a value, and
  wrap references as `{ id }` (`src/tools/catalog.ts:95-108`). Reference lookups never get
  invented ids — the tool description tells the caller to resolve a name to an id first and
  "never invent or guess an id; if the name does not match, stop and ask"
  (`src/tools/invoices.ts:229`).
- Updates are JSON Patch arrays `POST`ed via `client.patch(path, operations)`. Two levels of
  rigour exist: pass-through (`src/tools/catalog.ts:131-134`,
  `src/tools/time-entries.ts:580-584`) and allow-listed + validated + normalised
  (`src/tools/invoices.ts:120-160`).
- Descriptions are long and operational: they name the Manage endpoint, list allowed paths, state
  the retry behaviour, state the security role needed, and say what to do before calling
  (`src/tools/invoices.ts:226-233`, `src/tools/procurement.ts:625`).
- Cross-module helper imports are normal: `src/tools/project-procurement.ts:4` imports
  `fetchAllPages` and `mapWithConcurrency` from `./procurement.js`, and
  `src/tools/agreements.ts:286-288` calls `registerInvoiceUpdateTool` from `./invoices.js` so the
  three invoice tools stay adjacent in `tools/list`.
- A domain is wired in with one line in `src/mcp-server.ts:166-182`. Nothing is registered when
  credentials are absent except the diagnostic `cw_test_connection`.

### 1.3 Errors and retries

`CwManageClient.request` throws `CwApiError` on any non-2xx and **never retries**
(`src/api-client.ts:242-254`). The error message is
`ConnectWise API {METHOD} {path} returned {status} (reference {id})`, plus an allow-listed,
redacted detail for a 4xx, plus — when the failure looks like a security-role refusal — the
sentence from `securityHint(path)` naming the module and permission to grant
(`src/api-client.ts:86-100`). The upstream body is read once, used for that detail, and dropped:
it is never logged and never returned. So **no tool does its own error formatting or logging** —
passing a 4xx straight through is the default behaviour, and the "never log keys or credentials"
requirement is satisfied by not adding any logging.

Retry is a per-tool decision, implemented by `withSingleRetry` exported from
`src/tools/invoices.ts:205-219`: run once, and on a `CwApiError` with a retryable status wait
`backoffMs` and try exactly once more. Default retryable is 429 and 5xx
(`isRetryableStatus`, `src/tools/invoices.ts:195-197`). `cw_update_invoice` narrows it so a
non-idempotent patch is not replayed: 429 always, 5xx only when every operation is `replace`
(`src/tools/invoices.ts:273-278`).

### 1.4 How tests are structured and mocked

Every tool test drives the **real** MCP server through the Cloudflare Worker entrypoint with
`AUTH_MODE: "gateway"` and credentials in `X-CW-*` headers, and stubs the global `fetch`. From
`src/__tests__/invoices.test.ts:16-50` (identical in `src/__tests__/agreement-additions.test.ts:11-49`):

- `GATEWAY_HEADERS` — the four `X-CW-*` credential headers plus `Accept`/`Content-Type`.
- `fakeResponse(body, status)` — a hand-rolled object with `ok`, `status`, `text()` and `json()`
  cast to `Response`. No `undici` mock, no MSW.
- `mcp(method, params)` — `worker.fetch(new Request("http://worker.local/mcp", …))`, asserts
  HTTP 200, returns the parsed JSON-RPC body.
- `vi.stubGlobal("fetch", vi.fn().mockResolvedValueOnce(...))` per test, with
  `afterEach(() => vi.unstubAllGlobals())`.
- Assertions read `fetchMock.mock.calls[0]` as `[url, init]` and check `url` contains the path,
  `init.method`, and `JSON.parse(init.body)` — so request path, method and body are all pinned
  (`src/__tests__/invoices.test.ts:156-180`).
- Pure helpers (`validateInvoiceOperations`, `applyInvoicePatchLocally`, `withSingleRetry`) are
  exported and tested directly, without the server.
- `tools/list` is asserted too: tool presence, `inputSchema.required`, and specific phrases in the
  description (`src/__tests__/invoices.test.ts:150-153`).

Two repo-wide tests must be updated by any package that adds a tool:

- `src/__tests__/tool-annotations.test.ts` holds **hard-coded sets of every tool name** split into
  `READ_TOOLS`, `ADDITIVE_WRITE_TOOLS`, `DESTRUCTIVE_WRITE_TOOLS`, and asserts the listed tool
  count (`expect(tools.length).toBe(89)`, line 148) and the split
  (`{ read: 63, write: 26, destructive: 14, additive: 12 }`, lines 189-194). Adding a tool without
  editing this file fails the suite.
- `src/__tests__/cw-security.test.ts` pins the path → permission mapping, including
  `expect(securityRequirementFor("/system/unknownThing")).toBeUndefined()` (line 31).

### 1.5 Docs

`README.md` has one `### <Domain>` section per domain under `## Available Tools`, each a bullet
list of `` `cw_tool_name` `` — short description (`README.md:108-238`). Security-role notes are
written as a bold **Security role permissions.** paragraph at the end of the section
(`README.md:233`). The headline count lives in the intro sentence: `README.md:8` says **86 tools**,
while `tool-annotations.test.ts` asserts **89** listed tools — the two already disagree, so
whoever updates the count should fix both and use 89 as the number to grow from.
`CHANGELOG.md` is `## [Unreleased]` with `### Added` / `### Changed` / `### Fixed` / `### Security`
subsections; entries are a bold lede then prose.

---

## 2. Proposed file layout

Mirrors `agreements.ts` → `invoices.ts`: one `register*Tools` entry point, sub-resources and the
patch machinery split into their own modules and registered from it so related tools stay adjacent
in `tools/list`.

```
src/
  tools/
    workflows.ts          NEW  registerWorkflowTools(server, client)
                               - workflow-level read tools + lookups
                               - workflow-level write tools
                               - calls registerWorkflowEventTools + registerWorkflowActionTools
    workflow-events.ts    NEW  registerWorkflowEventTools(server, client)   (not in mcp-server.ts)
    workflow-actions.ts   NEW  registerWorkflowActionTools(server, client)  (not in mcp-server.ts)
    workflow-patch.ts     NEW  no server.tool calls: shared JSON Patch allow-lists,
                               validateWorkflowOperations / applyWorkflowPatchLocally,
                               the dryRun payload builders and the confirm guard
  cw-security.ts          EDIT one rule for /system/workflows (see 4.2)
  mcp-server.ts           EDIT one import + one registerWorkflowTools(server, client) line
  __tests__/
    workflows.test.ts         NEW
    workflow-events.test.ts   NEW
    workflow-actions.test.ts  NEW
    workflow-patch.test.ts    NEW  pure helpers, no server
    tool-annotations.test.ts  EDIT add every new name to the right set, bump the counts
    cw-security.test.ts       EDIT add the /system/workflows row
README.md                 EDIT ### Workflows section, tool count, security-role note
CHANGELOG.md              EDIT ## [Unreleased] → ### Added
```

Why four modules and not one: the brief's list is 17–19 tools. In one file that is roughly
800–900 lines, larger than any existing tools module (`procurement.ts` is 656 lines, the current
maximum). The split is by sub-resource, which matches how the endpoints nest and keeps each file
comparable in size to the existing ones. `workflow-patch.ts` is a helper module with no
`server.tool` calls, which the repo already does (`src/tools/note-payload.ts`,
`src/tools/custom-field-conditions.ts`, `src/tools/contact-search.ts`).

Helpers reused rather than reimplemented: `withSingleRetry` / `isRetryableStatus` imported from
`./invoices.js`, and `fetchAllPages` from `./procurement.js` if `includeEvents` needs to walk
pages. Cross-module helper imports are already the norm (`src/tools/project-procurement.ts:4`).
If Brian would rather not have a workflows module importing from `invoices.ts`, the alternative is
to move `withSingleRetry`/`isRetryableStatus` into a new `src/tools/retry.ts` and re-export from
`invoices.ts`; that touches a shipped module, so the default proposal is to import as-is.

---

## 3. Proposed tool list

Exactly the tools the build brief names — nothing added, nothing dropped. Endpoints are the
brief's expectation, to be confirmed by WBS 1.4.

### Read tools — `readOnlyHint: true` (`READ_ONLY`)

| Tool | File | Endpoint (per 1.4) | Notes |
| --- | --- | --- | --- |
| `cw_search_workflows` | `workflows.ts` | `GET /system/workflows` | `conditions` / `orderBy` / `page` / `pageSize`, exactly as `cw_search_catalog_items`. `customFieldConditions` only if 1.4 confirms workflows support it — otherwise omitted. |
| `cw_get_workflow` | `workflows.ts` | `GET /system/workflows/{id}` | Plus optional `includeEvents` (default **false**) which also fetches events and, when `includeActions` is set, their actions. Composition precedent: `cw_get_adjustment` returns header + all detail lines (`src/tools/procurement.ts:588-621`). |
| `cw_list_workflow_events` | `workflow-events.ts` | `GET /system/workflows/{id}/events` | |
| `cw_get_workflow_event` | `workflow-events.ts` | `GET /system/workflows/{id}/events/{eventId}` | |
| `cw_list_workflow_actions` | `workflow-actions.ts` | `GET /system/workflows/{id}/events/{eventId}/actions` | |
| `cw_list_workflow_table_types` | `workflows.ts` | lookup, path per 1.4 | Setup-table style lookup, like `cw_list_adjustment_types`. |
| `cw_list_workflow_triggers` | `workflows.ts` | lookup, path per 1.4 | Likely needs a `tableTypeId`; confirm with 1.4. |

### Write tools

| Tool | File | Endpoint (per 1.4) | Annotation | `dryRun` | `confirm` |
| --- | --- | --- | --- | --- | --- |
| `cw_create_workflow` | `workflows.ts` | `POST /system/workflows` | `ADDITIVE_WRITE` | yes | no |
| `cw_update_workflow` | `workflows.ts` | `PATCH /system/workflows/{id}` | `DESTRUCTIVE_WRITE` | yes | no |
| `cw_delete_workflow` | `workflows.ts` | `DELETE /system/workflows/{id}` | `DESTRUCTIVE_WRITE` | yes | **yes** |
| `cw_create_workflow_event` | `workflow-events.ts` | `POST …/events` | `ADDITIVE_WRITE` | yes | no |
| `cw_update_workflow_event` | `workflow-events.ts` | `PATCH …/events/{eventId}` | `DESTRUCTIVE_WRITE` | yes | no |
| `cw_delete_workflow_event` | `workflow-events.ts` | `DELETE …/events/{eventId}` | `DESTRUCTIVE_WRITE` | yes | **yes** |
| `cw_create_workflow_action` | `workflow-actions.ts` | `POST …/actions` | `ADDITIVE_WRITE` | yes | no |
| `cw_update_workflow_action` | `workflow-actions.ts` | `PATCH …/actions/{actionId}` | `DESTRUCTIVE_WRITE` | yes | no |
| `cw_delete_workflow_action` | `workflow-actions.ts` | `DELETE …/actions/{actionId}` | `DESTRUCTIVE_WRITE` | yes | **yes** |
| `cw_set_workflow_active` (optional) | `workflows.ts` | `PATCH /system/workflows/{id}` | `DESTRUCTIVE_WRITE` | yes | see 5.6 |

Totals if all are built: 7 read + 10 write (3 additive + 7 destructive) = 17 tools, taking the
server from 89 to 106 listed tools (63 → 70 read, 26 → 36 write, 14 → 21 destructive,
12 → 15 additive). Those are the numbers to put in `tool-annotations.test.ts` and the README. If
the optional `cw_set_workflow_active` is dropped, 16 tools / 105 listed.

---

## 4. Conventions to copy, with the file each comes from

### 4.1 Annotations — copied from `src/tools/annotations.ts`

Import `READ_ONLY`, `ADDITIVE_WRITE`, `DESTRUCTIVE_WRITE` from `./annotations.js` and pass one as
the fourth argument of every `server.tool` call, as `src/tools/catalog.ts:5,29,80,130` does.
Reads get `READ_ONLY`; pure creates get `ADDITIVE_WRITE`; patches and deletes get
`DESTRUCTIVE_WRITE`. The precedent for "additive on paper but destructive in effect" is
`cw_create_time_entry`, which is `DESTRUCTIVE_WRITE` with a comment explaining that it may PATCH
ticket flags (`src/tools/time-entries.ts:558-561`) — see 5.3 for whether workflow creates fall
into that category.

Every new name must be added to the matching set in `src/__tests__/tool-annotations.test.ts` and
the three count assertions updated, or the suite fails.

### 4.2 cw-security — copied from `src/cw-security.ts`

Nothing per-tool: `CwApiError` already appends `securityHint(path)` to any 403 or
permission-worded 4xx (`src/api-client.ts:90`). What is needed is **one rule** in the `RULES`
array of `src/cw-security.ts:49-90`, most-specific-first, of the form

```ts
{ pattern: /^\/system\/workflows\b/i, requirement: { module: "System", permission: "Workflow Rules" } },
```

with the exact permission wording taken from the ConnectWise Security Roles screen (the brief says
*System > Workflow Rules access*). If 1.4 finds the lookups live on a different path prefix
(e.g. a separate `/system/workflowTableTypes`), that needs its own rule. There is currently **no
`/system/*` rule at all**, and `src/__tests__/cw-security.test.ts:31` asserts
`securityRequirementFor("/system/unknownThing")` is `undefined` — a pattern anchored on
`\/system\/workflows` keeps that assertion true. Add a row to the `it.each` table in that test.

The README security-role note follows the format of `README.md:233`.

### 4.3 dryRun — copied from `src/tools/invoices.ts:251-272` (and `src/tools/agreements.ts:180-195`)

The existing convention, on update tools only:

```ts
dryRun: z.boolean().optional().describe("If true, … return the would-be result without calling PATCH (no write is made).")
```

and in the handler: GET the current record, apply the validated operations in memory, return
`JSON.stringify({ dryRun: true, saved: false, operations: outbound, preview }, null, 2)`.
`cw_update_invoice` also keeps the retry on that dry-run GET. Local application is
`applyInvoicePatchLocally` (`src/tools/invoices.ts:169-192`, one level of nesting via `a/b` paths)
or the flat `applyPatchLocally` (`src/tools/agreements.ts:52-66`). The workflow version goes in
`workflow-patch.ts` and should follow the invoices one (nested, `structuredClone`, input not
mutated), because workflow records carry reference objects.

For **create** and **delete** there is no existing precedent — see 5.1.

### 4.4 JSON Patch — copied from `src/tools/invoices.ts`

Two existing styles. Recommendation: copy the **invoices** one, not the catalog pass-through,
because the brief's safety requirements are the same reasons invoices has it:

- `z.discriminatedUnion("op", …)` with a `requiredValue` refine so `add`/`replace` cannot omit
  `value` (`src/tools/invoices.ts:66-89`; the long comment at `src/tools/agreements.ts:8-24`
  explains why the flat object was not good enough).
- A `WORKFLOW_ALLOWED_PATHS` allow-list per resource (workflow, event, action) with path
  normalisation (strip one leading slash, resolve aliases), `/id` values forced to positive
  integers, reference paths forced to `{ id }`, and non-removable paths rejected
  (`src/tools/invoices.ts:120-160`).
- Validation throws before any Manage call, listing **every** offending operation in one message
  so the caller fixes them in one pass, and the handler turns that into
  `{ isError: true }` rather than letting it throw (`src/tools/invoices.ts:221-257`).
- The body sent to Manage always has the leading slash (`toManageInvoiceOperations`,
  `src/tools/invoices.ts:104-109`).

The allow-listed paths themselves depend on 1.4's payload shapes, so this package does not
enumerate them.

### 4.5 Errors and retries — copied from `src/api-client.ts` and `src/tools/invoices.ts`

Call `client.get/post/patch/delete` and let `CwApiError` through unchanged; add no logging. Wrap
each call in `withSingleRetry(() => …, backoffMs, retryable)` imported from `./invoices.js`, with
the narrowed predicate for non-idempotent writes: 429 always, 5xx only when the request is safe to
replay (`src/tools/invoices.ts:273-278`). A `POST` that creates a workflow is **not** safe to
replay on a 5xx — propose 429-only for creates, and state that in the description, mirroring how
`cw_update_invoice` states its own policy.

### 4.6 Test mocking — copied from `src/__tests__/invoices.test.ts`

Each new test file copies `GATEWAY_HEADERS`, `fakeResponse`, `mcp()` and the
`vi.stubGlobal("fetch", …)` / `afterEach(vi.unstubAllGlobals)` pair verbatim from
`src/__tests__/invoices.test.ts:16-50` (they are duplicated per file today, not shared — keep it
that way rather than introducing a helper in this package). Per the brief, each tool gets
assertions for: request path, method, body, JSON Patch handling, `dryRun` making no write
(`expect(fetchMock).toHaveBeenCalledTimes(1)` and the one call being a GET), the `confirm` guard
refusing without any fetch (`expect(fetchMock).not.toHaveBeenCalled()`), and error passthrough
(assert on the `returned 4xx (reference …)` message shape). Pure helpers in `workflow-patch.ts`
are tested directly. Mocks only — per Brian, 2026-12-01, there is no ConnectWise sandbox, so the
"tried manually against a sandbox" item in the build brief's *Done when* cannot be met and should
be struck or deferred.

---

## 5. Where the build brief does not fit the existing patterns

These are **decisions for Brian**, listed rather than silently resolved.

### 5.1 `dryRun` on creates and deletes has no precedent

`dryRun` exists on exactly two tools, both JSON Patch updates (`cw_update_invoice`,
`cw_update_agreement_addition`), and both implement it as *GET, apply patch in memory, return
preview*. The brief requires it on **every** write tool, which includes creates and deletes where
there is nothing to GET-and-patch. Proposed extension, flagged as new:

- create: validate, build the body, return `{ dryRun: true, saved: false, payload }` with **no**
  HTTP call at all.
- delete: GET the target record and return `{ dryRun: true, saved: false, wouldDelete: <record> }`.

This introduces a second `dryRun` result shape (`payload` / `wouldDelete` alongside `preview`).
Alternative: force one key name for all three. Needs a ruling so the tests and README can be
written once.

### 5.2 `confirm: true` does not exist anywhere in this repo

There is no `confirm` parameter on any of the 89 current tools. The existing convention for an
irreversible write is **description-only**: `cw_close_adjustment` says "It is not reversible…
confirm with the user before calling this" (`src/tools/procurement.ts:625`) and backs it with
server-side state guards (already-closed, no detail lines) rather than a flag;
`cw_delete_time_entry` is a bare delete with a warning sentence
(`src/tools/time-entries.ts:586-599`). The brief requires `confirm: true` on the three delete
tools, so this is a **new convention** being introduced by the workflow work. Proposal: a shared
guard in `workflow-patch.ts` returning `{ isError: true }` with a fixed message when `confirm` is
not exactly `true`, and `confirm` left out of `inputSchema.required` so the failure is the tool's
clear message rather than a schema error. Worth deciding whether the same guard should later be
retrofitted to `cw_delete_time_entry` for consistency — **not** in this epic's scope.

### 5.3 "Created inactive by default" means writing a field the caller did not ask for

Every existing create builds its body only from values the caller supplied
(`src/tools/catalog.ts:95-108`); none injects a safety default. The brief requires new workflows
and events to be created inactive unless the caller explicitly sets them active, so the tool will
send an `inactiveFlag` / `activeFlag` value of its own. Two things are needed: 1.4 must confirm the
field's real name and polarity (ConnectWise is inconsistent — `closedFlag`, `cancelledFlag`,
`inactiveFlag` all appear), and a ruling on whether such a create is still `ADDITIVE_WRITE`. The
precedent cuts the other way: `cw_create_time_entry` was made `DESTRUCTIVE_WRITE` precisely
because it manipulates flags beyond the record being created
(`src/tools/time-entries.ts:558-561`). The table in section 3 assumes `ADDITIVE_WRITE` (the create
touches only the record it is creating); say if you want it destructive.

### 5.4 `cw_list_workflow_actions` has no `cw_get_*` sibling

The brief names `cw_get_workflow_event` but only `cw_list_workflow_actions` — no
`cw_get_workflow_action`, even though the endpoint list includes
`GET …/actions/{actionId}`. Deliberately **not** invented here. Say whether to add it.

### 5.5 Three endpoint capabilities in the brief have no tool named for them

- `PUT /system/workflows/{id}` — no tool is proposed for it, and `CwManageClient` has **no `put`
  helper** (`src/api-client.ts:264-285`); a PUT tool would need one added. The brief's tool list
  only asks for PATCH, so the proposal is to skip PUT.
- "A copy endpoint for workflows if one exists" — in the endpoint list, absent from the tool list.
  Not proposed. If 1.4 confirms it exists and you want it, it needs a name
  (`cw_copy_workflow`) and a ruling.
- "trigger options and notify types if they exist" and "user-defined field options" — the brief
  asks for them but does not name tools. Candidate names, needing your yes before they are built:
  `cw_list_workflow_trigger_options`, `cw_list_workflow_notify_types`,
  `cw_list_workflow_userdefined_field_options`. They are **not** counted in section 3's totals.

### 5.6 `cw_set_workflow_active` overlaps `cw_update_workflow`

It is a convenience wrapper over the same PATCH. The repo has a precedent
(`cw_close_adjustment` is a wrapper over `PATCH closedFlag`, with read-then-guard logic
and `DESTRUCTIVE_WRITE`), so the pattern fits — but note that this is the single most dangerous
tool in the set, because activating a rule is what makes it start emailing customers and editing
records. Proposal: build it last, require `confirm: true` when activating (not when deactivating),
and have its description carry the email warning in the strongest terms. Flagged because the brief
marks it optional and does not ask for a `confirm` on it.

### 5.7 Description warnings are a per-tool obligation with no mechanism

"Tool descriptions must warn that active rules can send email and update records" has no shared
mechanism in the repo — descriptions are plain strings. Proposal: a single exported
`WORKFLOW_EMAIL_WARNING` constant in `workflow-patch.ts`, concatenated into every workflow tool's
description, and one test asserting it appears in the description of every `cw_*workflow*` tool in
`tools/list` (the description-matching assertion style already exists at
`src/__tests__/invoices.test.ts:150-153`).

### 5.8 Repo-level notes that will affect the later epics

- `CONTRIBUTING.md:30` (upstream) says to open pull requests against `main`. Consult IT's
  convention for this repo is a branch off `dev` into `dev`, with `main` reached by promotion.
  Follow `dev`; `CONTRIBUTING.md` is upstream's and was not rewritten on the fork.
- `.releaserc.json` + semantic-release means commit messages drive the version. Conventional
  Commits, `feat:` for the tool additions.
- `.github/copilot-instructions.md` describes a different architecture (Jest, service classes,
  navigation tool) than this repo has. It will produce misleading review comments on the workflow
  PRs. Correcting it is outside this package.
- `package.json` has no `test:e2e` script while the checks workflow's full tier calls it (see
  section 0).
- The LICENSE file and the WYRE Technology attribution are untouched by anything proposed here.

---

## 6. What a reviewer should check

1. Every tool name in section 3 appears in the build brief's list, and nothing in the brief's list
   is missing from section 3 or section 5.5.
2. Each file reference resolves and shows the pattern described — the load-bearing ones are
   `src/tools/invoices.ts` (allow-list, `dryRun`, retry), `src/tools/annotations.ts` (the three
   constants), `src/cw-security.ts` (the `RULES` array), `src/__tests__/invoices.test.ts` (the
   mocking harness) and `src/__tests__/tool-annotations.test.ts` (the hard-coded name sets).
3. The eight items in section 5 are decisions you are content to make before code is written.
