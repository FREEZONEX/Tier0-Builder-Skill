---
name: app-builder
description: >-
  Build a runnable industrial-enterprise app or substantially expand an existing
  app from user requirements or specs/spec.md. Use for implementation of business
  workflows and modules, not requirements-only work, ordinary copy or field edits,
  isolated UI repairs, or backend-only fixes.
---

# App Builder

Deliver the agreed business capabilities as visible, executable user paths.
Use the existing stack and preserve the user's domain language. Requirements
come from the user and `specs/spec.md`; platform details come from the target
scaffold's current instructions and implementation.

## Work Modes

- **First release:** if `specs/spec.md` is absent, use `$app-srs` and continue
  implementation unless the user requested requirements only or clarification
  is necessary. Deliver the bounded first-version commitments.
- **Substantial extension:** preserve existing behavior, update affected SRS
  sections, and implement the requested delta.
- Ordinary field, copy, or style edits do not need this workflow or a full
  delivery map. Update affected SRS sections only if business meaning changes.

## Delivery Map

For a first release, map every First-Version Commitment (FC). For a substantial
extension, map only the affected commitments. Keep this as a short working aid:

| FC | Visible entry | Executable user path | Data/state proof | Status |
| --- | --- | --- | --- | --- |

An entry must be discoverable from navigation, a work queue, a primary action,
or an intentional in-page link. A hidden route, standalone URL, or metric
without a path to the work does not fulfill a commitment. If a commitment
cannot be delivered, identify it explicitly; do not silently move it to future
work. Expose speculative capabilities only if implemented.

## Implementation

1. Read the SRS, target scaffold instructions, root `DESIGN.md`,
   `src/styles/globals.css`, and relevant existing routes, services, and
   primitives before implementing UI.
2. Establish the app shell, navigation, and primary business surface. Connect
   the core workflow through validation, service/API mutations, and feedback;
   supporting commitments can be smaller but must remain operable.
3. Use coherent example records across relevant lifecycle states when the
   target environment permits them. Do not substitute fixtures for real writes.
4. Give primary pages distinct purposes and information hierarchies. Share
   primitives and services; merge redundant top-level pages rather than making
   superficial title/filter variants of one full-page workspace.
5. Keep the delivery map current and verify using the single
   [delivery checklist](references/verification-checklist.md).

Use management workspace pages for ordinary business operations. A dedicated
station, review, or monitor surface is appropriate when the requested work
needs it; link any committed workflow from its intended primary experience.
Use [product patterns](references/product-patterns.md) for lifecycle examples
and category-specific density only when relevant to the SRS.

Recommended, automated, rule-based, and bulk actions show their basis and
impact and obtain confirmation before mutation. Use the scaffold's existing
action primitives. Preserve technology choices and use verified SDK/helpers
for Tier0 integration rather than inventing clients or credential screens.

## UI and Platform Boundaries

Use `DESIGN.md`, tokens, and shared form, overlay, table, and action primitives.
Preserve their colors, typography, radii, shadows, and base control appearance.
A request for a more modern, polished, or attractive UI stays within the current
system unless the user explicitly requests a design-system change. Layout,
grouping, proportions, density, and interactions remain workflow-specific;
composition freedom does not include restyling shared primitives. Use existing
variants for appearance and page-level classes for layout. Build missing
components from existing semantic tokens.

For list-type pages (master data, ledgers, documents, tasks, or searchable
record collections), default to the target scaffold's `MetaListPage` from
`@/components/kit/meta/meta-list-page`. Read `docs/component-kit.md` and the
component props; configure metadata and extend its business-action hooks instead
of rebuilding search, views, columns, sorting, and pagination. Wire an
application-scoped `ComponentKitProvider`, a real data adapter, and permissions;
logical resource paths and gallery fixtures are not implemented app services.
Enable only capabilities required by the workflow and backed by real services.
`DataGrid` / `DataTable` are lower-level display tables; `DetailTable` is for
editable line items, not the default list-page shell. An explicit user choice
or a concrete mismatch (chart-first report, Kanban/Gantt, scan-first station,
or embedded detail table) can justify another composition; record the reason.
If the target scaffold lacks this component, report the compatibility gap and
follow the authorized alignment scope rather than inventing the import.

Print and show attachments as the target scaffold's `docs/component-kit.md`
(打印与附件) and `docs/platform-integration.md` (Attachments) describe (v55
and later).

Give each primary page a clear main work area through position, size,
typography, spacing, and density. Avoid meaningless equal-weight card grids;
plain sections and dividers can establish hierarchy. Use existing selected and
semantic states where meaningful; a visual center does not require a colored
panel or decorative effect.

These instructions guide generation, not additional UI acceptance gates.
Cosmetic deviations alone must not block delivery or trigger whole-page
regeneration; preserve usable work and keep any correction scoped.

Keep controls legible, field groups stable, and dense content within intentional
scroll regions. Follow the target scaffold's server/client and data boundaries:
declare collections in `src/data/collections.ts` and access records only from
services through `data` from `@/lib/data`. Read the target scaffold's App Data
contract before implementing persistence. In v28 every data call acts as the
App; the platform does not filter records by employee. Services receive the
authenticated visitor and apply read filters, write guards and field visibility
using the App's role rules. Keep `runWithAbortSignal` in `src/start.ts`;
`runDetached` is for work that must outlive a request, not an authorization
mechanism. Do not reintroduce employee delegation or legacy identity headers.
Baseline records belong in declaration `seed`, written on collection creation, never service startup or empty reads.
Keep collections lean for the business scope: embed bounded child items, approval/status history and notes inside the parent document, keep static code tables/enums in code, and declare a separate collection only for an independently managed object or an unbounded log/ledger (do not add join tables, unrequested `audit_logs`, or `counters` collections unless gapless sequential numbering is required). In `indexes` omit entries by default and declare only genuine business unique keys and TTL (v46): all indexes share the workspace's 500-index physical quota (unique = 1, business-field TTL = 2, archived collections keep their indexes, and App declarations evict platform query indexes), so prefer natural `_id` keys instead of redundant `unique` indexes. The platform builds, drops and rebuilds query indexes from live queries, so do not add indexes for filters, sorts or `$lookup`; when a query is slow, read the collection's `slowShapes` in App context and change the query code.

Load client data with `useRequest` / `usePolling` and render it through
`AsyncView`, which owns load failures: one compact line with Retry, and the
technical message behind "Details" (target scaffold `docs/ui-rules.md`,
"Loading, live data and failures"). Do not hand-roll red error panels, large
warning icons or `error.message` text, do not show a failed load as "No data",
and do not pick wording by HTTP status or English error text.

The App follows the platform language. From scaffold v67 its languages are
`[i18n]` in `artifact.toml` (`supportedLocales`, `defaultLocale` set to the
product language), read as `APP_SUPPORTED_LOCALES` / `APP_DEFAULT_LOCALE`.
Write every visible string in a `defineCopy` table read with `useCopy`
(shared labels through `useUiText()`) with a column for every declared
language, as the target scaffold's `AGENTS.md` ("App Identity and Product
Copy") and `docs/ui-rules.md` ("Product copy and language") describe. An
older App without `[i18n]` that needs languages is upgraded with
`align-platform-app`; never add `[i18n]` alone, which breaks `npm run build`
after the next publish. To name the App in its declared languages, call
`update_app_info` with `name_i18n` (and `description_i18n`), a name for every
`supportedLocales` tag; the tool reads `[i18n]` from the workspace
`artifact.toml` itself. Locales you do not send stay as they are and `""`
deletes one; `name` alone sets only the default language's name. A locale
outside `[i18n]`, or an empty default-language name after the change, is
refused, so after changing `defaultLocale` give the new default language its
name in the same turn. Without `[i18n]`, send only `name` / `description`.

Before declaring data, inspect and reuse existing business directories through
the authorized Tier0 metadata tools. Give each new collection a `directoryPath`
from the workspace root (1–16 real business-name segments, each ≤63 characters).
Industrial data follows the known ISA-95 equipment hierarchy: Enterprise → Site
→ Area → Work Center → Work Unit. Use only meaningful known levels; do not
force five levels, invent facilities, or substitute control activity Levels 0–4.
Shared data belongs at its suitable common ancestor; other domains use their
business hierarchy. An App or business-module directory is valid within a known
scope: for example, Factory → Line → MES → Work orders uses MES as the App
directory. Do not default to one root-level App container for unrelated data.
Resolve missing business scope before first creation. Generate the ensure
payload with `npm run data:schema` and verify placement in its dry-run. A new
alias without a path fails. Existing aliases stay in place when declarations
change; do not move existing data or expand grants to organize directories.

For App record views, use `useRecordChanges` with collection aliases and reload
through authorized App APIs on changes and resets. Keep the process-wide
`createChangeRelay`; adapt `canSeeChange(user, change)` in
`src/lib/change-visibility.ts` to the same visibility rules as the services,
and add or change its tests with the rule; the scaffold ships none.
The template allows all events until adapted, and record IDs can disclose
existence. The filter is synchronous and cannot fetch records: where the
event metadata cannot establish visibility, withhold the event. Do not use
removed `restricted` flags or collection-level events.
Use `openEventStream` for other App SSE routes, preserving hidden-page close,
resume and App-wake handling. Do not poll App records with `refetchInterval`
or `usePolling`; those are only
for data subscriptions cannot cover. Preserve capped counts, revision conflicts,
atomic business operations and unknown-write-outcome handling from the current
data contract. Preview shares deployed collections: validation does not
implicitly authorize resetting data or recreating collections.

Derive business roles from the SRS and register each across the target
scaffold's required surfaces in one pass; every `roles.json` entry needs
`role_key` and its names in the format the App's `docs/role-registration.md`
describes (from v67 `role_name_i18n` in every `[i18n]` language, before it a
non-empty `name`), never `display_name`. Do not assume a
reserved admin role or preview fallback. Verify each defined role's intended
permissions and the current empty-role behavior; preserve roleless scope when
appropriate. No `root` or Full Access role is generated for development. The
current first release recommendation is at most three materially distinct
business roles; it is not a hard limit. Preserve additional roles when
business scope requires them; never silently discard roles or widen access to
satisfy an advisory.
`sync_business_roles` writes nothing when it returns
`status: "confirmation_required"`: tell the user to confirm or cancel the role
plan card in the chat and end the turn. Do not retry, change a `role_key` to
get around it, or suggest publishing while it waits. The user's next message
reports the result, and `list_business_roles` holds the role names that apply;
after a cancellation, adjust the roles as the user says and sync again. You may
propose a new name for any existing role, whether reused, already bound to this
App or shared with other Apps, but never change its `role_key`. Every rename
makes the sync return `confirmation_required`, and the user chooses on the card,
role by role, whether to take the new name or keep the current one. A
description you send for an existing role is appended to its shared duties.

When you need to know who holds a role, call `list_app_role_members`; it reads
the current draft roles, so never ask the user to publish first. App code picks
people with `members.listApp` at runtime: never hard-code members, pass
`scope`, set `TIER0_RUNTIME` in `artifact.toml` or `.env`, or block on the
`published` flag with a 409 or a "publish first" message.
Show a member's `avatarUrl` (a 24h image URL, `""` without one) with the kit
`Avatar`, which has its own User-icon fallback; store only `userId` and query
again when needed, per align-platform-app's
[platform contract](../align-platform-app/references/platform-contract.md#members-and-older-sdk-callers).
If an App member picker is unexpectedly empty, use the draft-members tool to
compare assignments when available, then inspect the installed SDK, App ID,
filters and preview runtime. An Agent shell does not necessarily receive the
preview process's `TIER0_RUNTIME`. Do not turn API errors into an empty list or
claim that publishing will repair a preview integration failure.

## Platform Calls

Read `node_modules/@tier0/sdk-v2/skills/tier0-sdk-v2/SKILL.md` and the
relevant nested domain Skill; use the selected scaffold's installed SDK.
The scaffold's default is recorded once in align-platform-app's
[latest-template-source.md](../align-platform-app/references/latest-template-source.md).
Keep or upgrade it as the App's `AGENTS.md` and `docs/platform-integration.md`
("Tier0 SDK") describe (v54 and later); an older App, or one whose code
still uses removed SDK APIs, needing new contracts first uses the authorized
alignment scope. Do not mark a partial repair fully aligned.

The platform injects the App's key into its server process; SDK helpers use it.
App code does not read/log/return it or expose it to the browser. Identity is
the front door's `X-Tier0-Visitor`, with `app_roles` permission union; no other
identity header or App-local session supplies authority. Pages gate UI on
`useVisitor().visitor` (no `isLoading` / `error`) and send writes through
`requestJson`, so a refused write reloads the roles; do not fetch
`/api/auth/me` for roles or poll them.

Members, notification sending, files, Stream requests and messages are fixed
App capabilities, still bounded by the key and workspace plan. There is no
per-App platform policy to configure or approve.

The workspace LLM is available where the platform enables it: the session's
system prompt then has an "App AI (LLM)" section and the App env carries
`TIER0_LLM_BASE_URL`. Without both, say AI is not enabled in this environment
instead of building it. When it is enabled and the workflow needs AI, use
the target scaffold's AI module (`AGENTS.md`, "AI Features"): call the LLM only
on the App server through `tier0Model()` from `@/services/ai/provider` (alias
`default`; `tier0Model("fast")` only for clearly high-volume simple calls such
as classify, extract or summarize; never another name or a string model id),
adapt the shipped `/api/ai/chat`
route and `ChatPanel` instead of adding another AI stack, and build tools per
request from the visitor's permissions. The platform supplies the key: do not
add a third-party provider or LLM key, and do not ask the user for one.

For task-required access to existing collections, built-in Builder uses its
injected management identity and the installed SDK grant workflow. Verify the
real target App and collection in the same workspace; use only required access.
Read the current policy, apply incremental `changes` with `expectedRevision`,
preserve other grants and disabled status, then verify the committed receipt,
policy readback and effective access with the App identity. A revision conflict
requires rereading; an unknown write outcome requires reconciliation before retry.
Do not request an Owner/Admin role or repeat confirmation solely because this is
Builder; clarify ambiguous targets or access outside the requested task.
Backend authorization still applies. Never use an App runtime key to manage
grants or bypass a 403 by changing credentials or copying collections.
Grant changes take effect on the next request without republishing.

`client.streams` and `Tier0MQClient` run on the server through lazy SDK loaders.
Browser pages call App routes that enforce their business permissions. Stream
requests require request grants; messages use published Stream manifests and
have no per-App topic list. MQTT uses `appTopic(suffix)` under
`apps/<TIER0_APP_ID>/<preview|deployed>/`; preview/live messages are isolated,
even though App records are shared. Do not hard-code IDs, runtime segments,
broker credentials, or use browser MQTT tokens. `appTopic()` throws outside
Preview/deployed runtimes; do not spoof `TIER0_RUNTIME` locally.

## Specialist Routing

- For QR/barcode scanning, photo capture, geolocation, audio recording, file
  reading, or clipboard access, read
  [browser-platform-capabilities](../browser-platform-capabilities/SKILL.md)
  before choosing the browser API.
- Fix ordinary UI defects directly using the target scaffold's `DESIGN.md`
  and existing primitives, keeping the repair scoped. Use `$responsive-craft`
  only for complex breakpoint, sticky/scroll, or dedicated multi-viewport work.
- For preview install, process, readiness, or HMR failures, use
  `$preview-runtime-stability` when available.

## Completion

Apply the delivery checklist once to the affected scope. Report the delivered
slice, visible paths, checks and roles verified, and preview/runtime evidence.
Put missing commitments or blockers first. A build or HTTP status alone does
not prove the interactive workflow works.
