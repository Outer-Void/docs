# Master Mission: status

Work order of the owner, 2026-12-30. One line for each requirement; evidence is in the
[ledger](OVERHAUL-2026-12-LEDGER.md), device steps in each repository's `docs/device-testing.md`. Updated 2026-12-30.

**Statuses:** COMPLETE AND VERIFIED · IMPLEMENTED BUT UNVERIFIED (built and tested on the workstation, not seen on a phone) · IN PROGRESS ·
BLOCKED BY EXTERNAL DEPENDENCY · REQUIRES OWNER ACTION · NOT IMPLEMENTED

## Readiness

| Product | Version | State | What stands between it and a release |
|---|---|---|---|
| AXIOM Launcher, $4.99 | 2.0.0-dev (29), `06281e4` | **Not ready** | A release build stays locked until the owner decides how a purchase is checked; signing; device tests; contacts rule of January 27, 2027 (F177); weather server for wide use |
| VOID.SYS, $1.99 | 2.5.0-dev (25), `c999e327` | **Close** | Test in one launcher, trademark decision (F174), signing, store account |
| AXIOM Shooter, $1.99 | 2.2.0-dev (22), `669e076` | **Not ready** | Playthroughs on phones; the same purchase decision; signing |
| BLUX | main `b4e8c3f` | **Research** | No BLUX language model exists. One narrow classifier was trained through the control plane |

## 1. BLUX

| Requirement | Status |
|---|---|
| Control plane outside the model: budgets, stop without a key, owner's signature for resume, promotion, rollback | IMPLEMENTED BUT UNVERIFIED: 46 tests with disposable keys. A separate worker account and a cut network are built; neither could be tested here |
| Reproducible experiment, independent evaluation, baseline comparison | COMPLETE AND VERIFIED for one small task: Run Doctor, macro F1 0.930 on 500 unseen runs, fitted rules 0.832. Says nothing about large networks |
| Models of useful size | REQUIRES OWNER ACTION: hardware or paid computing, data and base model license |
| Owner keys | REQUIRES OWNER ACTION: checklist below |
| BLUX inside AXIOM | NOT IMPLEMENTED, on purpose, until a model and a service exist. AXIOM works without it |

## 2. AXIOM Launcher

| Requirement | Status |
|---|---|
| 2.1 Terminal removed | IMPLEMENTED BUT UNVERIFIED |
| 2.2 Pages, folders, dock, widgets, drag and drop, gestures, wallpaper | Wallpaper, dragging and smooth swipes confirmed by the owner on a phone; the rest IMPLEMENTED BUT UNVERIFIED |
| 2.3 Visual identity | IMPLEMENTED BUT UNVERIFIED; the owner approved the direction |
| 2.4 Calendar, contacts, device, media, notes, reminders | IMPLEMENTED BUT UNVERIFIED. Editing an event or a contact uses the phone's own app |
| 2.4 Weather: now, hours, days, one-time location, cache | IMPLEMENTED BUT UNVERIFIED |
| 2.4 Weather warnings | IMPLEMENTED BUT UNVERIFIED for the United States and Norway. Elsewhere a link: no free worldwide source was found that a paid app may use |
| 2.4 Radar | A link to a public map. NOT IMPLEMENTED inside AXIOM |
| 2.4 News: RSS and Atom, categories, pictures, read marks, OPML | IMPLEMENTED BUT UNVERIFIED |
| 2.4 Google News inside the Feed | BLOCKED BY EXTERNAL DEPENDENCY: its terms allow personal use only. It opens in its app |
| 2.5 AXIOM Command: apps, app actions, contacts, events, settings, files, web, calculator, units, timers | IMPLEMENTED BUT UNVERIFIED |
| 2.6 AI pages with the person's own key: ChatGPT, Claude, DeepSeek | IMPLEMENTED BUT UNVERIFIED: no provider was called with a real key |
| 2.6 Gemini | Opens the official app. Chat inside AXIOM is BLOCKED BY EXTERNAL DEPENDENCY: Google's API terms exclude consumer use |
| 2.6 ChatGPT subscription | BLOCKED BY EXTERNAL DEPENDENCY: needs OpenAI's approval, form at <https://openai.com/form/sign-in-with-chatgpt-interest/> |
| 2.6 Claude subscription | BLOCKED BY EXTERNAL DEPENDENCY: Anthropic does not permit it |
| 2.7 Profiles, presets, switching by time, charging, headphones | IMPLEMENTED BUT UNVERIFIED. Bluetooth is recognized as audio only |
| 2.8 Backup and restore with preview and undo | IMPLEMENTED BUT UNVERIFIED |
| 2.9 Many devices, performance | NOT VERIFIED: no emulator or test devices here. Rules have tests; nothing was measured on a phone |

## 3. VOID.SYS

| Requirement | Status |
|---|---|
| Consistent icons after the concept sheets | IMPLEMENTED BUT UNVERIFIED; the owner likes the drawings |
| Coverage | COMPLETE AND VERIFIED as files: 13,161 packages. All 5,221 apps of F-Droid's main repository and all 5,199 apps confirmed on Google Play. Neither store publishes a top 5,000: the Play list was put together from public charts and similar-app lists. 9,326 apps share symbol pictures; 7,795 are matched by a guessed start screen |
| Monochrome and accents | IMPLEMENTED BUT UNVERIFIED: accents as alternates everywhere, monochrome in AXIOM only |
| Calendar and clock | Calendar in AXIOM and launchers that read it; live clock in AXIOM only. IMPLEMENTED BUT UNVERIFIED |
| Icon request, alternates, launcher detection, six wallpapers | IMPLEMENTED BUT UNVERIFIED |
| One source for both products | COMPLETE AND VERIFIED: AXIOM takes the files over byte for byte, checked in its tests |

## 4. AXIOM Shooter

| Requirement | Status |
|---|---|
| Eight enemies, four cores, rifts, chain, near misses, modules | IMPLEMENTED BUT UNVERIFIED: rules tested, frames drawn and looked at, never played |
| Six missions with grades, survival, six lessons, ten feats, local scores | IMPLEMENTED BUT UNVERIFIED |
| Continue a run, controls, graphics levels, display's fastest rate | IMPLEMENTED BUT UNVERIFIED |
| Balance and difficulty | NOT VERIFIED: needs players |
| Sound | Synthesized effects, no music, so no audio focus is taken from the player's own music |

## 5 and 6. Commerce, quality, release

| Requirement | Status |
|---|---|
| Google Play requirements | Checked 2026-12-30: `docs/release/play-store.md` in void.os, void.sys and void.game, with store, privacy and data safety drafts |
| Tests, lint, debug and release builds | COMPLETE AND VERIFIED on the workstation, numbers in the ledger |
| Tests on phones | REQUIRES OWNER ACTION |
| CI | REQUIRES OWNER ACTION: GitHub reports the account locked over billing |
| Signing, Play Console, purchase tests, legal review | REQUIRES OWNER ACTION |

## Phone test by the owner, 2026-12-31

AXIOM 29: page, folder, widget and dock handling, restart, landscape, weather, one-time location, news, reminders and media work. Weather warnings
untested, none was active. The drawer was not smooth and a reminder came late: changed in version 30 on `workspace`, to be retested. Search,
file search, profiles, backup, wallpapers, clock, VOID.SYS in another launcher and the Shooter are still to be tested.

2027-01-01: the owner likes the drawer's transition. Swiping to AXIOM Feed halted: version 31 on `workspace` (`4aaba60`) builds the Feed before the
swipe and rebuilds Home only after it. 291 JVM tests, 0 failed; lint 0 errors. Its smoothness on the phone is still to be confirmed.

## What the owner has to do

1. The three test builds are installed and their icons show (owner, 2026-12-30). Still open: go through "Version 29" in AXIOM's `docs/device-testing.md`. Play the Shooter once.
2. Decide how AXIOM and the Shooter check a purchase: rely on Google Play for a paid app (simple), or its licensing check as well.
3. Decide on nine trademarks in the icon set (F174) and on the contacts widget (F177).
4. Clear the billing lock on GitHub so that checks run again.
5. Create the signing keys and the Play Console account; choose the address for support and the privacy policy.
6. For subscriptions in the ChatGPT page: send OpenAI's form.

### Keys for the BLUX control plane

Do this privately. Nothing from it belongs in a chat, a repository or a shell history.

- [ ] Choose a fresh phrase or command; retire every one that was ever shared in a chat.
- [ ] Make the two Ed25519 keys on hardware or an offline machine.
- [ ] Copy only the public halves to the control plane.
- [ ] Keep the recovery key somewhere else, and test the recovery.
- [ ] On a test instance: sign a resume, revoke a key, stop during a job, restart, roll back.
