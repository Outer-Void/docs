# Overhaul 2026-12: final system report (2026-12-25)

Owner brief: "Full system debug overhaul and release qualification" (2026-12-24). This report adds no new
source of truth: the findings register is `ecosystem/findings-dispositions.json` (generated view
`findings-current.json`), the component matrix is `ecosystem/status-matrix.md`, per-feature dispositions are
in `QUALIFICATION-2026-12.md`, and the resumption record is `OVERHAUL-2026-12-LEDGER.md`.

Nothing here is a release. No tags, releases, uploads, payments, provider calls beyond the approved cap,
bypass pushes or force-pushes were made. Hosted CI is still locked (D-01), so every result below is local.

## A. System report

**Repositories:** 29 workspace repositories inspected (`er` content EXCLUDED_BY_OWNER_POLICY; GitHub metadata
only). Anchors (origin/main unless noted): void.sys `75040f3`, void.os `f953e7f`, void.game `48d6e0e`,
roughin `2e22884`, blux `ceb6c10`, blux10k `8aee9c0`, axiom `57d5e63`, voidforge `71e415f` (PR #1 merged), theresolver `6ce555d` (pushed 2026-12-25), vigyl `5637f3d`, resolver
`63cce8b`, termux-background `49164f6`.

**Corrections (each reproduced by a test that fails on the previous commit, unless noted):**

| Finding | Product | Defect | Status |
|---|---|---|---|
| F142-F145 | Roughin | Stripe webhook ordering, stale and concurrent events | RESOLVED_VERIFIED (PostgreSQL locking BLOCKED_LOCAL_ENVIRONMENT) |
| F146 | Roughin | frontend advisories 13 -> 4 moderate build-time | PARTIAL |
| F124 | BLUX10K | `verify` reported success falsely | RESOLVED_VERIFIED |
| F147 | BLUX | Termux package bundled a stale BluxGPT | RESOLVED_VERIFIED |
| F148 | BLUX, ax, VoidForge | socket and permission failures unstructured | RESOLVED_VERIFIED (VoidForge PR #1 merged 2026-12-25) |
| F149, F150 | VOID.SYS | shadowed sources; 124 -> 352 distinct icons, 455 original glyphs | RESOLVED_VERIFIED |
| F151 | Shooter | line-pass artifacts, missing blend function; graphics overhaul | RESOLVED_VERIFIED (device look UNVERIFIED) |
| F152 | VOID.SYS, AXIOM | stale generic list: 1,363 lookups drew the fallback | RESOLVED_VERIFIED |
| F153 | AXIOM | Easter egg announced by TalkBack | RESOLVED_VERIFIED |
| F154 | AXIOM | restored widget records blocked or duplicated widgets | RESOLVED_VERIFIED |
| F155 | AXIOM | flashlight gated on a never-requested permission | RESOLVED_VERIFIED (torch on device UNVERIFIED) |
| F156 | AXIOM, Shooter | portrait lock ignored on large screens at targetSdk 36 | BLOCKED_LOCAL_ENVIRONMENT (reviewed; no defect found) |
| F157 | Roughin | deleted jobs left stored photos and PDFs | RESOLVED_VERIFIED |
| F158 | Roughin | amounts beyond column precision | RESOLVED_VERIFIED |
| F159 | Roughin | silent job-page errors, unlabelled fields | RESOLVED_VERIFIED |
| F160 | Resolver website | Next.js advisories stopped the build | RESOLVED_VERIFIED (Pages deploy of `6ce555d` succeeded; custom domain is F54) |
| F161 | AXIOM | release shrinker removed 376 of 547 mapped icons | RESOLVED_VERIFIED |
| F162 | AXIOM | locked launcher had no way back to another home app | RESOLVED_VERIFIED |
| F163 | AXIOM | per-second recomposition and background polling | RESOLVED_VERIFIED (no device measurement) |
| F164 | Roughin | Pillow advisory without a fixed release; not reachable | DEFERRED |

Own misses corrected: increment 8 verified VOID.SYS art was packaged, not selected (F152, caught by your
audit; F150's evidence corrected). The F152 checks then covered debug only; the release shrinker problem
(F161) was found in Phase 15.

**Build results:** AXIOM debug, release (unsigned) and App Bundle; VOID.SYS debug and release; Shooter debug;
Termux Background debug (byte-identical across rebuilds); Resolver website build (byte-identical across
rebuilds). VoidForge: BLOCKED_LOCAL_ENVIRONMENT.

**Test results (2026-12-25, local):** AXIOM 111 JVM, 0 failed (17 instrumented built, not run); app/tools
unittest OK; Roughin 113 + Vitest 12; Vigyl 108; Resolver 184; Resolver website 9; Termux Background scripts
pass; VOID.SYS tools OK; Shooter core with capture tests; BLUX 672 passed, 19 skipped, 0 failed (inputs
unchanged since increment 5). No test was skipped or disabled to pass.

**Security:** DAT gate 28 of 29 pass (the failing one is the archived, unshipped BLHermes fork: test
fixtures and placeholders, values not printed). pip-audit and npm audit as in Phase 12. No secrets or keys
committed.

**Graphics:** VOID.SYS 352 distinct images (from 124), every mapped lookup served bundled art in debug and
release; Shooter rendering rebuilt (ships, projectiles, explosions, shield, backdrop, menus). Contact sheets
and captured frames inspected; on-device appearance awaits OV-65.

**Integration:** components check OK; integration matrix OK; contracts ok; standalone and BLUX-off runs pass.

**Release qualification:** no product is commercially release-qualified. AXIOM release builds are technically
sound (resources, 16 KB, notices) but cannot unlock until Play licensing is wired (owner item 5); device
evidence is outstanding (item 1).

## B. Findings register

`ecosystem/findings-current.json` (generated, checked): 57 frozen-open plus 94 new findings. Unresolved by
severity: Critical 2, High 15, Medium 20, Low 15, Info 2 (2026-12-30, after F167-F170; F169 and F170 stay open until a device run). Each entry carries severity, owner, disposition and
next action. The two unresolved Critical items both wait on owner actions: F1 (AXIOM paid-app entitlement and Play Integrity are stubs that fail closed; owner item 5) and F49 (no hosted CI has run organization-wide; billing lock D-01, owner item 6).

## C. Product readiness matrix

PASS = verified here; PARTIAL = verified with stated gaps; UNVERIFIED = needs evidence not yet produced;
BLOCKED = needs an owner action or an environment this workspace lacks; N/A = not applicable.

| Product | Architecture | Implementation | Debugging | Graphics | Functionality | Security | Performance | Packaging | Integration | Subscription infra | Physical device | External services | Commercial release |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AXIOM Launcher | PASS | PASS | PASS | PASS (device UNVERIFIED) | PARTIAL | PASS | PARTIAL | PASS | PASS | BLOCKED (Play) | UNVERIFIED | N/A | BLOCKED |
| VOID.SYS | PASS | PASS | PASS | PASS (device UNVERIFIED) | PARTIAL | PASS | N/A | PASS | PASS | N/A | UNVERIFIED | N/A | BLOCKED |
| AXIOM Shooter | PASS | PASS | PASS | PASS (device UNVERIFIED) | PARTIAL | PASS | UNVERIFIED | PASS | PASS | N/A | UNVERIFIED | N/A | BLOCKED |
| Roughin | PASS | PASS | PASS | N/A | PARTIAL | PARTIAL | UNVERIFIED | PASS | PASS | PARTIAL (D-05) | N/A | BLOCKED | BLOCKED |
| Vigyl | PASS | PASS | PASS | N/A | PARTIAL | PASS | UNVERIFIED | PASS | PASS | N/A | N/A | BLOCKED | BLOCKED |
| VoidForge | PASS | PARTIAL | PARTIAL | N/A | PARTIAL | PASS | UNVERIFIED | BLOCKED | PARTIAL | N/A (free) | UNVERIFIED | N/A | BLOCKED |
| Resolver bot | PASS | PASS | PASS | N/A | PARTIAL | PASS | UNVERIFIED | PASS | PASS | PARTIAL | N/A | BLOCKED | BLOCKED |
| Resolver website | PASS | PASS | PASS | N/A | PASS | PASS | N/A | PASS | N/A | N/A | N/A | BLOCKED (deploy) | BLOCKED |
| Termux Background | PASS | PASS | PASS | N/A | PARTIAL | PASS | N/A | PASS | PASS | N/A | UNVERIFIED | N/A | BLOCKED |
| BLUX | PASS | PASS | PASS | N/A | PARTIAL | PASS | UNVERIFIED | PASS | PASS | N/A | N/A | BLOCKED (D-01, D-02) | BLOCKED |

Functionality is PARTIAL wherever device, provider or browser runs are outstanding; Commercial release is
BLOCKED everywhere because final authorization (and for AXIOM, Play licensing) is yours.

## D. Owner-side completion checklist

Ordered by what each item unblocks. Each has the eight fields the brief requires: product, missing
requirement, why it cannot be done here, work already done, your steps, expected outcome, verification,
and what it unblocks.

### 1. OV-65 physical-device run with the 2026-12-25 APKs

1. **Product:** AXIOM Launcher (with VOID.SYS bundle and hidden Shooter), VOID.SYS, AXIOM Shooter, Termux Background; VoidForge read-only.
2. **Missing:** observations on the T-Mobile TMRV075G (Android 16) of everything marked UNVERIFIED (device) in `QUALIFICATION-2026-12.md`.
3. **Why not here:** no device is attached to this workspace; you chose manual installs; device results must not be fabricated.
4. **Done:** fresh-clone debug APKs with SHA-256 in `Download/OV-65-2026-12` (AXIOM `.ov65` from void.os `9c920a2`); the 2026-11-10 set is marked SUPERSEDED; instrumented test APK built (17 tests).
5. **Your steps:** install the four APKs from `Download/OV-65-2026-12` (keep VoidForge from `Download/OV-65`, same commit); set AXIOM `.ov65` as home; check: icons for Walmart, Google Docs, Chase, Bluesky show their own VOID.SYS art (not a monogram tile); TalkBack on the AXIOM wordmark announces no game; System Panel flashlight toggles the torch, and stays in sync after toggling it from Quick Settings; add, replace and cancel a widget; enter the Shooter by long-pressing the wordmark and play one wave; 200% font scale on Home and Settings; rotate-locked behaviour. Screenshots only into `Download/OV-65-2026-12/shots`.
6. **Expected:** every check behaves as described; no crash.
7. **Verify:** send the screenshots and a pass/fail line per check; I record them per area in `QUALIFICATION-2026-12.md` and only then change UNVERIFIED to PASS or FAIL.
8. **Unblocks:** device dispositions for Phase 5, F152-F155 on-device confirmation, Shooter on-device look and frame rate, Termux Background device check.

### 2. Merge VoidForge `overhaul/2026-12` into protected `main`

1. **Product:** VoidForge.
2. **Missing:** F148 (structured socket and permission failures) is on branch `overhaul/2026-12` (`d20b5fb`), not on `main`.
3. **Why not here:** `main` is protected; bypass pushes are not allowed (your 2026-12 rule).
4. **Done:** fix and 12 regression cases on the branch; BLUX and `ax` sides merged.
5. **Your steps:** none. Done 2026-12-25: PR Outer-Void/voidforge#1 merged at your instruction (merge commit `71e415f`).
6. **Expected:** `main` contains `d20b5fb`.
7. **Verify:** `git log origin/main --oneline | grep d20b5fb` (or the merge commit).
8. **Unblocks:** F148 closed for VoidForge; VoidForge row in the readiness matrix.

### 3. VoidForge build environment (dependency verification)

1. **Product:** VoidForge.
2. **Missing:** a complete Gradle cache for VoidForge's build: offline resolution lacks junit and Kotlin build-tools artifacts; online resolution fetches POM and `.module` files that `gradle/verification-metadata.xml` does not list.
3. **Why not here:** adding checksums of newly downloaded artifacts is trust-on-first-use in a protected repository's security policy; that is your decision, and I will not weaken verification.
4. **Done:** diagnosed (8 artifacts "checksums are missing", none mismatched); OV-59 evidence on `671349e` stands.
5. **Your steps:** none for the build. Done 2026-12-29 (ledger increment 26): it passes on the rebuilt workstation with strict verification and the existing checksums; regeneration added none. Separate: PR Outer-Void/voidforge#2 (F166, licence gate) is merged (`c8566c0`).
6. **Expected:** `./gradlew :core:test :app:assembleDebug` passes with verification on.
7. **Verify:** test report and APK SHA-256.
8. **Unblocks:** a current VoidForge APK and test run for qualification.

### 4. Resolver website www redirect (F165)

1. **Product:** Resolver website (theresolverbot.net).
2. **Missing:** `www.theresolverbot.net` should redirect (301) to the apex for every path; since 2026-12-26 only the root redirects (the rule needs the wildcard or dynamic-path form below). Email obfuscation is off and verified. F54 (error 1033) was fixed by you on 2026-12-26 and is verified.
3. **Why not here:** Cloudflare Pages ignores the domain-level line in `public/_redirects`; the redirect has to be a Redirect Rule in your Cloudflare zone, which this workspace cannot reach.
4. **Done:** both hostnames verified 200 with the security headers; canonical links already point to the apex, so this is low impact.
5. **Your steps:** Cloudflare, zone theresolverbot.net, Rules, Redirect Rules, edit the rule: wildcard `https://www.theresolverbot.net/*` to `https://theresolverbot.net/${1}` (or hostname equals `www.theresolverbot.net`, no path condition, dynamic target `concat("https://theresolverbot.net", http.request.uri.path)`); 301; preserve query string.
6. **Expected:** `curl -sI https://www.theresolverbot.net/x` returns 301 with `location: https://theresolverbot.net/x`.
7. **Verify:** ask me to re-check; I then replace the dead `_redirects` line and its file-only test.
8. **Unblocks:** F165 closed.

### 5. Google Play: paid-app licensing, Play Integrity, signing-key custody

1. **Product:** AXIOM Launcher (paid app; one-time purchase, not a subscription), VOID.SYS and AXIOM Shooter distribution.
2. **Missing:** a Play Console app record, the licensing/Integrity configuration, and an upload/app-signing key held by you.
3. **Why not here:** requires your Play Console account and key custody; the previously exposed key is permanently untrusted and must never be used.
4. **Done:** release builds assemble unsigned (signing only from environment variables, no key in any repository); entitlement fails closed (release shows the lock screen, now with a way back to another home app, F162); release keeps all mapped VOID.SYS icons (F161).
5. **Your steps:** create the Play Console listing; enable Play Integrity for the app; create a new upload key on your machine; tell me the licensing public key/project number so I can wire `IntegrityGate` and `EntitlementManager` (the remaining F1 TODO).
6. **Expected:** a signed internal-track build that unlocks for a licensed tester and stays locked otherwise.
7. **Verify:** internal testing track install by a licensed and an unlicensed account.
8. **Unblocks:** AXIOM commercial release readiness; final release authorization.

### 6. GitHub Actions billing lock (D-01)

1. **Product:** every repository.
2. **Missing:** hosted CI runs (jobs fail before start: "account is locked due to a billing issue").
3. **Why not here:** billing is your account.
4. **Done:** all gates run locally per increment (DAT gate on all 29 repositories, suites listed in the report).
5. **Your steps:** resolve the billing lock in GitHub organization settings.
6. **Expected:** workflows start.
7. **Verify:** re-run the latest workflow in blux and void.os; I check annotations.
8. **Unblocks:** hosted CI evidence; OV-63 D-01 PARTIAL.

### 7. Roughin: PostgreSQL environment

1. **Product:** Roughin (also Vigyl if deployed on PostgreSQL).
2. **Missing:** a PostgreSQL 15+ instance reachable from the test runner.
3. **Why not here:** PostgreSQL cannot run in this Android/PRoot environment; SQLite is not accepted as evidence.
4. **Done:** row-locking webhook code (F142-F145), amount bounds (F158), explicit child deletion (F157); 113 tests on SQLite.
5. **Your steps:** provide a disposable PostgreSQL database URL (or run `docker compose up db` on a machine with Docker) and let me run the suite against it.
6. **Expected:** the suite passes on PostgreSQL, including the concurrency tests.
7. **Verify:** pytest output with `DATABASE_URL=postgresql+asyncpg://...`.
8. **Unblocks:** BLOCKED_LOCAL_ENVIRONMENT items in Phase 6.

### 8. Roughin: Stripe test mode (D-05)

1. **Product:** Roughin.
2. **Missing:** Stripe test-mode keys and a webhook endpoint secret.
3. **Why not here:** provider account; no live transactions allowed; real-provider acceptance cannot come from mocks.
4. **Done:** webhook reconciliation and entitlement logic tested with fakes (29 webhook tests).
5. **Your steps:** create test-mode keys and a webhook secret; set them in the test environment (not in any repository).
6. **Expected:** a test checkout upgrades the account; cancel and failed-renewal events downgrade it.
7. **Verify:** Stripe test dashboard events and the account's tier after each event.
8. **Unblocks:** Roughin external-service qualification and subscription readiness.

### 9. Roughin: email provider for password reset (D-14)

1. **Product:** Roughin.
2. **Missing:** an email provider decision and credentials.
3. **Why not here:** provider choice and account are yours (no provider may be invented).
4. **Done:** documented gap; operator path for forgotten passwords.
5. **Your steps:** choose a provider and supply test credentials.
6. **Expected:** I implement reset and verification flows with tests.
7. **Verify:** a reset email arrives in a test inbox; the token is single-use and expires.
8. **Unblocks:** Roughin account recovery (BLOCKED).

### 10. Provider funding (D-02)

1. **Product:** BLUX, Resolver bot.
2. **Missing:** funded model-provider and bot credentials beyond the US$1 cap.
3. **Why not here:** paid external calls need your authorization.
4. **Done:** local matrix 672 passed; Resolver 184 passed; BLUX-off paths verified.
5. **Your steps:** decide the budget and provide credentials through the environment.
6. **Expected:** live-provider runs within the budget.
7. **Verify:** run logs with costs.
8. **Unblocks:** external-service qualification for BLUX and Resolver.

### 11. Vigyl delivery providers

1. **Product:** Vigyl.
2. **Missing:** push/SMS delivery provider accounts.
3. **Why not here:** provider accounts are yours.
4. **Done:** backend 108 passed; authorization surface reviewed.
5. **Your steps:** choose providers; supply test credentials.
6. **Expected:** reminders and missed-task alerts arrive on a test device.
7. **Verify:** device receipt plus alert receipts in the app.
8. **Unblocks:** Vigyl external-service qualification.

### 12. File permission on the BluxGPT environment file

1. **Product:** BLUX (BluxGPT).
2. **Missing:** `~/.config/bluxgpt/.env` is readable by more than its owner.
3. **Why not here:** it is your personal configuration file.
4. **Done:** recorded; nothing in any repository depends on the loose mode.
5. **Your steps:** `chmod 600 ~/.config/bluxgpt/.env`.
6. **Expected:** mode `-rw-------`.
7. **Verify:** `stat -c %a ~/.config/bluxgpt/.env` prints 600.
8. **Unblocks:** the corresponding security finding.

### 13. Final release authorization

1. **Product:** all.
2. **Missing:** your go/no-go after items 1-11.
3. **Why not here:** release publication is yours alone.
4. **Done:** everything in this report.
5. **Your steps:** review the readiness matrix; authorize per product.
6. **Expected:** tags and releases created only on your instruction.
7. **Verify:** you see the release you authorized and nothing else.
8. **Unblocks:** distribution.

## E. Verification evidence

Commits and per-increment commands and results: `OVERHAUL-2026-12-LEDGER.md` rows 1-15. Per-area evidence:
`QUALIFICATION-2026-12.md`. Device test APKs (fresh clones, 2026-12-25) in `Download/OV-65-2026-12` on the
phone:

| APK | Source | SHA-256 |
|---|---|---|
| 1-axiom-ov65-test.apk | void.os `f953e7f` | `8647a555630efe89cbeec39e043dad6d47bb6ecb9b6f2772e903c31a9631cc5e` |
| 2-voidsys-test.apk | void.sys `75040f3` | `0b111fc1ade55e6418bb4630ec7ba5e3a4a8750b7408bbcf81720cfb2145e6fb` |
| 3-shooter-test.apk | void.game `48d6e0e` | `f71c4d68259bf695a368127984d8106214f9eabc2ea088c621308e6af7be2e3e` |
| 5-termux-background-test.apk | termux-background `49164f6` | `0d0336577bde4ec7cd1276ed8c6f9a098309f5298ee791982d0ccb25e7d81d71` |

Sources: AXIOM void.os `f953e7f` (`.ov65`), VOID.SYS void.sys `75040f3`, Shooter void.game `48d6e0e`,
Termux Background `49164f6` (byte-identical to the 2026-11-10 build). The 2026-11-10 APKs in
`Download/OV-65` are not evidence for AXIOM, VOID.SYS or the Shooter. No screenshots exist yet: none were
taken without the device.

## F. Interruption and resumption record

`OVERHAUL-2026-12-LEDGER.md`. To resume: read its last row, then the owner checklist above; all local work is
committed and pushed, including the GPLv3 Termux patch (private repository `termux-app-background`, created 2026-12-30 at the owner's instruction); the www redirect rule (owner item 4, F165) remains; VoidForge PR #1 is merged; PR #2 (F166) is merged.
