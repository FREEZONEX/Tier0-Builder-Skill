# Builder Verification Checklist

Use this before reporting a generated app or substantial change as complete.

## Before Implementation

- Read the SRS and target scaffold; map all first-release commitments or only
  affected commitments for an extension.
- Identify required data models, state transitions, validation, seed behavior,
  service/API paths, and applicable impact confirmation.
- Register roles across the target scaffold surfaces together. Use installed
  SDK/helpers and the scaffold data layer (`src/data/collections.ts`,
  `@/lib/data` in services); do not invent platform clients.

## Product

- `/` or the intended entry route opens the actual app experience.
- Every SRS First-Version Commitment has:
  - visible primary entry
  - executable user path
  - real service/API/state behavior
  - example record or visible status proof
- Hidden routes do not count unless linked from the primary workspace.
- The app covers the main business map, not one isolated happy path.
- Primary navigation pages have distinct page purpose, primary object view,
  information hierarchy, and primary action; they are not shallow variants of
  one reused full-page workspace.
- Core workflows are operable; supporting workflows may be lighter but usable.
- Lifecycle coverage is present for the domain object: intake/create, current
  state, downstream use/issue/dispatch/fulfillment or closure, and
  exception/alert/recommendation when requested or necessary.
- Required create/edit/receive/issue/approve/configure/resolve flows validate,
  mutate state, and show success/error feedback.
- Recommendations, automatic actions, rule-based actions, and bulk actions
  show basis and affected records before mutation.
- Example data covers the statuses users need to inspect.
- When the SRS carries a category archetype, the full confirmed module
  surface is in navigation and each module meets its SRS depth tier
  (core-flow operable end to end; master-data CRUD with seeds; supporting
  minimal but real).
- List-type pages use the target scaffold's `MetaListPage` by default, or have
  a concrete workflow/user-request exception. Confirm real metadata/query data,
  permissions and business actions; never count gallery fixtures as integration.
- List/ledger pages meet the professional density baseline: search, status
  filter chips with live counts, status badges, remaining-days annotations on
  risk-carrying dates, and a risk banner when the data contains risk states.
- No committed capability is listed as "next step" or future work.

## UI

- Every visible string comes from a `defineCopy` table or `useUiText()`, written
  in each declared language (`[i18n]` `supportedLocales` from v67); the default
  language is the product language (target scaffold `docs/ui-rules.md`,
  "Product copy and language").
- Main pages have a clear visual center and enough hierarchy/accent to avoid a
  flat all-white admin surface.
- Business workspaces feel like modern enterprise software; station/monitor
  severity is reserved for task-first or safety-critical contexts.
- Forms keep labels, required marks, controls, helper text, and errors aligned.
- Dialogs/drawers have fixed header/footer, vertical body scroll, and no
  accidental horizontal scroll.
- Selects and dropdowns show enough metadata to pick the correct record.
- Dense tables use internal viewport/responsive layout; status/action cells
  remain readable.
- No overlapping text, clipped controls, broken status wrapping, or page-level
  horizontal overflow.
- A change requested on a preview element attachment (`kind` `element`) edits
  only the element it points to and what the user asked for there.

## Code And Runtime

- TypeScript, lint, tests, build, and postbuild verification pass when
  available.
- Preview or route smoke confirms the entry route loads without "Page failed
  to load" or equivalent route-level runtime errors when a preview URL exists.
- Visible links/actions resolve to implemented routes or in-page behavior.
- No unsafe HTML, hardcoded secrets, user-facing platform credential pages, or
  unbounded client trust are introduced.
- App record views use `useRecordChanges` with aliases, not declarations or
  polling. Changes and `batch.reset` invalidate reads through authorized App
  APIs; events are not record payloads. `canSeeChange` filters event visibility
  consistently with service permissions, including record-ID disclosure.
  No removed `batch.collections` or `restricted` event logic remains. Poll only
  data subscriptions cannot cover, with cleanup.

## App Data

Apply these checks to the affected data paths using the selected scaffold's
current App Data contract:

- Collections are declared and listed in `src/data/collections.ts` with
  per-collection `directoryPath` values grounded in existing directories
  and the real ISA-95/business scope. Shared data uses a suitable common ancestor;
  an App/module such as MES may sit below the known factory/line scope, while
  no default root-level App container or invented equipment replaces that scope.
  `npm run data:schema` preserves paths and ensure dry-run verifies placement.
  Existing aliases keep their identity, location and access; path edits do not
  migrate data. Services use `@/lib/data`. Baseline seeds run only on collection creation, never because
  a list is empty. Existing collections are not reseeded by changing `seed`.
- Every platform data call acts as the App. Verify service read/write/field
  restrictions for each relevant visitor role, separately from UI action gates;
  use negative cases, not only successful reads. `runWithAbortSignal` preserves
  request cancellation; detached work preserves its business authorization.
- Stream and MQTT stay server-side; App routes authorize browser callers.
  Verify request grants/manifest directions and `appTopic()` namespaces for
  affected integrations. Do not send real messages solely for a source check.
- Supported writes survive reload and, where controllable, server restart.
  Data failures are visible with no browser/mock persistence fallback; load
  failures render through `AsyncView`, never as a hand-rolled error block, raw
  `error.message` or an empty state.
- List adapters preserve capped-count semantics with `toQueryResult` where
  applicable; a capped total is not presented as an exact count.
- State transitions check expected state and edits use `expectedRevision`.
  Exercise a conflict path. Cross-record invariants use one supported atomic
  operation; independent chunks and `updateMany` are not a global transaction.
- Unknown write outcomes are reconciled by reading back, not blind resubmission.
  Keep the SDK's retry/error handling instead of adding App retry loops.
- Preview writes affect deployed collections too. Use authorized test records,
  clean up only those records where permitted, and never reset/recreate a
  collection to make verification pass. Report unavailable runtime checks as
  pending rather than treating a static build as persistence proof.

## Roles

- Real business roles from the SRS are registered across every role surface
  the scaffold contract lists (permission matrix, role metadata, platform
  role mirror) in one pass.
- No development-only `root` / Full Access or invented role is shipped.
  Roleless scope remains roleless. Three roles is a first-release recommendation,
  not a build limit; preserve materially distinct business permissions.
  Pending role-plan confirmation is reported separately from source completion;
  preserve role keys and the user's choice about renaming reused roles.
- No reserved admin role or preview fallback is assumed. Verify current
  empty-role behavior and each defined role's intended access. Cover Preview
  and deployed multi-role permission union, and verify a missing/unknown role
  never creates an implicit privilege.
- Walk the Delivery Map once per defined role: each business role reaches the
  workflows the SRS assigns to it; no role lands on an empty workspace unless
  the SRS says so.
- Permission differences appear as real effects (menu visibility, action
  availability, data scope), never as explanatory role copy in page bodies.

## Report

Report in this shape:

| FC | Visible entry | User path | Status |
|---|---|---|---|

Then list checks run and preview/runtime result. Put any undelivered committed
FC at the top as an explicit open decision, not in casual future suggestions.
