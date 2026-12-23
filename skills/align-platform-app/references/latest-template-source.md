# Inspect the Target Scaffold

## Canonical Repository

`https://github.com/FREEZONEX/Tier0-App-Scaffold.git`, branch `main`
(Tier0 cloud; the cloud branch merged into it in scaffold PR #162).
Inspected on 2026-12-23 at `18d1e8b426b5413f0216ebd191a5d9ad2ce387b4`
(scaffold PR #197). Its `package.json.tier0Scaffold` is
`{ "version": 70, "ref": "185077d" }`. Since v30 (`5d1fc93`), v32 accepts
only employee visitors and removes `src/lib/webhooks.ts`, v33 requires a
non-empty `name` for every `roles.json` role, v34 adds `server-url.mjs` for
the forwarded request origin, v35 installs the SDK from npm and deletes
`vendor/`, v36 drops the scaffold test of the default `canSeeChange` rule,
whose tests belong to the App, v37 moves to SDK 0.12.2 and keeps handled
API failures inside the App: `requestJson()` no longer sends a 5xx to the
Builder preview as a blocking error (scaffold PR #141), v38 runs
`src/lib/template-state.test.mjs` only in scaffold CI, not in the App build,
and exempts API-only route subtrees from the index-route rule, v39 sets
`RouteErrorBoundary` as the router's `defaultErrorComponent`, so new pages need
no `errorComponent` of their own, and v40 adds the workspace LLM: the `ai`,
`@ai-sdk/react` and `@ai-sdk/openai-compatible` dependencies, `tier0Model()` in
`src/services/ai/provider.ts`, an example chat that nothing mounts
(`src/services/ai/chat.ts`, `POST /api/ai/chat`, `ChatPanel`) and a guidance
test that keeps LLM keys out of App code (scaffold PR #148). v40 also carries
the Shell navigation icons and component-kit polish of scaffold PR #146, which
merged after v39 without its own stamp. v41 adds the model alias `fast` next
to `default`: `tier0Model(alias: Tier0ModelAlias = "default")` accepts only
those two and throws on any other name, and the guidance test rejects other
literal aliases (scaffold PR #150). v42 quiets `AsyncView` load failures:
one compact line with Retry inside the failed area, the technical message
behind "Details", and the transient copy chosen by platform error code through
`isTransientFailure()` in `src/lib/utils.ts` (scaffold PR #152). v43 moves to
SDK 0.15.0 and shows the member `avatarUrl` in the Shell user block through the
kit `Avatar`, a 32px circle that also shows when the sidebar is collapsed;
`Avatar` falls back to a white User icon on a dark circle when the URL is empty
or the image fails to load, never an initial (scaffold PR #153). v44 makes
`useVisitor()` read the `user` in route context, the object the Shell shows,
and return only `{ visitor }`; `useVisitorSync()` in `src/routes/__root.tsx`
reloads it (`reloadVisitor()`) when `requestJson` gets a 401/403 on a write,
when the `useRecordChanges` stream reconnects and on the runtime's `resumed`,
so the role line and every gate follow the server's current roles (scaffold
PR #155). v44 also carries scaffold PR #154, merged after v43 without its own
stamp: the Shell hides the role line when no role names are present. v45
moves to SDK 0.18.0 and makes the App follow the platform language:
`APP_LOCALE` in `src/lib/app-chrome.ts` becomes `APP_SUPPORTED_LOCALES`,
`APP_DEFAULT_LOCALE` and `APP_FOLLOW_PLATFORM_LANGUAGE`; `uiText()` becomes
`useUiText()` / `UiText` in the new `src/lib/locale.tsx`, whose
`LocaleProvider` in `src/routes/__root.tsx` maps the platform language; page
copy comes from `defineCopy` tables read with `useCopy` (scaffold `AGENTS.md`,
"App Identity and Product Copy", and `docs/ui-rules.md`, "Product copy and
language"; scaffold PR #163). v46 keeps SDK 0.18.0 and hands query indexes to
the platform: `indexes` in `src/data/collections.ts` declares only unique
business keys and TTL, and the platform creates, rebuilds and drops query
indexes from the App's real filters, sorts and `$lookup` joins. A plain
`{ path }` or `kind: "gin"` entry is still accepted as a hint (`indexStatus`
reports it `managedBy: "platform"` and `ready`, unique and TTL entries
`managedBy: "app"`); a workspace holds at most 500 indexes in total, with no
per-collection or per-App index limit. `/uns/app/context` lists per collection
the platform's query indexes (`autoIndexes`) and up to 5 slow query shapes
(`slowShapes`); a `$lookup` into a large collection whose join index is still
being built answers `INDEX_PREPARING` (503 with `Retry-After`); `$contains`
goes with an equality or range condition on another field (scaffold
`AGENTS.md`, "App Data", and `docs/app-data.md`; scaffold PR #168). v47 moves to SDK 0.19.0 and changes no
App source: the SDK's index readiness checks only unique and TTL
declarations, it no longer caps declarations at 16 per collection, and it
reports `INDEX_PREPARING` as a retryable platform state (scaffold PR #169).
v48 moves to SDK 0.20.0 and follows the platform text size:
`<PlatformTextSizeSync />` (`src/lib/platform-text-size.ts`) in
`src/routes/__root.tsx` sets `data-platform-text-size` from
`getPlatformTextSize()` / `onPlatformTextSize()`, and `src/styles/globals.css`
adds `--tier0-platform-text-offset` (S `-2px`, L `2px`) to the text tokens, the
Tailwind `--text-*` sizes and the control text; kit literals become
`calc(<size> + var(--tier0-platform-text-offset))` (scaffold
`docs/platform-integration.md`, "Platform text size"; scaffold PR #170). v48
also carries scaffold PR #172, merged without its own stamp:
`tests/locale.test.tsx` accepts any supported `APP_DEFAULT_LOCALE`. v49 keeps
collections and indexes lean: `indexes` is omitted by default, every index
counts against the workspace's 500-index quota (a unique key 1, a
business-field TTL 2, archived collections keep theirs, App declarations evict
platform query indexes), and bounded child items, history and static lookups
stay in the parent document or in code (scaffold `AGENTS.md`, "App Data", and
`docs/app-data.md`; scaffold PR #173). v50 moves to SDK 0.21.0 and reaches
external authorized collections by the grant's `alias`: never declared in
`src/data/collections.ts` and never by a hard-coded `collectionId`, but through
`data.collection({ alias, schema? })`, or `data.resolveCollectionId({ alias })`
for `sample*` calls; an unbound alias throws `EXTERNAL_COLLECTION_UNBOUND`
(503), and `src/lib/data/changes.ts` streams bound readable external
collections too (scaffold `docs/app-data.md`, "External authorized
collections"; scaffold PR #175). v51 is a security update:
`@tanstack/react-router` `^1.170.46`, `@tanstack/react-start` `^1.169.7` and
`zod` `^4.6.7` (seroval locked at 1.8.2), and
`src/components/kit/ui/file-utils.ts` refuses unsafe file URLs
(`isSafeFileUrl`) and serves scriptable `data:` types as
`application/octet-stream` (scaffold PR #176). v52 keeps SDK 0.21.0 and tags
App JSX for Preview element picking: the `vite dev`-only plugin
`scripts/source-locations.mjs`, registered in `vite.config.ts` before
`tanstackStart()` and built on the new `magic-string` devDependency, writes
`data-tier0-src="<path>:<line>:<column>"` on every JSX element of App code
(shipped components and `src/routes/__root.tsx`
excluded); 16 shipped components and the Shell pass
their caller's location to the DOM with `sourceProps()` from
`src/lib/source-location.ts`, and `scripts/source-location-build-check.mjs` in
`post-build-verify` fails a build that carries one (scaffold `AGENTS.md`;
scaffold PR #177). v53 drops the unused `@tanstack/router-plugin`
devDependency: it pinned older `@tanstack/router-core` and `@tanstack/history`
copies at the top level of the lockfile as dev-only, `npm prune --omit=dev`
removed them, and the deployed server exited with `ERR_MODULE_NOT_FOUND`
before `/api/health` answered; the lockfile now hoists the versions
`@tanstack/react-router` / `@tanstack/react-start` pin as production entries
(scaffold PR #178). v54 changes guidance only: `AGENTS.md` and
`docs/platform-integration.md` ("Tier0 SDK") keep `0.21.0` as the default
and let Builder upgrade `@tier0/sdk-v2` to a newer compatible release when a
feature, fix or alignment needs it, without a full scaffold alignment first,
unless the user asks to keep a version (scaffold PR #179). v55 keeps SDK
0.21.0 and adds `PrintSheet` (`src/components/kit/ui/print-sheet.tsx`,
imported by path and kept out of the kit barrels so `qrcode` stays out of
other pages' bundles): the
print rules that lived inside `PrintDialog` (A4, 12 mm margins, one page per
record, nothing of the surrounding page) and its `LABEL` / `CARD` layouts,
with no print-template service; `PrintDialog` loads it lazily and renders
through it, and QR
codes are drawn while rendering from `qrcode`'s synchronous `create()`.
`AGENTS.md`, `docs/component-kit.md` (打印与附件) and
`docs/platform-integration.md` (Attachments) make it the only way to print
and make `AttachmentUpload readOnly`, fed by one App file route that checks
the App role, the way to show attachments; `tests/print-sheet.test.tsx` runs
in `test:components` (uns-swe#1023; scaffold PR #180). v56 (scaffold PR
#181) and v65 (scaffold PR #191) extend the component library: the chat kit,
SVG canvas and visualization components, adaptive shell and task layouts,
`APP_THEME` and new `UI_COPY` keys in `src/lib/app-chrome.ts`, the
`react-dnd` / `react-dnd-touch-backend` dependencies, `tests/chat-kit.test.ts`
in `test:components`, and rewritten `DESIGN.md`, `docs/component-kit.md`,
`docs/ui-rules.md` and `docs/operator-ux.md`. v57 deploys with
`npm run build:deploy` (`vite build` only) in `artifact.toml`; the postbuild
gates run only in the Builder's `npm run build` (scaffold PR #183). v58
(scaffold PR #182) moves to SDK 0.22.0, makes `@tanstack/router-core` and
`@tanstack/history` direct dependencies, loads `.env` / `.env.local` in a
local `vite dev` outside a platform session and documents local git
development with a Tier0 MCP key; v60 (scaffold PR #185) removes its App
Streams and table-face additions again and keeps the rest. v59 shows "Demo
User" in template previews (`src/services/user-display.ts`, scaffold PR
#184). v61 renders navigation labels in the current App locale (guidance
only, scaffold PR #187). v62 makes prebuilt artifacts path-relocatable:
`src/lib/base-path.ts` behind `apiUrl()`, `src/router.tsx` and the locked
`src/start.ts`, an internal HTTP origin in `server-url.mjs` / `server.mjs`,
and `tests/base-path.test.ts` in `test:server` (scaffold PR #188); v63 anchors
each request URL to the base origin so the CSRF guard cannot be bypassed
(scaffold PR #189), and v64 removes the injected base-path script once it has
run, avoiding React hydration error #418 (scaffold PR #190). v66, v68 and v69
change only `docs/role-registration.md`: renames, unbinds from a live App and
description changes wait for Builder confirmation, and a cancelled plan is
synced again only when the user asks (scaffold PRs #192, #194, #195). v67
declares the App languages once in `artifact.toml` `[i18n]`
(`supportedLocales`, `defaultLocale`, language-REGION tags such as `en-US`),
read at build time through `#app-language` (the locked
`scripts/app-language.mjs` as a Vite plugin, `scripts/app-language-node.mjs`
under Node). `APP_SUPPORTED_LOCALES` / `APP_DEFAULT_LOCALE` become constants
read from it, `APP_FOLLOW_PLATFORM_LANGUAGE` is removed (the App always
follows the platform language), every copy table uses `"en-US"`, and
`defineCopy` with the locked `src/lib/locale-contracts.test.mjs` requires a
column for each declared language. `roles.json` entries carry
`default_locale` and `role_name_i18n` (optional `role_description_i18n`)
instead of `name`, `ROLE_METADATA` keeps only `defaultRoute` and
`ROLE_LABELS` goes (scaffold PR #193). v70 shows the platform's App name in
the current language: `#app-name` (`scripts/app-name.mjs` as a Vite plugin,
`scripts/app-name-node.mjs` under Node) reads `name_i18n` / `name` from the
`meta.json` the platform writes into the package on publish and export, and
`appNameFor` / `useAppName()` in `src/lib/app-chrome.ts` pick
`name_i18n[current locale]`, then `name_i18n[defaultLocale]`, then `name`,
then `APP_NAME` for the Shell, layout titles and browser tab. The App's Git
has no `meta.json`, so Builder Preview and local runs show `APP_NAME`, the
default-language name; renames go through `update_app_info` `name_i18n`
(scaffold PR #197).
v31 was an intermediate stamp inside the v32 change and never landed
separately.

The dependency is `"@tier0/sdk-v2": "0.22.0"` (since v58), an
exact npm release. Like 0.11.0 and the local `0.10.1-aenv.13` archive of
v32–v34, it accepts only employee visitors. Install it with npm from that spec
and reconcile the lockfile: `resolved`
`https://registry.npmjs.org/@tier0/sdk-v2/-/sdk-v2-0.22.0.tgz`, integrity
`sha512-kpCtJkwtY+t09IXz6YDJTvovzIBzz+ceMGYXLKkJtFaDhMCWfYnSpVmspgeh5Afr9iRciUWbqU45T7XGfHqTJw==`.
It keeps SDK 0.10.1's Backend contract
`07ef8cd30a5465a98c8e6ee0892d02360aee8761` and updates the Source/Stream
public schema to Backend `0edf6335c76dfd442a071ee706be3a523c8ecbfb`; Stream
request contracts may omit both `sideEffect` and `idempotency`. 0.13.0–0.15.0
add overlays synchronized from committed Backend `baee1fa`, `8bab074`,
`1db8a2471` (128 declared collections) and `4cfe83c11` (member `avatarUrl`);
0.16.0 syncs Backend `a7af6aaa63` (aggregation `$in`, per-row `$lookup`) and
drops fixed read count caps with `02e63badee`, 0.17.0 adds the `$last`,
`$stdDevPop` and `$stdDevSamp` accumulators, and 0.18.0 adds
`getPlatformLanguage()` / `onPlatformLanguage()` to
`@tier0/sdk-v2/page-runtime`, sent by front-door page runtime 2.2.0 and later.
0.19.0 checks only unique and TTL declarations in `assertIndexesReady` /
`requireIndexesReady`, tolerates `indexStatus[].managedBy`, drops the
16-per-collection declaration cap and adds the retryable `INDEX_PREPARING`
(Tier0-sdk-v2#112); it also splits the bundled Stream Skill into
`tier0-sdk-v2-stream-management` and `tier0-sdk-v2-stream-interactions` and adds
`createDataClient({ onRequest })` diagnostics and `recordExplain`
`op: "aggregate"` (Backend `b9553f824f`). 0.20.0 adds `getPlatformTextSize()` /
`onPlatformTextSize()` to `@tier0/sdk-v2/page-runtime`, sent by front-door page
runtime 2.3.0 and later. 0.21.0 adds external `{ alias, schema? }` collection
references resolved from `/uns/app/context` across `collection()`,
`aggregate`, `queryBatch`, `transact` and `createChangeRelay`
(`includeExternal`), `data.resolveCollectionId()` and
`EXTERNAL_COLLECTION_UNBOUND`. 0.22.0 adds draft and published table faces
selected by the App key (Backend `af1c83078` or later), `access: 'read'`
declarations, per-alias ensure statuses, `TIER0_RUNTIME` ahead of `NODE_ENV`,
and the `streams.requests.use({ stream, entry })` selector.
Features that need a newer Backend are refused by older servers without a
fallback.
Source compatibility is not evidence of deployment or live authorization.

The v40 AI dependencies are caret ranges: `"ai": "^7.0.173"`,
`"@ai-sdk/react": "^4.0.177"` and `"@ai-sdk/openai-compatible": "^3.0.92"`.
Copy those specs and reconcile the lockfile like any other dependency.

The repository commit is the inspected tree; the marker's `ref` is the content
commit stamped by the maintainer. After full App alignment passes, copy the
marker verbatim, not the merge SHA or a Skill version. This snapshot is not a
permanent pin: recheck the remote for a latest-scaffold request; a user-selected
ref or supplied replacement package takes precedence within its chosen scope.

v28 uses SDK data with collections declared in `src/data/collections.ts` and
the App instance in `src/lib/data/index.ts`. All platform data calls act as the
App; services enforce the visitor's read/write/field rules. `src/start.ts` passes
only the request abort signal with `runWithAbortSignal`. Identity comes from
the front door's plain base64url JSON `X-Tier0-Visitor`, parsed by
`src/lib/visitor.ts`; no legacy identity-header fallback or JWT/JWKS verifier
remains. The front door strips client-supplied Tier0 headers and must be the
only production ingress.

`src/lib/data/changes.ts` uses `createChangeRelay` for one upstream per process;
`src/lib/change-visibility.ts` filters what each user may learn through
`/api/uns/subscribe`. `useRecordChanges` reloads through authorized App APIs.
Stream requests/messages and MQTT are server-only. MQTT topics use `appTopic()`
under the App's own preview/deployed namespace. Platform capabilities are fixed;
linking external collections or expanding access follows
[external collection grant management](platform-contract.md#fixed-app-capabilities-and-external-collections).

Read root `AGENTS.md` with `docs/app-data.md`, `docs/ui-rules.md`,
`docs/component-kit.md`, `docs/operator-ux.md` and `docs/platform-integration.md`
(its "Calling the workspace LLM" section before AI work). Read API Skills from
the installed package's
`node_modules/@tier0/sdk-v2/skills/tier0-sdk-v2/SKILL.md` and its nested domain
Skills; do not substitute
an older globally installed SDK Skill. MetaListPage remains the default list
foundation for in-scope UI work; generation heuristics remain advisories.

Known source inconsistencies: at this SHA, the trust-model paragraph in
`docs/role-registration.md` still mentions signed tokens, and a paragraph in
`docs/platform-integration.md` still says Preview/deployed use the same key.
Use `src/lib/visitor.ts`, `src/start.ts`, the v27/v28 migration sections and
`docs/app-data.md`: identity is an unsigned trusted-ingress header, and the
runtime injects separate preview/deployed keys while records remain shared.
Do not propagate the stale paragraphs or infer production readiness from them.

## Verify A Target Commit

Prefer a clean reference checkout and preserve the app's working changes.
Inspect the remote with `git ls-remote` or fetch into a suitable repository,
then record the exact `origin/main` SHA. Read files using that commit, not a
moving branch across multiple requests. If a temporary clone is needed, use a
unique directory rather than overwriting a fixed `/tmp` checkout.

A pinned user-selected ref takes precedence over the latest branch head. If remote access
is unavailable, identify the cached/package commit and limit freshness claims.
A version string or previously delivered ZIP filename is not commit evidence.

## Surfaces To Inspect By Change

Read the relevant current files and their changes since the app's known base:

| Area | Source surfaces |
| --- | --- |
| Generation/design | `AGENTS.md`, `DESIGN.md`, `docs/operator-ux.md`, `src/styles/globals.css`, `src/components/{Shell.tsx,shell-modules.ts,nav-icons.ts}`, affected components |
| Dependencies/build | `package.json`, `package-lock.json`, `artifact.toml`, `scripts/post-build-verify.mjs`, `scripts/gate-integrity.json` and its listed files |
| Runtime/routing | `server.mjs`, `server-url.mjs`, `vite.config.ts`, `src/start.ts`, `src/router.tsx`, `src/lib/base-path.ts`, root/layout routes, health/manifest, route-nesting tests, `tests/{server-url.test.mjs,base-path.test.ts}` |
| Languages | `artifact.toml` `[i18n]`, `package.json` `imports`, `scripts/app-language{,-node}.mjs`, `src/lib/{app-chrome.ts,app-language.d.ts,locale.tsx,locale-contracts.test.mjs}`, every `defineCopy` table, `roles.json`, `tests/locale.test.tsx` |
| Identity/roles | `docs/platform-integration.md`, `docs/role-registration.md`, `src/lib/{visitor,auth,server-fn-policy,permissions,role-metadata,app-id,app-chrome}.ts`, `roles.json`, auth/role tests |
| Persistence | `src/lib/data/{index,query,changes}.ts`, `src/routes/api/uns/subscribe.ts`, `src/lib/record-changes.ts`, `src/lib/route-handlers.ts`, `src/data/collections.ts`, `src/data/seed-utils.ts`, `src/start.ts` (abort signal), `src/lib/change-visibility.ts`, `scripts/data-schema.mjs`, `src/lib/data-contracts.test.mjs`, `tests/*.test.ts` |
| AI | `src/services/ai/{provider,chat}.ts`, `src/routes/api/ai/chat.ts`, `src/components/ai/`, `vite.config.ts` `optimizeDeps`, `tests/{ai-chat.test.ts,credential-guidance.test.mjs}` |
| SDK/assets | `src/lib/tier0.ts`, `package.json`, `package-lock.json` SDK entry, `tests/app-streams.test.ts`, root `icon.png`/`cover.png`, `public/app-icon.png`, `.env.example` |

For the old-main/new-cloud comparison, implementation fingerprints, and
version-specific upgrade paths, read
[cloud-architecture-upgrade.md](cloud-architecture-upgrade.md). It distinguishes
replacing SQL persistence from upgrading a client on existing collections.

For a full migration, cover every relevant platform area. For a targeted scaffold
update, review changed surfaces and transitive dependencies; do not turn this
inventory into a mandatory whole-app rewrite. Never overwrite app-specific
collections, permissions, navigation, branding, or routes with the blank template.

## Reconciliation And Refresh

Detailed operational rules live in [platform-contract.md](platform-contract.md).
Keep this file focused on provenance and discovery rather than a duplicate
contract checklist.

When updating this Skill against a new commit:

1. Compare the recorded baseline to the target via log and diff.
2. Inspect changed implementation, guidance, and locked tests. A known-good
   upstream baseline can contain defects; do not assume every failure is app drift.
3. Reconcile the entrypoint and all affected references. Search the entire Skill
   for retired role semantics, env names, SDK versions, data-layer behavior, asset
   paths, commands, and packaging assumptions.
4. Preserve product intent and record conflicts instead of silently increasing
   permissions or weakening verification.
5. Update this SHA/date after reconciliation. Validate metadata/references and
   rebuild the distribution ZIP from the reviewed source; verify its contents.

Check freshness when a task needs it. This guidance does not schedule a recurring
job or require a network refresh for unrelated product edits.
