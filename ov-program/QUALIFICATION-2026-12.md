# Overhaul 2026-12: qualification record

Per-feature dispositions for the qualification phases of the 2026-12-24 owner brief. Vocabulary: PASS,
FAIL, PARTIAL, UNVERIFIED, BLOCKED, NOT APPLICABLE. PASS means the stated evidence was produced in this
overhaul on the named commit. Evidence that needs the physical device is UNVERIFIED until the owner returns
the OV-65 checklist with the 2026-12-25 APKs (phone `Download/OV-65-2026-12`). The 2026-11-10 APKs are not
evidence for AXIOM, VOID.SYS or the Shooter. Findings are in `ecosystem/findings-dispositions.json`.

## Phase 5: AXIOM Launcher (void.os `9c920a2`)

Method: source review of each path, the JVM suite (107 tests on `9c920a2`), lintDebug (0 errors), and
assembleDebug plus assembleDebugAndroidTest. The 17 instrumented tests in 9 classes are built but have not
been run: no device is attached to this workspace and the owner chose manual installs.

| Area | Disposition | Evidence and limits |
|---|---|---|
| Default launcher selection | UNVERIFIED | HOME intent filter present; `isDefaultLauncher` and the Home-settings chain (`ACTION_HOME_SETTINGS`, default apps, Settings) reviewed. Role switch needs the device |
| Home, drawer, search | PASS (logic) / UNVERIFIED (device) | `DrawerLayoutPolicyTest`, `LauncherPolicyTest`, `AppInventoryOrderingTest`; hidden apps excluded from the drawer and search (`drawerApps` feeds `filteredApps`); instrumented search/navigation tests built, not run |
| Launching apps | PASS (logic) / UNVERIFIED (device) | `SafeLaunchTest`; component intent with NEW_TASK and RESET_TASK_IF_NEEDED; `ExternalIntentLaunchTest` built, not run |
| Favorites, folders, hidden apps | PASS (logic) / UNVERIFIED (device) | keys persisted in DataStore (`SettingsDecoderTest`); missing apps are skipped, not shown as blanks |
| Icon rendering and fallback | PASS | F152: `VoidSysIconSelectionTest` runs the provider's decision over the real assets (all 1,908 mapped lookups get bundled art; placeholders get the category fallback; unmapped apps fall through); APK assets verified. On-device look UNVERIFIED |
| Package install, remove, update | PASS (logic) | ADDED/REMOVED/CHANGED receiver with the package scheme; updates arrive as REMOVED+ADDED with EXTRA_REPLACING; the inventory rebuilds with a fresh provider (no stale icons); `CoalescingRefreshRunnerTest` |
| Dock | PASS (logic) | `DockBarLayoutTest` (JVM and instrumented); dock buttons labelled with role Button |
| Gestures | PASS (logic) / UNVERIFIED (device) | `LauncherGesturePolicyTest`; `LauncherSwipePolicyTest` built, not run |
| Widget bind, configure, replace, cancel, persist | PASS (logic) after F154 / UNVERIFIED (device) | `WidgetTransactionsTest` 17 (crash points, stale callbacks, persistence failure, restore collision), `WidgetPreferencesTest`, `WidgetOperationPolicyTest`, `WidgetPickerPolicyTest`; `WidgetHostRestorationTest` built, not run |
| Settings, themes, fonts, accent, wallpaper | PARTIAL | decoding and defaults tested (`SettingsDecoderTest`); visual application and wallpaper set/restore need the device |
| Feed and system panels | PASS (logic) after F155 / UNVERIFIED (device) | `FeedAvailabilityTest` (no module promises a permission AXIOM does not declare, owner change c7f1c40); `SystemMetricsTest`; flashlight fixed (F155), torch behaviour needs the device |
| Terminal | PASS | `TerminalSessionTest`; unprivileged `/system/bin/sh` in the app sandbox, bounded output, generation-safe restart |
| Permissions | PASS | manifest: network state, internet, set wallpaper, camera (kept only as the grantable fallback for F155); notification listener is user-granted in Settings; no undeclared permission is requested |
| Backup and restore | PASS (rules) after F154 / UNVERIFIED (device) | settings-only rules per owner decision F20; restored widget records from another device no longer block or duplicate widgets. Restoring bound widgets themselves is not supported (AXIOM does not handle ACTION_APPWIDGET_HOST_RESTORED); those panels return to empty |
| Crash recovery | PASS (logic) / UNVERIFIED (device) | `CrashLoopPolicyTest` (safe mode after repeated start crashes) |
| Lifecycle, rotation, process recreation | PARTIAL | `VoidGameLifecycleTest`; `MainActivitySavedStateTest` built, not run. Phones: portrait lock. Screens of 600dp and wider at targetSdk 36 ignore the lock (F156, open) |
| Accessibility and large fonts | PARTIAL after F153 | clickables carry roles or text; icon cells use the app label; the Easter egg is no longer announced. TalkBack and 200% font-scale passes need the device |
| Hidden Shooter integration | PASS | `ShooterAccessPolicyTest`, `ProductBoundaryTest` (Settings never references it, only Home reaches it, the entry does not name it); core vendored from void.game `48d6e0e` (components check OK); 34 Shooter tests in the AXIOM suite |
| BLUX boundary | PASS | `launcherCoreDoesNotRequireBlux` (no BLUX reference in sources, manifest or build file) |

## Phase 6: Roughin (roughin `2e22884`)

Method: source review of every router, the backend suite (113 tests on SQLite), Vitest (12), and the
production build. PostgreSQL is not available in this environment: anything that depends on its locking or
type enforcement is BLOCKED_LOCAL_ENVIRONMENT, and SQLite results are not offered as PostgreSQL evidence.
Stripe and R2 are faked in tests: no real-provider acceptance is claimed (D-05 Stripe test mode, D-02).

| Area | Disposition | Evidence and limits |
|---|---|---|
| Registration | PASS | `test_auth`: email normalized, duplicates refused, validation |
| Authentication, lockout, rate limit | PASS | `test_auth`: uniform failure messages, per-account lockout and expiry, sliding-window rate limit (per instance, documented) |
| Session refresh and logout | PASS | rotation, reuse revokes every session, hashed storage, httpOnly strict cookie, never in a body |
| Password change | PASS | needs the current password; other sessions end |
| Account recovery (password reset, email verification) | BLOCKED | not implemented: needs an email provider (owner decision D-14; `docs/security.md` known gaps) |
| Tenant isolation | PASS | `test_isolation`: 404 everywhere across tenants, per-tenant invoice numbers, path-mismatch checks |
| Clients, jobs | PASS | ownership checked on every route; a client with jobs and a job with invoices cannot be deleted |
| Estimates, line items | PASS after F158 | items lock once an invoice is sent or paid; amounts bounded to the column precision |
| Invoices (draft, sent, paid, void) | PASS (logic) | `test_invoices`: status only through actions; void deactivates the payment link first (502 and no void if Stripe fails); manual payments are real rows |
| Invoice payment handling (webhooks) | PASS (logic) / BLOCKED (PostgreSQL) | `test_webhooks` 29 incl. F142-F145 ordering and duplicates; row locking under concurrency needs PostgreSQL |
| Subscription entitlement | PASS (logic) / BLOCKED (provider) | `require_tier` on clients, jobs, photos and payment links; tiers and prices are the owner's existing configuration (none invented); checkout and portal faked; Stripe test mode is D-05 |
| Attachments and storage | PASS after F157 | type and size limits, sanitized keys under the user's prefix, signed URLs; job deletion now removes stored files (fails safe) |
| Exports | PASS | `/users/me/export` returns all owned records without the password hash or tokens |
| Account deletion | PASS after F157 | refused while a subscription is active; files deleted before rows; storage failure keeps the account |
| Migrations | PASS (SQLite) / BLOCKED (PostgreSQL) | `test_migrations` 4 |
| Mobile layout | UNVERIFIED | mobile-first Tailwind layout with bottom navigation reviewed; no browser run in this phase |
| Accessibility | PARTIAL after F159 | Settings, Login and Invoice pages use labelled fields and alert/status roles; the job page fields now have names; no automated axe or screen-reader run in this phase |

## Products: Vigyl, VoidForge, Resolver, Termux Background, BLUX

| Product (commit) | Disposition | Evidence and limits |
|---|---|---|
| Vigyl (`5637f3d`) | PASS (backend) / BLOCKED (delivery providers) | backend 108 passed, ruff clean (2026-12-25; the scratch venv first lacked the declared `httpx` dev dependency, an environment gap). Every id route reaches `access.membership`, `access.caregiver` or `access.visible_task` (reviewed route by route). Browser accessibility evidence is OV-56 (axe-core). Push/SMS delivery needs providers (owner) |
| VoidForge (`671349e`; F148 on branch `overhaul/2026-12` `d20b5fb`) | PARTIAL / BLOCKED_LOCAL_ENVIRONMENT | free and members-only (unchanged). This workspace cannot build or test it: the offline Gradle cache lacks its artifacts and dependency verification (correctly) refuses unlisted checksums when resolving online. Latest evidence: OV-59 on `671349e`, F148 branch tests (increment 4). Merge of the branch into protected main is an owner action |
| Resolver bot (`63cce8b`) | PASS (logic) / BLOCKED (providers) | 184 passed (2026-12-25). Payments and Telegram need live credentials (OV-57, D-02) |
| Resolver website (`6ce555d`, local) | PASS (build) after F160 / not deployed | `next build` was refused by Next.js (16.4.3 in the range of five advisories, none reachable in a static export); patched to 16.4.6, npm audit 0, eslint passes, 9 tests, byte-identical `out/` on rebuild. Not pushed: a push to main may deploy the live site through Cloudflare Pages (owner) |
| Termux Background (`49164f6`) | PASS (scripts) / UNVERIFIED (device) | `tests/cli_test.sh` and `tests/package_test.sh` pass (2026-12-25); the rebuilt debug APK is byte-identical to the OV-65 one (same commit). On-device check in the OV-65 checklist |
| BLUX (`ceb6c10`) | PASS (local matrix) / BLOCKED (hosted CI, providers) | unchanged since increment 5: fresh-clone matrix 672 passed, 19 skipped, 0 failed; BLUX-off checks pass. Hosted CI is D-01; model providers need D-02 funding |
