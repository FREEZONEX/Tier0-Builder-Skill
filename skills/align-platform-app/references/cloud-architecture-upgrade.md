# Upgrade Older Scaffolds to the Cloud Architecture

Read this for an existing scaffold app crossing a data/runtime architecture
boundary. For browser/mock persistence, use
[local-state-to-collections.md](local-state-to-collections.md). Resolve the
actual target commit through [latest-template-source.md](latest-template-source.md)
first; the comparison below is source evidence, not deployed-state evidence.

## Verified Old and New Sources

Compared on 2026-11-24 in `FREEZONEX/Tier0-App-Scaffold`:

- Old `main`: `822dfabf2469bc4d64f6d46f44e79b650fe3ab03`, marker
  `{ "version": 7, "ref": "3a96b2b" }`.
- Cloud `main`:
  `cb5a85e709cecd50b179919351a5c7a5563be29a` (`feature/app-i18n-name` until it merges), marker
  `{ "version": 70, "ref": "185077d" }`; runtime deployment not verified.

| Surface | Old main / v7 | Cloud / v70 | Migration consequence |
| --- | --- | --- | --- |
| App persistence | `src/db/**`, Drizzle and PostgreSQL | `src/data/collections.ts`, SDK data client via `@/lib/data` | Rewrite declarations and services; preserve business invariants |
| Initialization | `bootstrapModule`, SQL table/index setup, `db:push` | One ensure of declared collections on first access | Remove SQL bootstrap and scripts; never add a parallel ensure cache |
| Runtime configuration | `DATABASE_URL`, `DIRECT_DATABASE_URL`, `DB_SCHEMA` | Injected `TIER0_API_HOST` / `TIER0_API_KEY` | Remove app database connection usage; no credential UI |
| SDK | `@tier0/sdk` `^0.5.4` (locked 0.5.4) | `@tier0/sdk-v2` 0.22.0, exact npm version | Rewrite removed APIs; package rename alone is insufficient |
| Request scope | Gateway auth and CSRF middleware | `X-Tier0-Visitor` plus `runWithAbortSignal(request.signal, ...)` | App services enforce visitor data permissions; platform data calls act as App |
| Live App records | Request hooks / polling | `useRecordChanges` and authenticated `/api/uns/subscribe` | Events invalidate reads; they do not replace authorized API reads |
| Preview roles | Single selected role | Selected role set with permission union | Update Gateway/auth helpers and multi-role tests together |
| Production run | Explicit image in artifact | Platform-selected image | Remove run image pin; keep literal argv and Node entry |
| Verification | SQL/schema contracts | Data declarations, seeds, data-layer and stream tests | Replace retired gates with the complete upstream file/hash set |

The owning evidence is the two commits' `package.json`/lockfile,
`src/start.ts`, `src/lib/{visitor,auth,tier0}.ts` at v70 (older sources use `gateway.ts`), `artifact.toml`, the
added/removed data files, `AGENTS.md`, and `docs/platform-integration.md`.
Compare these at the chosen commits; do not infer a rollout from a merged source.

## Choose by Implementation, Then Provenance

Record the marker, known source commit, installed/locked SDK, data imports and
request-context provider. Marker numbers are clues, not proof: a partially
aligned app may still carry v7 while already using collections. Never migrate
or recreate existing collections merely because the marker is old. Likewise,
check what the target collections hold instead of assuming whether records
exist. At every version, historical data stays outside alignment (the user
imports it on the UNS side if needed), and missing old data never stops source
alignment.

### Drizzle / v7 and Earlier

Reconstruct from source models and business behavior without connecting to the
old PostgreSQL database or requesting its configuration. Historical data does
not migrate with alignment; if needed, the user imports it on the UNS side,
outside Builder. With full alignment or migration authorized, switch every
service to collections without waiting for any data, keep no SQL path, leave
the old deployment and database untouched, and follow
[first-ensure-and-runtime-blockers.md](first-ensure-and-runtime-blockers.md)
for initialization and blocked runtime checks.

After the [first App edit and readback](../SKILL.md#first-app-edit-in-a-full-alignment-or-migration):

1. Map each service's tables, SQL queries, constraints, triggers/defaults,
   transactions, scheduled writes and API response types to its business
   operation. Keep external systems of record outside this conversion unless
   their ownership is in scope.
2. Model documents in `src/data/collections.ts` and list every declaration in
   `collections`. Embed bounded children that change with a parent; keep shared
   entities as references with deliberate snapshot semantics. Do not translate
   every join table into a collection mechanically.
3. Rewrite a complete service/API/client slice using the semantic mapping below.
   Preserve routes, validation, authorization and observable lifecycle outcomes.
   Report an invariant that the target cannot represent rather than replacing
   it with best-effort writes.
4. After callers are converted, remove retired `src/db/**`, SQL-only service
   helpers (`bootstrap`, `db-results`, `seed-utils`), `drizzle.config.ts`,
   `scripts/db-sync-guard.mjs`, `db:*` scripts, Drizzle/`pg` dependencies and
   database env usage. Move valid date/reference seed usage to
   `src/data/seed-utils.ts`. Inspect imports before removal; preserve unrelated
   business logic in customized files. Reconcile old SQL gate removal as part
   of the target's complete gate set. For each retiring SQL test, separate
   SQL-only setup/assertions from the business outcomes it checked. Map those
   outcomes to runnable replacement tests and run them (for example, a normal
   edit recalculates while a package import skips recalculation). Record any
   uncovered behavior and its effect on acceptance. Archived tests supply
   historical reference only.
5. Scan active source, runtime config, tests, dependency files and root
   `AGENTS.md` for old imports and database commands. Historical documentation
   may describe the old architecture; it must not remain active runtime
   guidance, and root `AGENTS.md` is always active guidance. In its
   App-Specific Rules, delete or rewrite only the affected sentences as
   SKILL.md describes; the business rules around them stay.

| SQL behavior to inventory | Cloud equivalent or decision |
| --- | --- |
| PK and returned row `id` | `_id`; map deliberately at API boundaries and in reference fields |
| DB-managed timestamps | `_meta.createdAt` / `updatedAt` in Unix milliseconds; preserve separate business dates where meaningful |
| Nullable columns | Optional storage fields, absence instead of `null`, `$unset` when clearing; normalize old API/form payloads |
| Date / numeric / JSON columns | Storage-supported Zod shapes; ISO/date strings, bounded closed objects; resolve precision or unbounded-shape conflicts explicitly |
| DB defaults / validation | Service defaults and derived API input validation; storage schemas cannot use transforms/defaults |
| Unique / foreign-key / cascade rules | Declared unique indexes plus explicit service/reference/lifecycle checks; no implicit SQL FK or cascade remains |
| SQL joins and aggregates | Document model, supported aggregate/query APIs, `get(ids)` and `data.queryBatch`; avoid per-record request loops |
| List count | Capped `{ count, capped }`, mapped with `toQueryResult`; preserve capped-count UI semantics |
| State transition | Expected state in the update filter; handle no match as conflict |
| Concurrent edit | Form carries `_meta.revision`; pass `expectedRevision`, handle `VERSION_CONFLICT` |
| `db.transaction(async tx => ...)` | Declarative `data.transact` steps with checks/bindings, at most 200; no interactive read-then-decide transaction callback |
| Multi-record write | One atomic call where required; `updateMany`/`deleteMany` and multiple chunks are not globally atomic |
| Sequence generation | Atomic counter update; upsert needs `_id` or all fields of a ready unique index |
| Delete | UNS soft deletion requires App `uns.delete`; preserve archive/cancel business semantics and do not broaden access to pass tests |

Read the target's `AGENTS.md` App Data section and SDK types for exact supported
operators, transaction steps and storage limits. Do not invent SQL-equivalent
isolation, decimal handling, or foreign-key enforcement.

### Local Collections Client / v8

Existing target collections and their records stay in place. The old
`src/lib/data` contains `bootstrap`, `client`, `collection`, `context`,
`define`, `index`, `query`, `schema`, and `transport`. Replace platform
implementations with the selected target's `index.ts`, `query.ts`, and
`changes.ts`; remove the seven retired modules after remapping callers.

- `@/lib/data/define` becomes `@tier0/sdk-v2/data/define`.
- Types such as `WithMeta` and values such as `DataError` from retired modules
  move to the target's `@/lib/data` exports or SDK data exports.
- `src/start.ts` uses the target's abort-signal wrapper. Remove the old
  local/employee context; preserve equivalent service-level user authorization
  before calls that now run as the App.
- Keep collection aliases and existing declaration/record identities. Do not
  copy the template's empty `collections` array over business declarations.
- Reconcile v1 SDK calls, changed data result/error shapes and live subscriptions
  below. A client upgrade is not a data-reset operation.

### SDK Data Client / v9–v11

v9 already uses SDK data at 0.1.0; v10/v11 use 0.2.0. Keep the target's
existing collections and records. Compare against the actual marker ref or known
commit rather than reinstalling every platform file blindly.

Before 0.3.0 (v8–v11), seeds and `insertMany` call `records:insertMany`, which
newer backends no longer serve (404), so a collection can exist without its seed.
The upgraded SDK never reseeds an existing collection; never recreate one to
reseed it. Write missing baseline rows once through the tier0 MCP or an explicit
import, or report them.

Reconcile changed runtime surfaces together: `src/start.ts`,
`src/lib/route-handlers.ts`, `src/lib/data/**`,
`src/routes/api/uns/subscribe.ts`, `src/lib/record-changes.ts`,
visitor/auth/preview-bridge helpers, route error boundary, and the kit's
`Pagination` / `QueryResult`. Take the matching gate manifest and its listed
files, `eslint.config.mjs`, relevant `tests/*.test.ts` and `test:data` wiring.
Preserve customized business behavior when merging these files.

For v9, adapt capped counts, `execution`/`retry` errors, partial-write
`resumeAfter` handling, batched reads and live subscriptions using
[App Data Contract](platform-contract.md#app-data-contract).
For every old SDK, apply [SDK Upgrades](platform-contract.md#sdk-upgrades):
0.3.0 removes methods as well as changing routes. Unsupported Flow/Agent
features remain blockers, never success-shaped stubs.

### Later Cloud Apps / v12–v26

Preserve existing collections and business code. Reconcile the selected target's
SDK spec/lockfile and complete gate set; apps with the dual-package
Stream candidate consolidate to the target's `@tier0/sdk-v2`. Apply
[Unified SDK migration](platform-contract.md#unified-sdk-and-stream-migration)
for removing browser platform calls, retired Controls, request/message semantics
and scope checks. Apply the pre-v27 migration below as one coordinated change.
After the root guidance is in place, reconcile the docs it references.
UI guidance and role-count advisories do not authorize a redesign or role
consolidation.

### Cloud Apps Before v27

Installing the v28 SDK alone breaks pre-v27 imports and can remove implicit
user filtering. Use the selected target's migration sections and bring over
these surfaces together, merging business customizations deliberately:

- Replace `src/lib/visitor.ts`, its tests and `src/lib/auth.ts` with the plain
  header parser (`parseVisitorHeader`). Retire JWT/JWKS and legacy role-header
  fallbacks; remove `dev-signer.ts` after migrating callers. Reconcile
  `vite.config.ts`'s local front door with `TIER0_RUNTIME` session detection.
- Replace `src/start.ts`, `src/lib/data/index.ts` and the matching lint rules.
  `runWithAbortSignal` replaces employee context; `runAsApp` callers move to
  `runDetached` only when work must outlive the request. Audit every service's
  read, write and field restrictions: the platform now sees only the App key.
  Preserve the existing business policy; unresolved user-scope rules block the
  affected slice rather than silently broadening access.
- Reconcile `src/lib/data/changes.ts`, `src/lib/record-changes.ts` and
  `src/routes/api/uns/subscribe.ts`. Add/adapt `src/lib/change-visibility.ts`.
  `canSeeChange` must match service visibility and must not expose restricted
  record IDs; it is synchronous and does not fetch records. Remove old
  `restricted`, collection-level events and `batch.collections` handling.
- Move browser MQTT and Stream calls into authenticated App server routes.
  Remove `getMqttToken`, browser token sources and `@tier0/sdk-v2/runtime`.
  Use the platform-injected key through SDK helpers, never node-proxy header
  workarounds or browser credentials.
- Take the target's locked files and gate-integrity manifest together, with
  the SDK spec/lockfile. Do not regenerate hashes over customized gates.

Scan active App source/config for removed `createVisitorTokenVerifier`,
`visitorReady`, `dev-signer`, `TIER0_JWKS_DIR`, `TIER0_JWKS_URL`,
`runWithRequestContext`, `runWithRequiredEmployeeContext`, `currentDataSubject`,
`X-Tier0-Delegation`, `runAsApp`, `getMqttToken` and `sdk-v2/runtime`.
Historical text can explain them; no active caller or configuration may rely
on them after full alignment.

### v27 to v28

Replace the SDK spec/lockfile with the selected target's. All MQTT
publish/subscribe topics use `appTopic(suffix)`; coordinate external producers
with the live App namespace without changing devices outside the task scope.
Remove per-App platform-policy configuration. App capabilities are fixed,
external collections require App grants, Stream requests require request grants,
and Stream messages follow published manifests.
Refresh root guidance and verify affected server/browser integration separately
from the source build. Preserve a user-pinned older target when requested.

### v28 to v29

Refresh the App's inherited guidance from the selected scaffold. Linking an
external collection or expanding access required confirmation at v29. v30
replaces this with [Builder grant management](platform-contract.md#fixed-app-capabilities-and-external-collections).
The SDK version was unchanged between v28 and v29. Compare the selected source for other inherited
changes before copying its version marker.

## Cross-Version Acceptance

- Merge target dependencies into the App manifest and regenerate its lockfile;
  preserve business dependencies. Do not copy a blank scaffold lockfile over a
  customized dependency graph. Verify an exact install separately from build.
- Preserve request cancellation through `runWithAbortSignal`. Test the App's
  service-level user filtering, write guards and field trimming through HTTP
  and server functions, including denied cases. Detached work keeps explicit
  business authorization; it does not create a different data identity.
- Refresh App record views through `useRecordChanges` with aliases. Cover
  changes, resets, hidden-page close/resume and `canSeeChange` filtering;
  reload through authorized APIs instead of applying event payloads as records.
- In an authorized test environment, exercise state/revision conflicts and
  all-or-nothing behavior, not only happy-path CRUD. Verify unknown write
  outcomes are read back and not blindly resent. Split batches only when the
  domain permits partial completion.
- Preview shares deployed collections. Neither a test nor an upgrade authorizes
  schema reset/recreation, old database deletion, or a production data backfill.
- Run the full build with the matching gate set, then the affected HTTP,
  hydration, persistence and runtime checks. Record unavailable checks as
  pending. Only full alignment writes the target marker; partial repairs keep
  the previous marker even when their own checks pass.

## Cloud Apps At v28–v29 → v30

Upgrade the vendor archive, dependency and lockfile to SDK 0.10.1 together.
The stable release preserves the v28 App-key/visitor/data/change-relay model;
do not rerun a persistence migration for an already aligned App. Refresh SDK
discovery to the nested `skills/tier0-sdk-v2/SKILL.md` entry and reconcile
Builder grant management with the current installed SDK. Preserve existing
grants and disabled policies; verify effective access as the App, not only
as the management caller. SDK installation does not prove Backend rollout.

## Cloud Apps At v30 → v70

Apps at v28–v29 first apply the v30 guidance and grant changes above, then
this section; install only the v70 SDK. Bring these over together:

- SDK (v35, v37, v43, v45, v47, v48, v50, v58): set `@tier0/sdk-v2` to the target's exact npm version
  (`0.22.0`; keep a newer one the App already declares) and reconcile the
  lockfile so its entry resolves from the npm
  registry. Delete old `vendor/tier0-sdk-v2-*.tgz` archives, including the
  v32–v34 `0.10.1-aenv.13` build, and `vendor/` itself when nothing else uses
  it. Check the lockfile entry against
  [latest-template-source.md](latest-template-source.md).
- Employee-only visitors (v32): delete `src/lib/webhooks.ts` and take the
  target's locked `src/start.ts`, `src/lib/auth.ts`, `src/lib/visitor.test.ts`
  and `scripts/gate-integrity.json`. A machine identity is 401 on every path.
  When the App declared webhook paths or `[[webhooks]]`, remove them and tell
  the user in the report that machine visitors are rejected from v32 and those
  webhooks no longer work; do not keep or emulate an inbound machine path.
- Roles (v33): take the target's `src/lib/permissions.test.mjs` and
  `tests/role-contract.test.mjs`, then migrate `roles.json` as in
  [Platform Role Registration](platform-contract.md#platform-role-registration).
- Request origin (v34): copy `server-url.mjs` and `tests/server-url.test.mjs`,
  merge the `requestBaseUrl(...)` call into a customized `server.mjs`, set
  `artifact.toml` `include = ["dist", "server.mjs", "server-url.mjs"]`, and add
  the `test:server` script to `postbuild` and `test`.
- Shell (v35): `src/components/Shell.tsx` hides the sidebar role line when no
  role is assigned; merge it into a customized shell.
- Change-visibility test (v36): the scaffold no longer tests `canSeeChange`.
  If `tests/record-changes.test.ts` still has the "lets every change through
  until the App defines its rules" case and the App has its own rule, delete
  that case or make it test the App's rule.
- API failures (v37): take the target's `src/lib/hooks-contracts.test.mjs`
  and `docs/ui-rules.md`. In `src/lib/utils.ts`, remove the `sendPreviewError`
  import and the 5xx `sendPreviewError(..., "network")` branch of
  `requestJson()` and keep the App's other edits to that file. Pages whose
  data loads relied on that blocking preview card must show the failure in the
  affected `AsyncView` or form.
- Gates (v38): take the target's `scripts/post-build-verify.mjs`,
  `scripts/gate-integrity.mjs`, `scripts/route-nesting.mjs`,
  `src/lib/route-nesting-contracts.test.mjs` and `scripts/gate-integrity.json`
  together with the other locked files that manifest pins. The App build no
  longer runs `src/lib/template-state.test.mjs`; replace an adapted copy with
  the target's file and do not add the scaffold-CI `test:template` script to
  the App.
- Default error component (v39): in `src/router.tsx`, import
  `RouteErrorBoundary` from `@/components/ui` and pass it as
  `defaultErrorComponent` to `createTanStackRouter`, keeping the App's other
  router options. Copy `tests/route-error-default.test.ts`, add it to the
  `test:components` script, and take the target's `docs/ui-rules.md`. Existing
  route `errorComponent`s stay; new pages need none.
- Workspace LLM (v40): add the target's `ai`, `@ai-sdk/react` and
  `@ai-sdk/openai-compatible` specs, reconcile the lockfile, add `"@ai-sdk/react"`
  and `"ai"` to `optimizeDeps.include` in `vite.config.ts`, and copy
  `src/services/ai/provider.ts` and `tests/credential-guidance.test.mjs`
  (`test:guidance` runs it in postbuild; it reads the provider and the AI
  guidance in `AGENTS.md` and `docs/platform-integration.md`). An App that needs
  AI also copies `src/services/ai/chat.ts`, `src/routes/api/ai/chat.ts`,
  `src/components/ai/` and `tests/ai-chat.test.ts` with the `test:ai` script,
  then replaces the example tools with its own. An App that does not need AI
  skips those files and the script but keeps the dependencies and the provider.
  Do not add `TIER0_LLM_*` to `.env.example`. If the App calls an LLM with its
  own key, base URL or provider package, move those calls to `tier0Model()`,
  remove the key and tell the user in the report; the new test fails on them.
- Shell and component kit (v40, scaffold PR #146): take the target's locked
  `src/lib/navigation-contracts.test.mjs`, `src/lib/app-chrome.test.mjs` and
  `scripts/gate-integrity.json`. The navigation test now checks the App's
  `src/components/Shell.tsx`, so take the target's `Shell.tsx`,
  `shell-modules.ts`, the new `nav-icons.ts` and the `src/lib/app-chrome.ts` UI
  copy, then merge the App's own edits back. `defineNavigationModules` now
  requires an `icon` on every group and leaf: import one from `lucide-react` or
  name one from `NAV_ICON_LIBRARY`. Take the shipped primitives the v39 → v40
  diff changes (`src/components/**`, `src/lib/component-kit/`,
  `src/lib/interaction.ts`, `src/styles/globals.css`), merging where the App
  edited them, and add `tests/{sort-display,scope-tabs,nav-icons,popover-aria}.test.tsx`
  to `test:components`. Take the `.tanstack` and preview-output ignore entries
  in `.gitignore`, `tsconfig.json` and `eslint.config.mjs`.
- Model aliases (v41): take the target's `src/services/ai/provider.ts`,
  `tests/credential-guidance.test.mjs` and `tests/ai-chat.test.ts` (when the App
  has it). Only `tier0Model()` (`default`) and `tier0Model("fast")` exist; move
  any other alias the App passes to one of them (`fast` only for high-volume
  simple calls such as classify, extract, summarize) and say so in the report.
- Quiet load failures (v42): take the target's
  `src/components/data/async-view.tsx`, `isTransientFailure()` in
  `src/lib/utils.ts`, the `loadError`, `loadErrorTransient`, `errorDetails` and
  `retry` copy in `src/lib/app-chrome.ts`, the `AsyncView` failure cases of
  `tests/component-kit.test.ts` and `docs/ui-rules.md`, merging where the App
  edited them.
- Platform avatar (v43): take the target's `src/components/kit/ui/avatar.tsx`,
  `avatarUrl` in `src/lib/users.ts`, `src/services/user-display.ts`, the user
  block in `src/components/Shell.tsx`, `tests/user-display.test.ts` and the
  `Avatar` case of `tests/component-kit.test.ts`, merging where the App edited
  them. `Avatar` no longer takes `color` or a numeric `size` (only `xs`–`lg`)
  and shows no initial; update App callers that passed them.
- Visitor sync (v44): take the target's `src/lib/use-visitor.ts`, `requestJson`
  in `src/lib/utils.ts` and `src/lib/record-changes.ts` together, and
  `tests/visitor-sync.test.tsx` with its `test:components` entry.
  `useVisitor()` returns `{ visitor }`: `isLoading` and `error` are gone and
  `visitor` is `null` (not `undefined`) outside the layouts; delete App code
  that waited on `isLoading` or showed `error`. `src/routes/__root.tsx` must
  call `useVisitorSync()` in its component, including a customized root;
  without it `reloadVisitor()` does nothing and the page keeps the roles it
  loaded with. Take the role-line change in `src/components/Shell.tsx`
  (scaffold PR #154) the same way.
- Platform language (v45, scaffold PR #163): take the target's locale block of
  `src/lib/app-chrome.ts` (`APP_SUPPORTED_LOCALES`, `APP_DEFAULT_LOCALE`,
  `APP_FOLLOW_PLATFORM_LANGUAGE`, removed again in v67, `resolveAppLocale`, `defineCopy`,
  `CopyMessage`, `UI_COPY`), the new `src/lib/locale.tsx`,
  `tests/locale.test.tsx` with its `test:components` entry, the
  `LocaleProvider` in `src/routes/__root.tsx` (also in a customized root), the
  shared primitives that now read `useUiText()` / `UiText` (`Shell.tsx`,
  `AsyncView`, `FormDialog`, `ConfirmDialog`, `OfflineBanner`, the Monitor,
  Review and Station layouts), `tests/component-kit.test.ts`, and the locked
  `scripts/ui-advisories.mjs` with `scripts/gate-integrity.json`, merging where
  the App edited them. `APP_LOCALE` and `uiText()` are gone: fix each
  `npm run typecheck` error by setting `APP_DEFAULT_LOCALE` to the old
  `APP_LOCALE` value and calling `useUiText()` instead of `uiText()`.
  Following the platform language is on, so the shared primitives switch
  language while hard-coded page text does not. Move every visible page string
  into `defineCopy` tables written in every supported locale, as the target's
  `docs/ui-rules.md` ("Product copy and language") describes. Then check that
  no page keeps a hard-coded visible string, and view the App once with the
  platform in Chinese and once in English: no page may mix languages.
- Platform query indexes (v46, scaffold PR #168): `indexes` in
  `src/data/collections.ts` declares only unique business keys and TTL; the
  platform creates, rebuilds and drops query indexes from the App's real
  filters, sorts and `$lookup` joins. The App's existing plain `{ path }` and
  `kind: "gin"` entries may be deleted from the declaration or kept: a kept one
  is accepted as a hint and `indexStatus` reports it `managedBy: "platform"`
  and `ready`. Add no new ones, and none for a `$lookup` `foreignField`. A
  `$lookup` into a large collection whose join index is still queued or
  building answers `INDEX_PREPARING` (503, nothing ran, `retry.afterMs` about
  30 s); the data layer does not wait that long and `withErrors` answers 503
  with `Retry-After`, so let the user retry shortly instead of changing
  `indexes`, replacing the join or adding an App retry loop. When a query is
  slow, read the collection's `slowShapes` in `/uns/app/context` and change the
  query code (`advice.code` `notIndexable` means rewrite the query) instead of
  adding indexes. Combine a `$contains` filter with an equality or range
  condition on another field. The workspace holds at most 500 indexes in total
  with no per-collection or per-App limit: `APP_QUOTA_EXCEEDED` no longer
  reports `indexes`, and `INDEX_QUOTA_EXCEEDED` means unique and TTL indexes
  alone fill the workspace. From v47 (SDK 0.19.0) the SDK itself also checks
  only unique and TTL declarations at startup and no longer refuses more than
  16 declarations per collection; v47 changes no App source beyond the SDK
  dependency and lockfile.
- Platform text size (v48, scaffold PR #170): take the target's
  `src/lib/platform-text-size.ts`, mount `<PlatformTextSizeSync />` once in
  `src/routes/__root.tsx` (also in a customized root), and take
  `tests/platform-text-size.test.tsx` with its `test:components` entry, the
  `--tier0-platform-text-offset` changes in `src/styles/globals.css` and the
  kit files the v47 → v48 diff changes (`src/components/kit/meta/{list-filter-bar,mobile-card,sort-popover}.tsx`,
  `src/components/kit/ui/collapse-section.tsx`, `src/components/toaster.tsx`),
  merging where the App edited them. Adapt the App's own typography tokens and
  custom font sizes, including mobile variants, as the target's
  `docs/platform-integration.md` ("Platform text size") describes, and verify
  S, L and M there with an open form and a dialog. Take the target's
  `tests/locale.test.tsx` (scaffold PR #172): the older copy fails once the
  App's `APP_DEFAULT_LOCALE` is not `en`.
- Lean collections (v49, scaffold PR #173): guidance only (`AGENTS.md` "App
  Data", `docs/app-data.md` and the `src/data/collections.ts` header comment);
  no locked file changes. Apply it to the collections and `indexes` the
  alignment adds or changes.
- External collections by alias (v50, scaffold PR #175): take the target's
  locked `src/lib/data/changes.ts` with `scripts/gate-integrity.json` and the
  new cases in `tests/data-layer.test.ts` and `tests/record-changes.test.ts`,
  merging where the App edited them. Give each granted external collection a
  stable `alias` in the App data policy grant, replace
  `data.collection({ collectionId })` calls and hard-coded collection IDs with
  `data.collection({ alias, schema? })` (`data.resolveCollectionId({ alias })`
  for `sample*` calls), keep such collections out of
  `src/data/collections.ts`, and show a "data source not bound" state on
  `EXTERNAL_COLLECTION_UNBOUND`, as the target's `docs/app-data.md`
  ("External authorized collections") describes.
- Security update (v51, scaffold PR #176): take the target's
  `@tanstack/react-router`, `@tanstack/react-start` and `zod` ranges and
  reconcile the lockfile so it resolves the patched releases (seroval 1.8.2
  among them), then take `src/components/kit/ui/file-utils.ts` and its
  `tests/component-kit.test.ts` cases, merging where the App edited them.
- Preview source locations (v52, scaffold PR #177): take these together,
  merging where the App edited them: `scripts/source-locations.mjs`; its
  import and the
  `sourceLocations()` line before `tanstackStart()` in `vite.config.ts`;
  `magic-string` in `devDependencies` with its lockfile root entry;
  `src/lib/source-location.ts` and the `{...sourceProps(rest)}` forwarding in
  `src/components/Shell.tsx` and in the 16 shipped components whose props do
  not reach the DOM (`PageContainer`, `PageHeader`, `StatCard`, `EmptyState`,
  `RiskBanner`, `Select`, `Switch`, `Segmented`, `RadioGroup`, `Avatar`,
  `Badge`, `Empty`, `Spin`, `Tabs`, `Pagination`, `Tooltip`);
  `scripts/source-location-build-check.mjs` and its step in
  `scripts/post-build-verify.mjs`; `tests/source-forwarding.test.tsx` in
  `test:components`, `tests/source-locations.test.mjs` and
  `tests/source-locations-dev.test.mjs` with the new `test:source` script run
  by `test`; and the locked `scripts/gate-integrity.mjs` with
  `scripts/gate-integrity.json` (47 files). `vite.config.ts` imports the plugin
  and the plugin imports `magic-string`: with only the `vite.config.ts` change
  the dev server, and so the Preview, cannot load its config (nor can
  `vite build`). Keep `{...sourceProps(rest)}` on the root element of any of
  those components the App changes, and never write, read or style on
  `data-tier0-src`.
- Deployment dependencies (v53, scaffold PR #178): remove
  `@tanstack/router-plugin` from `devDependencies` (`tanstackStart()` brings
  its own) and reconcile the lockfile so `@tanstack/router-core` and
  `@tanstack/history` are top-level production entries at the versions
  `@tanstack/react-router` and `@tanstack/react-start` pin, as in the target
  lockfile. With the v51 ranges and the plugin still listed, both stay
  dev-only, `npm prune --omit=dev` removes them and the deployed server exits
  with `ERR_MODULE_NOT_FOUND` before `/api/health` answers; verify with
  `npm ci && npm run build && npm prune --omit=dev`, then `node server.mjs`
  and `/api/health`.
- On-demand SDK upgrades (v54, scaffold PR #179): guidance only (`AGENTS.md`
  and `docs/platform-integration.md`, "Tier0 SDK"); no source changes. Take
  them with the docs refresh below; the version this alignment writes follows
  [SDK Upgrades](platform-contract.md#sdk-upgrades).
- Print and attachments (v55, scaffold PR #180): take the target's new
  `src/components/kit/ui/print-sheet.tsx` (imported by path, not re-exported
  from a kit barrel), `src/components/kit/meta/print-dialog.tsx` (now loading
  `PrintSheet` lazily), `src/lib/component-kit/qrcode.d.ts`
  and `tests/print-sheet.test.tsx` with its `test:components` entry, merging
  where the App edited them. Then move the App's own print and attachment
  code onto them as
  [App Identity And Design Contract](platform-contract.md#app-identity-and-design-contract)
  describes, keeping its records, fields, QR values and management actions:
  a hand-written print view (a `window.print()` caller with its own print CSS
  or print-only markup; without `@page { size: A4; margin: 12mm }` the browser
  prints on its default paper, such as Letter) becomes `PrintSheet`, or
  `PrintDialog` where the App prints by template, and its print CSS goes; a
  hand-written attachment list becomes `AttachmentUpload readOnly` over one
  App file route.
- Component library (v56, scaffold PR #181; v65, scaffold PR #191): take the
  shipped components, layouts, styles and assets the target changes, `APP_THEME`
  and the new `UI_COPY` keys in `src/lib/app-chrome.ts`, `react-dnd` and
  `react-dnd-touch-backend` with their lockfile entries, and
  `tests/chat-kit.test.ts` with its `test:components` entry, merging where the
  App edited them.
- Deploy build (v57, scaffold PR #183): add the `build:deploy` script, set the
  `artifact.toml` production build to
  `npm ci && npm run build:deploy && npm prune --omit=dev` and take
  `tests/artifact-contract.test.mjs`. The deploy build then skips the postbuild
  gates, so run the full `npm run build` before publishing.
- Local development (v58, scaffold PR #182, as kept by v60, scaffold PR #185):
  take `@tanstack/router-core` and `@tanstack/history` as direct dependencies
  at the target's versions, the local `.env` loading in `vite.config.ts`,
  `.env.example` and `.gitignore`.
- Template preview user (v59, scaffold PR #184): take
  `src/services/user-display.ts`, `tests/user-display.test.ts` and the
  user-block change in `src/routes/{_app,monitor,review,station}.tsx`, merging
  where the App edited them.
- Navigation labels (v61, scaffold PR #187): guidance only; render the App's
  navigation labels through `defineCopy` as the target's `docs/ui-rules.md`
  ("Page copy and navigation") describes.
- Base path and request origin (v62, v63, v64; scaffold PRs #188, #189, #190):
  take `server-url.mjs`, `tests/server-url.test.mjs`, the new
  `src/lib/base-path.ts` with `tests/base-path.test.ts` (`test:server` now runs
  through `tsx`), `apiUrl()` in `src/lib/utils.ts`, `src/router.tsx`, the
  base-path lines of `vite.config.ts`, and the locked `src/start.ts` with
  `scripts/gate-integrity.json`; merge the target's `server.mjs` changes into a
  customized one. Without v63 a crafted request URL bypasses the CSRF guard.
- Role confirmation (v66, v68, v69; scaffold PRs #192, #194, #195): guidance
  only (`docs/role-registration.md`).
- App languages (v67, scaffold PR #193): settle the languages first as
  [App Identity And Design Contract](platform-contract.md#app-identity-and-design-contract)
  describes, then change these together, merging where the App edited them:
  - `artifact.toml` `[i18n]` with those `supportedLocales` and `defaultLocale`;
  - `#app-language`: the `imports` entry in `package.json`, the locked
    `scripts/app-language.mjs` and `scripts/app-language-node.mjs`,
    `src/lib/app-language.d.ts`, and `appLanguage()` in `vite.config.ts` (and
    `gallery/vite.config.ts` when present);
  - the target's language block of `src/lib/app-chrome.ts`, which reads
    `#app-language`; delete `APP_FOLLOW_PLATFORM_LANGUAGE` and its uses;
  - every `defineCopy` table, the App's own included: rename the `en` column
    to `"en-US"` (every tag becomes language-REGION) and add a column for each
    other declared language;
  - `roles.json`: per role `default_locale` (the App's `defaultLocale`; a
    historical workspace role keeps `""`), `role_name_i18n` with a name in
    every declared language, starting from the old `name` in its language, and
    `role_description_i18n` likewise when the role has a description; delete
    `name` and `description`;
  - `src/lib/role-metadata.ts` keeps only `defaultRoute`, `ROLE_LABELS` leaves
    `src/lib/permissions.ts`, and take `src/components/Shell.tsx`,
    `src/components/layouts/task-layout.tsx` and `src/routes/api/manifest.ts`;
  - `src/lib/permissions.test.mjs`, `src/lib/app-chrome.test.mjs`,
    `tests/locale.test.tsx`, `tests/role-contract.test.mjs`, the locked
    `src/lib/locale-contracts.test.mjs` with its step in
    `scripts/post-build-verify.mjs`, and `scripts/gate-integrity.mjs` with
    `scripts/gate-integrity.json`.
  Never add `[i18n]` alone. The App code ignores it, but the platform then
  treats the App as declared and on the next publish or export rewrites
  `roles.json` with `role_name_i18n` and no `name`, so the old
  `permissions.test.mjs` fails `npm run build` from then on. Once `[i18n]`
  exists, copy it as `app_language` into every `sync_business_roles` call and
  send each role's name in every declared language. Verify with
  `npm run build`, which lists every incomplete copy table and role, then view
  the App in each declared language: no page may mix languages.
- App name per language (v70): take `#app-name` (its `imports` entry in
  `package.json`, `scripts/app-name.mjs`, `scripts/app-name-node.mjs`,
  `src/lib/app-name.d.ts`, and `appName()` in `vite.config.ts` and
  `gallery/vite.config.ts` when present), `appNameFor` / `useAppName()` in
  `src/lib/app-chrome.ts`, the tab-title switch in `src/lib/locale.tsx`, the
  `appNameFor(APP_DEFAULT_LOCALE)` title in `src/routes/__root.tsx`, the
  layouts that default to it (`Shell.tsx`, `workspace-header.tsx`,
  `task-layout.tsx`, `MonitorLayout.tsx`), `src/lib/app-chrome.test.mjs` with
  `scripts/gate-integrity.json`, and `tests/locale.test.tsx`, merging where the
  App edited them. Remove any hard-coded App name from the App's own pages,
  keep `APP_NAME` as the default-language name, and set the name in every
  declared language with `update_app_info` `name_i18n`.
- Use the root guidance installed at the start (v40 adds "AI Features", v41 the aliases, v43
  `avatarUrl`, v44 the visitor reload, v45 "App Identity and Product Copy",
  v46 the unique/TTL-only `indexes` rule in "App Data", v49 the lean
  collection rules, v50 external aliases, v52 the source-locations plugin,
  v54 on-demand SDK upgrades, v55 printing and attachments, v58 local git
  development, v61 navigation labels, v65 the component library rules, v67
  `[i18n]` and role names per language, v70 the App name per language).
  Refresh
  `docs/app-data.md`,
  `docs/platform-integration.md`, `docs/role-registration.md`, and from v40
  `docs/operator-ux.md`, `docs/ui-rules.md`, `docs/component-kit.md` and
  `DESIGN.md` as the entrypoint describes, then write the v70 marker only after
  full verification.
