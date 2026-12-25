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
