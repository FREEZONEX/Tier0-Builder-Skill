---
name: align-platform-app
description: >-
  Migrate imported applications into the Tier0 TanStack Start scaffold, align
  an existing Tier0 app with upstream scaffold changes, or move app-owned
  browser/mock business persistence into Tier0 UNS collections. Use for explicit
  platform alignment, migration, and scaffold upgrades; ordinary feature or
  visual edits alone do not require a full alignment audit. Also use when an
  instruction says "align this app to the latest scaffold" or "追平到最新脚手架",
  or asks to update tier0Scaffold in package.json after aligning.
---

# Align Platform App

Preserve the application's business behavior while closing the platform gaps
within the user's requested scope. The canonical scaffold is
`https://github.com/FREEZONEX/Tier0-App-Scaffold.git`, branch `main`
(Tier0 cloud), unless the user
chooses a specific ref. A newer template is not permission to overwrite
business routes, schema, role mappings, branding, or intentional design choices.

At import, the platform compares the app's `package.json` top-level
`tier0Scaffold` marker with the current scaffold; when it is missing or
different, the Builder offers the user one of these instructions:

- `/skill:align-platform-app 将本应用追平到最新脚手架，保留业务代码，完成后更新 package.json 的 tier0Scaffold。`
- `/skill:align-platform-app Align this app to the latest scaffold, keep business code, then update tier0Scaffold in package.json.`

Treat either as an existing scaffold update against the target above, ending
with the `tier0Scaffold` write-back described under Completion.

For an App without `[i18n]` in `artifact.toml`, Builder Settings offers an
"Upgrade scaffold for i18n" action that fills `/skill:align-platform-app`
followed by a request such as 「升级后要支持多语言」. Treat it as the same
update, to v67 or later. Settle the languages as
[App Identity And Design Contract](references/platform-contract.md#app-identity-and-design-contract)
describes, asking the user when the message does not name them, and make the
v67 code changes in
[cloud-architecture-upgrade.md](references/cloud-architecture-upgrade.md)
with the declaration. `[i18n]` added alone breaks `npm run build` after the
next publish.

## Choose The Scope

Identify the source using its marker, Git history, and actual platform files
(`artifact.toml`, `server.mjs`, Gateway middleware, health/manifest routes).
A missing marker or one missing file can be the drift to repair; neither an
`artifact.toml` alone nor its absence proves the app's origin. If the project
is clearly unrelated to the scaffold and only alignment was requested, report
"not a Tier0 scaffold app; alignment not applicable" without changing files or
writing the marker. An explicit import/migration request still proceeds.

- **Imported app migration:** inventory the source and choose direct conversion
  or a temporary compatibility boundary. Read
  [migration-workflow.md](references/migration-workflow.md); for a large or
  fragile source, also read
  [compatibility-boundary.md](references/compatibility-boundary.md).
- **Existing scaffold update:** compare the app's known base, local changes,
  and target scaffold commit where possible; an existing `tier0Scaffold.ref`
  in `package.json` identifies the known base. Classify drift as required platform
  contract, app customization, or unrelated change. Patch the requested surfaces
  and their necessary dependencies. A full v7-to-cloud alignment necessarily
  replaces the old persistence architecture; a scoped SDK/UI repair does not
  authorize that cutover or a full UI rewrite. With no known base, inspect
  diffs and callers rather than treating every difference as template drift.
- **Cross-architecture upgrade:** read
  [cloud-architecture-upgrade.md](references/cloud-architecture-upgrade.md).
  Select the path using both provenance and actual code: v7/Drizzle needs a
  persistence rewrite, v8 replaces its local client, and v9–v11 reconcile
  SDK/runtime contracts. Apps before v27 also need the coordinated visitor,
  service-authorization and change-relay migration before the v28 SDK can run.
  Already aligned v28–v29 Apps follow the v30 and v30 → v69 sections for the
  SDK and guidance refresh, without another persistence rewrite.
  Whether records exist depends on the target
  collections, not the version. Mixed or partially upgraded apps need a
  per-surface inventory, not a version-number shortcut.
- **App-owned server persistence:** when an import or full alignment finds the
  app's own SQL client, connection pool, ORM, or settings such as `DATABASE_URL`,
  follow the SQL rewrite in [cloud-architecture-upgrade.md](references/cloud-architecture-upgrade.md#drizzle--v7-and-earlier)
  whatever the app's origin. That database is App-owned persistence, not an
  external system of record, unless the user says to keep it.
- **Persistence cutover:** read
  [local-state-to-collections.md](references/local-state-to-collections.md) only when
  app-owned durable records actually use browser storage, persisted client
  stores, in-memory mocks, or fixtures; server-side databases follow the entry
  above. UI preferences and caches are not durable business records. Preserve
  external systems of record unless migration of their ownership is explicitly
  in scope.
- **Review only:** inspect and report evidence and proposed changes without
  modifying the app or registering platform metadata.

When asked to continue until alignment is complete, take the next authorized
step after each progress update. Ask only for a missing input, permission or
business decision that actually blocks the work, such as a change to business
behavior, existing records, access or scope. Continue independent steps while
waiting. If the session must end, record the next executable action, its
evidence and any dependency so the next session can resume under the same
authorization. Leaving records in the original environment needs no decision.
Never silently consolidate roles, delete records or reset them to pass a gate.

## Establish The Baseline

Read [latest-template-source.md](references/latest-template-source.md) to select
and record an exact upstream commit. Inspect changed contract surfaces relevant
to the task, not every platform subsystem for a narrow update. Read the affected
sections of [platform-contract.md](references/platform-contract.md) before
changing routing, runtime, auth, data, design, or packaging contracts.

If remote access fails, a user-provided package or cached commit may support
bounded work; state the exact baseline and that freshness is unverified. Do not
claim it is latest or rewrite the Skill inside the target App. Platform-managed
Skills are injected by the orchestrator and must not be vendored into the App.

When implementation, docs, and locked tests disagree, trace actual behavior and
record the conflict. Do not grant extra access, delete business behavior, or
weaken a gate to reconcile contradictory guidance.

## First App Edit In A Full Alignment Or Migration

Keep the initial inventory read-only. Name the contracts that must pass for the
selected target and scope, and how to verify each changed behavior. Keep a
recoverable copy of the original root `AGENTS.md`, including uncommitted App
edits, in existing history or outside the App. Compare it with the source
scaffold at its known base. Look for App-owned additions *inside* inherited
sections as well as separate sections. If the base is unknown, use the target,
App code and tests to identify business rules before replacing the file.

The **first write to the App** replaces root `AGENTS.md` in one edit, or creates
it if absent. Start with one verbatim copy of the pinned target file. Read
each App-owned section sentence by sentence. Put its surviving rules under a
single `## App-Specific Rules` heading, retaining their wording and grouping.
Preserve roles, permissions, formulas, precision, lifecycle, copy and other
business requirements. Rewrite only the obsolete mechanism in a mixed rule
(e.g. preserve price precision when retiring its SQL trigger). Drop retired
platform commands. Never concatenate old and new files in either order.

Re-read the resulting file before touching code, dependencies or build config.
On resume, check the on-disk file against the same target and saved business
rules. Reuse it if correct, otherwise reconcile it before further edits. If
already correct on entry, no rewrite is needed. Review-only and scoped repairs
keep their original scope.

## Initialization, Blockers, and Historical Data

Read [first-ensure-and-runtime-blockers.md](references/first-ensure-and-runtime-blockers.md)
for first initialization or a platform/API blocker. A context 403 saying
`active hosted App data policy required` can mean no policy yet or a disabled
policy; verify identity and the real declarations with ensure dry-run before
assigning a cause. Context success is not a prerequisite for first ensure.
Never override an explicit revoked grant or disabled policy.

Continue independent source reconstruction and available checks while runtime
verification is blocked. A context 403 or unconfirmed collection permissions
block only runtime acceptance. Do not stop at a migration plan, keep the old
data source to protect historical records or because the target API is
blocked, or write a completion marker without required runtime evidence.

For every pre-v13 source, historical records are whatever the target
collections actually hold, including any the platform's export carried over.
Do not connect to the original database or environment or request connection
configuration.
During import or full alignment, convert App-owned SQL callers and remove their
connection setup before invoking migrated routes, loaders, or startup hooks;
legacy modules can connect on import. Do not exercise a route that still reaches
the old database, and 500 turning into 503 is not a fix.
When import or full alignment finds App-owned SQL persistence, the opening
plan tells the user all three points: the original database is neither
connected to nor changed; historical data does not migrate with alignment, and
if needed the user imports it separately on the UNS side, outside Builder;
reconstruction is unaffected and does not wait for any data. Do not guide an
export, describe import or manual-entry steps, or import historical data
yourself. The original deployment and its data stay untouched; rewriting this
App's source is the alignment itself. Report "source rewritten" and "runtime
acceptance pending/passed" separately.

## Apply The Relevant Contracts

- Keep the existing TanStack Start project; do not reinitialize it or introduce
  Next.js patterns. Preserve the scaffold production entry, health/manifest,
  router/root, Gateway and Vite boundaries; reconcile changes to these files
  deliberately when platform/runtime alignment is the task. Never hand-edit
  generated `src/routeTree.gen.ts`. `artifact.toml` sets no production run
  `image`: the platform supplies each environment's runtime image, so delete a
  hardcoded `[services.production.run].image` such as `node:22-alpine`.
- Preserve route semantics. A nested list/detail resource needs an outlet and
  index/detail routes; a standalone detail uses trailing-`_` opt-out. Navigation
  leaves must resolve to unique real routes. Use `apiUrl()` for local APIs.
- Gateway owns login, logout, identity, and role assignment. Remove imported
  App-local sessions, logout and role-picker implementations in a full migration.
  Authorize with `user.roles` permission union, never `primaryRole`. Preview
  carries the developer's view-as role set with the same union; without a
  selected role it has zero roles/permissions; there is no admin fallback.
  Read identity only through the target's `X-Tier0-Visitor` parser: the front
  door strips client-supplied Tier0 headers before setting it. Do not retain
  legacy identity-header fallbacks, token verifiers or JWKS configuration.
  `app_roles` supplies every assigned role; `active_role` only orders display.
  Every defined role must be represented in matrix, metadata, and `roles.json`;
  each `roles.json` entry follows the target's format (from v67
  `role_name_i18n` in every `[i18n]` language, before it a non-empty `name`),
  never `display_name`.
  The current template recommends at most three roles for a first version;
  this is advisory, not a cap on migrating existing business roles. Preserve roleless sources without inventing
  privileges. Use the reference's environment-specific auth checks when affected.
- For data changes, declare collections with `defineCollection` from
  `@tier0/sdk-v2/data/define` in `src/data/collections.ts` and list them in
  `collections`; the schema is a storage schema limited to the subset in the
  scaffold's AGENTS.md → App Data. The App ensures every declared collection on
  first data access; there is no SQL database, migration or `db:push` step.
  Preview and the deployed App share the same collections, ensure only widens,
  and narrowing or description changes go through `schema:replace` via the tier0
  MCP. Baseline records are the declaration's `seed`, written once when the
  collection is created. `indexes` declares only unique business keys and
  TTL: from v46 the platform creates, rebuilds and drops query indexes from
  real filters, sorts and `$lookup` joins, so never declare plain or `gin`
  indexes for lists or add one before a `$lookup`. A slow query is fixed in
  the query code from the collection's `slowShapes` in `/uns/app/context`,
  not by changing `indexes`.
  New collections require a `directoryPath` from the workspace root; inspect
  existing directories and use the actual ISA-95 equipment/business hierarchy,
  with shared data at a suitable common ancestor. Do not invent missing levels
  or default to one root-level App folder. An App/business-module directory is
  valid within the known scope, e.g. Factory → Line → MES → Work orders.
  Each path has 1–16 business-name segments,
  each at most 63 characters. Preserve existing aliases, locations and grants;
  old aliases may omit the path, and changing a declaration does not move them.
  Resolve the business scope before creating missing aliases. Include paths
  when preparing declarations for a new environment, and verify the actual
  ensure payload with `npm run data:schema` and a dry-run before first creation.
- HTTP routes authenticate/validate and call services; services own data access
  (`data` from `@/lib/data`), invariants, `data.transact` steps, and supported
  lifecycle transitions. All data calls act as the App; services must receive
  the authenticated visitor and enforce read filters, write authorization and
  field visibility. The platform no longer narrows App data by employee.
  Keep `runWithAbortSignal` in request middleware and use `runDetached` only
  for work that must outlive the request; carry its business authorization
  deliberately. Align `canSeeChange` in `src/lib/change-visibility.ts` with
  those service rules so record IDs do not reveal inaccessible records.
  Durable writes must survive reloads, and data-layer
  errors (`DataError`) must not fall back to browser state or fixtures.
  Services never insert baseline rows on startup or when a list is empty. Do
  not impose blanket CRUD on ledgers, audit events, or other domain objects
  with restricted actions.
- Keep Node-only modules out of client/mixed import graphs. Load Tier0 SDK
  modules lazily inside server actions through `@/lib/tier0`; values from
  `@tier0/sdk-v2/data` stay in services, `src/lib/data` and `src/start.ts`,
  while any file may import declarations from `@tier0/sdk-v2/data/define`. Use
  runtime `resolveAppId()` for platform App identity, not the human name or a
  hard-coded UUID. Application files use platform File Storage.
- The platform SDK is `@tier0/sdk-v2`; copy the exact dependency spec from the
  selected scaffold (npm `0.22.0` at v69; keep a newer exact release the App
  already declares), reconcile the authoritative
  lockfile and delete any old local SDK archive. `client.streams` and
  `Tier0MQClient` run only on the App server; browser pages call
  authenticated App routes. MQTT topics
  must use `appTopic()` under `apps/<TIER0_APP_ID>/<preview|deployed>/`.
  Fixed platform capabilities remain constrained by the key and workspace
  plan. Stream requests need request grants; Stream messages use published
  manifests. Before linking an external collection or expanding access, follow
  the [external collection grant management workflow](references/platform-contract.md#fixed-app-capabilities-and-external-collections).
  Grant changes apply from the next request without republishing. An app
  on `@tier0/sdk` (v1) moves to it: replace the dependency, re-point imports to
  the v2 entries, and rewrite calls whose v1 APIs no longer exist (UNS v1, Flow,
  project members, `getTier0UnsApi` / `getTier0FlowApi` / `getTier0SystemApi`).
  Read [the SDK contract](references/platform-contract.md#sdk-upgrades) and the
  Skills shipped in `node_modules/@tier0/sdk-v2/skills/` before rewriting SDK
  calls. Skill replacement alone does not change the installed SDK. For MQTT
  authentication failures, check the installed SDK and key type before
  replacing credentials or overriding identity. Delete App code that blocks on
  the `published` flag of `members.listApp` (a 409, an error, or a "publish
  first" message) and keep the rest of that feature as it was; the SDK contract
  has the member-query rules.
- For affected UI, read current `DESIGN.md` and compose the existing primitives.
  Ordinary `_app` roots use `page-shell` for shared responsive padding; avoid
  duplicate outer insets. Station/review/monitor keep their own spacing.
  Interactive pages remain usable at 375px with local wide-content scrolling.
- Replace native product `alert`/`confirm`/`prompt` with toast or application
  dialogs. Follow the reference's asynchronous confirmation pattern: open first,
  mutate only on confirmed submit, preserve cancellation and pending/error states.
  This guidance does not require adding a scanner or build gate.
- Preserve valid branding. For generated/rebranded assets, keep root `icon.png`
  and an identical `public/app-icon.png`, plus root `cover.png` when registering
  a cover. Register root paths only; report local files and remote metadata sync
  separately. Sizes, dimensions, and identity details live in the reference.

## Verify The Changed Behavior

Use the scaffold's full `npm run build`; its automatic postbuild checks are the
App's gate, and `vite build` alone is insufficient. Keep locked tests and
verification scripts intact. For a requested upstream gate update, take the
verified matching upstream files/hash set together; do not edit their assertions
or hash values merely to accept failing app code. Leave
`src/lib/template-state.test.mjs` as the template ships it: it asserts the blank
template and runs only in scaffold CI, not in the App build. Nonblocking UI
advisories are not build failures.

Managed preview owns dependency installation and process startup. Use
`preview_restart` and the selected scaffold's state/log files; do not race it with manual
installs or dev servers. In an unmanaged environment use the authoritative
lockfile. Distinguish exact install, full build, and runtime results; an install
that changes the lockfile does not prove the original lockfile works.

Scale further verification to affected behavior:

- **Routes/UI:** run `npm run smoke:routes -- <local-url> [/changed-route ...]`
  using the ready preview port from `/dev/shm/.tier0/preview/state.json`;
  inspect hydration/browser errors, exercise changed
  interactions, and check affected mobile layouts. The container-local URL is a
  self-check address, not the user-facing preview link.
- **Roles/auth:** test relevant Preview, deployed union/empty/unknown roles,
  malformed/missing/wrong-App visitor headers, machine identities rejected,
  and unauthenticated cases from the contract reference. Verify service data
  scope and change-event visibility separately from menu/action permissions.
- **Persistence:** prove supported operations through HTTP, validation and
  authorization failures, reload/restart durability where controllable, and
  visible data-layer failures (`DataError`) without local fallback. Preview
  writes land in the same collections as the deployed App, so write test
  records only where authorized and clean them up; never `deleteMany` or
  recreate a collection to reset it.
- **Live updates:** when the migration changes the event path, record connection,
  heartbeat, delivery of an authorized change to the intended viewer, and
  recovery after reconnect separately. Exercise the affected path with authorized
  isolated data. If required delivery or reconnect evidence is unavailable, name
  the missing observation and keep that contract pending.
- **Runtime/deploy:** when changed or delivering a full migration, verify
  production entry, host/port binding, health, manifest, SSR and client assets
  under the target environment. A static build does not prove deployability.
- **Package:** confirm whether the deliverable is source or a built runtime
  artifact and check the actual importer layout. Verify CRC, exclusions, and
  correspondence to the declared source; do not require build output in a source
  ZIP or ship dependencies by default.

For failures, load only the relevant section of
[import-troubleshooting.md](references/import-troubleshooting.md).
Use `preview-runtime-stability` for managed preview failures only when injected;
otherwise inspect available logs/tools and report unavailable verification.

## Preview Member Repair

For a scoped member-picker repair, preserve business code and data while
updating the selected SDK dependency and lockfile together.
Use the SDK version the selected scaffold pins (0.22.0 at v69), or keep a
newer one the App already declares.
For pre-v27 Apps this also requires the coordinated auth/data/stream migration
in [cloud-architecture-upgrade.md](references/cloud-architecture-upgrade.md#cloud-apps-before-v27).
Do not install this SDK alone into code that still uses removed SDK APIs.
If a narrow repair does not authorize that migration, keep a compatible SDK
and report the concrete upgrade dependency instead of expanding the scope.
Remove only publish-state guards that block draft member selection; retain
business-role checks and filters. Refresh injected SDK/Builder guidance and
restart the managed preview so both dependencies and process environment reload.
Do not mark a narrow SDK repair as a full scaffold alignment.

Verify a never-deployed App with an assigned draft role: the App's server call
must send draft scope automatically and return the assigned active members,
including group inheritance. Check production scope separately. If the
preview process lacks its platform runtime injection, or Gateway/SYS does not
forward scope, report that platform prerequisite instead of setting runtime
variables in App source or telling the user to publish. Build success is not
runtime membership acceptance.

## Completion

Re-read the final root guidance against the target and the original App rules.
Check the file starts with the exact target text once and that every retained
App rule appears in the App-specific section. Inspect that section
for instructions to use each retired mechanism and for lost business rules.
A directive to run old SQL bootstrap blocks the marker even after a green
build. An upstream prohibition on SQL is valid. Account for each App-owned
sentence removed or rewritten and why.

For each applicable target contract, report the observed pass, failure or
missing evidence. Keep the original marker while any required contract fails
or lacks evidence, including service authorization, private event visibility
and applicable persistence/runtime checks. Ordinary business-document polish
can follow. For a missing fixture or historical regression, identify the
unverified behavior and its relationship to the migration. Defer it only with
evidence that it falls outside the required checks and the migration preserves
the affected behavior. Record deferred items separately from passes.

After full alignment passes, copy the exact `package.json.tier0Scaffold` object
from the pinned target, then read it back from the App and compare both fields
(`version` and `ref`). If the target has no marker, leave it absent and report
that. A scoped repair, partial upgrade or non-scaffold review never stamps
the target version. Report the source and target, preserved business behavior,
intentional divergence and verified marker separately from any publication or
deployment.

## List-Page Foundation

When the authorized migration or UI alignment includes creating or rebuilding
list-type pages, default to the selected scaffold's `MetaListPage` and follow
its `docs/component-kit.md`. Map existing metadata, real query services,
permissions and business actions through `ComponentKitProvider` and the page's
extension props. Preserve saved views and existing workflows where applicable;
do not replace business data with gallery fixtures. Lower-level tables are not
the default page shell. A concrete workflow mismatch or explicit user choice
may justify a different composition; record it. This default does not authorize
rewriting working list pages during an unrelated runtime, SDK or auth alignment.
