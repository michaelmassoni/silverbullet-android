# Roadmap

Ideas for making the app better than the SilverBullet PWA. Brainstormed 2026-11-05.

## Done (v0.2.0, 2026-11-05)

- **Bottom bar** (ideas 1 and 3) with per-entry toggles in settings, plus the **settings shortcut**
  (idea 2, as an optional bar entry). Theme-matched bars (idea 11) came along with it.
- **Formatting row** (idea 9): no custom bar needed. SilverBullet already ships a context-aware
  keyboard bar; it was hidden because WebView's `navigator.virtualKeyboard` always reports height 0.
  `assets/bridge.js` replaces it with a stand-in fed the real IME height from Android.
- **Command bridge answered:** `window.client` exposes `runCommandByName`, `startCommandPalette`,
  `startPageNavigate`, `openNavigatorView`, `navigate`; panels close with
  `client.ui.viewDispatch({type: "hide-panel", id: "modal"})`. Command names come from
  `client.ui.viewState.commands` (a Map). Internal API, so re-test after SilverBullet upgrades.
- **First-run sidebar quirk** worked around: the bar's sidebar button opens the view the space
  docks on the left (`view.defaults` with `dock = "lhs"`) when SilverBullet's own toggle is missing.

## Done (v0.3.0, 2026-11-05)

- New bar defaults: sidebar, back, home, search, journal, settings. New entries: open page,
  run command (renamed from command palette), read-only toggle with lit state.
- Setting to hide SilverBullet's top-right `actionButtons` (on by default, CSS class on `<html>`).
- Bugs fixed: Back used a synthetic Escape keydown to close pickers, which made SilverBullet think
  a hardware keyboard was attached and dock its keyboard bar permanently. Never synthesise key
  events; close via `.sb-nav-close`, `viewDispatch` hide-* actions, or Cancel buttons. Back could
  also return to the `/.auth` login page; history is now cleared after sign-in. Bar hidden on the
  login page.

## Fixed after v0.3.0

- Sidebar on phones had no backdrop: a tap beside it focused the note (keyboard opened) while the
  sidebar stayed open. `bridge.js` now treats it like an Android drawer: the first tap outside
  closes it and the whole gesture (touch/pointer/mouse/click) is swallowed. Only when
  SilverBullet's mobile dock button is visible (narrow screens), and not over modals.

## Done (v0.4.0, 2026-11-05)

- Settings rebuilt as a full-screen Material 3 / AndroidX Preference screen (dynamic colour on
  Android 12+): Server, Quick capture, Bottom bar, Bottom bar buttons, About. Text settings use
  `MaterialAlertDialogBuilder` (Preference's own dialogs are the old square style). Bar switches
  are generated from `BarItem` so labels/defaults never drift.

## Done (v0.5.0, 2026-11-28)

- **SilverBullet 3 only** (2.x users stay on v0.4.1). Setup reads `X-Server-Version` from `/.ping`
  and refuses servers below 3. Quick capture matches writes on `X-SilverBullet-Revision`: 3.0's
  ETag (`sha256-typed:`) never satisfies If-Match, so captures failed with 412. The sidebar
  fallback runs "Navigate: Tree" (`std.spaceTree` comes up empty in 3.0). API tokens come from the
  Dashboard (Users → account → API tokens), not `SB_AUTH_TOKEN`.
- Lost session (expired, or every session after a v2→3 server migration): SilverBullet alerts
  "You are not authenticated" once per failing request before it goes to `/.auth`. `onJsAlert`
  now confirms those silently.
- Checked on 3.0.1: spaces at a URL prefix (`https://host/notes`), offline reload, read-only,
  command palette, markup bar (`markupBar.mobile`; `keyboardBar` is deprecated), top-actions hiding.

## Follow-ups noticed

- Search opens without the keyboard; you have to tap the field first.
- Bar entries can be toggled but not reordered.
- Test on newer WebViews that the keyboard height isn't applied twice (emulator had WebView 124).


## How each idea would be built

- **Native:** Android code. Robust, works with any server, unaffected by SilverBullet updates.
- **Injected:** CSS/JS the app adds to the SilverBullet page. Quick, but it relies on SilverBullet's
  internal element names (`#sb-top`, `.sb-mobile-dock-button`, …), so an update can break it.
- **Bridge:** native buttons that run SilverBullet commands via `window.client` (see "Done" above;
  implemented in `assets/bridge.js`).

## Known quirk: sidebar button missing on first run

The top-left sidebar button (`sb-mobile-dock-button`) only renders once a view is docked on the left
(`Mo("lhs")` in `client.js`) and the screen is under 600px wide. On a fresh install it didn't
appear until **Navigate: Folder Tree** was run once from the command palette. It isn't caused by
the app: the client code has no standalone/mobile condition for it. Fix idea: have the app open the
tree view once on first launch.

Related finding: SilverBullet decides "standalone" with `matchMedia("(display-mode: browser)")`. A
WebView always reports `browser`, so any `actionButtons` entry marked `standalone = true` is hidden
in the app. None are used today, but keep it in mind.

## Ideas

### Toolbar, settings and search
1. **Bottom action bar** (native + bridge). A thumb-reach bar, suggested order:
   sidebar · search · journal · capture · ☰. Native beats moving SilverBullet's top bar with CSS.
   Hide it while the keyboard is open.
2. **Settings inside the app** (native). Reachable from the bar or a long-press, not just the
   launcher menu. Server, capture page, token, appearance, bar layout, pending-captures view.
3. **Search button** (bridge). Opens Silversearch if installed, otherwise SilverBullet's page
   picker. Plus a "Search notes" launcher shortcut.

### Things a PWA can't do
4. **Richer quick capture** (native)
   - Voice dictation into a bullet.
   - Photo/file: share an image from the gallery or take a photo; upload it into the space via
     `PUT /.fs/…` and embed it on today's page.
   - Task mode toggle: save the line as `* [ ]`.
   - Target picker in the dialog (Journal, Inbox, a recent page).
5. **Home-screen widgets** (native). Today's journal, a pinned page, or open tasks, read via
   `GET /.fs/…`, cached offline. Tapping opens that page.
6. **Pin a page to the home screen** (native + bridge). Pinned shortcuts plus recent pages in
   the launcher's long-press menu.
7. **Task reminders** (native). Notifications for tasks with due dates. Most valuable, hardest
   (needs to read and parse tasks from the space). A separate project.
8. **Fingerprint/face unlock** (native). Optional app lock.

### Polish
9. **Formatting row above the keyboard** (injected or native). Bullets, checkboxes, `[[link]]`,
   indent and outdent. SilverBullet has a basic `keyboardBar` option; this would be phone-tuned.
10. **Gestures** (injected). Edge-swipe opens the tree; swipe back through page history.
11. **Theme matching** (injected). Status and navigation bars take SilverBullet's colours and
    dark mode.
12. **Native sync indicator.** "Offline · 3 changes waiting" instead of just the yellow bar.

## Suggested order
1. Bottom bar + search + settings (1–3), plus the first-run tree fix. Builds the command bridge
   that most other ideas reuse.
2. Formatting row (9).
3. Capture upgrades (4), voice and photo first.
4. Widgets and pinned pages (5, 6).
5. Later: reminders (7).

Next up: pick from the remaining ideas below.

## Distribution and listings (checked 2026-11-05)

| Where | Status | When |
|-------|--------|------|
| GitHub topics, description, social preview | Topics/description set; preview image is `docs/social-preview.png` (upload by hand: repo Settings → General → Social preview) | Now |
| SilverBullet forum | Reply in "Are Android/iOS apps still planned?" + an announcement post | Now |
| AlternativeTo | Manual listing (alternative to Obsidian mobile, Logseq) | Now |
| r/selfhosted, r/PKMS, r/androidapps, Fediverse | Check each subreddit's self-promotion rules first | With a release worth showing |
| F-Droid | Requires 3+ months of active development | From ~Feb 2027 |
| Obtainium apps catalogue | Requires 35+ GitHub stars and a repo 4+ months old | From ~Mar 2027, if 35 stars |
| IzzyOnDroid | **Not eligible:** policy rejects apps fully or partly generated by AI | — |

**F-Droid prerequisites:** F-Droid builds from source and its update checker reads `versionName` /
`versionCode` from `app/build.gradle`. Ours are computed from `-PversionName`, so before submitting,
switch to literal values in `build.gradle`, bumped in the commit that gets tagged (CI can keep passing
`-PversionName`, or drop it). Be upfront in the merge request that the code was written with AI
assistance: F-Droid's generative-AI policy is still being decided (gitlab.com/fdroid/admin work item
699) and reviewers will ask. Submission: fork gitlab.com/fdroid/fdroiddata, add
`metadata/io.github.michaelmassoni.silverbullet.yml`, commit "New App: io.github.michaelmassoni.silverbullet",
open a merge request. Draft (adjust the Builds entry to the release being submitted):

```yaml
Categories:
  - Writing
License: MIT
AuthorName: Michael Massoni
SourceCode: https://github.com/michaelmassoni/silverbullet-android
IssueTracker: https://github.com/michaelmassoni/silverbullet-android/issues
Changelog: https://github.com/michaelmassoni/silverbullet-android/releases

AutoName: SilverBullet

RepoType: git
Repo: https://github.com/michaelmassoni/silverbullet-android.git

Builds:
  - versionName: 0.5.0
    versionCode: 500
    commit: v0.5.0
    subdir: app
    gradle:
      - yes

AutoUpdateMode: Version
UpdateCheckMode: Tags
CurrentVersion: 0.5.0
CurrentVersionCode: 500
```

The fastlane metadata (`fastlane/metadata/android/en-US/`) is what F-Droid shows: keep the
screenshots current and add `changelogs/<versionCode>.txt` for every release.

**Obtainium catalogue:** PR to github.com/ImranR98/apps.obtainium.imranr.dev adding
`public/data/apps/simple/io.github.michaelmassoni.silverbullet.json`:
`{"id":"io.github.michaelmassoni.silverbullet","url":"https://github.com/michaelmassoni/silverbullet-android","author":"michaelmassoni","name":"SilverBullet for Android"}`
