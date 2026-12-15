# Tidy

A native macOS menu bar app that cleans up messages before you send them. Select text in any
app, press a global hotkey (default ⌥⌘C), and a floating panel streams a rewritten version from
the AI you chose (Claude, ChatGPT, Gemini or Grok, with your own API key) with word-level changes
highlighted. ⌘↩ pastes it back over the selection.

Production deploy rules are in `AGENTS.md`. Read them before any site deploy.

Owner: Tommy Massaro (product designer / design engineer). He designs desktop-first and cares
about polish; treat UI details as product decisions, not afterthoughts.

**Read `docs/HANDOFF.md` first.** It has current status, the first tasks, and known risks.
`docs/PROJECT-MEMORY.md` has Tommy's working rules, decisions, the current state and open items.

Codex and Claude work on this project in separate worktrees. Read `docs/agent-workflow.md` before making changes.

## Stack

- Mac Swift Package: executable plus shared `TidyCore` library; iOS Xcode project in `iOS/`; **no third-party runtime dependencies**
- AppKit shell (status item, NSPanel, Carbon hotkey) + SwiftUI views hosted inside it
- macOS 14+ (Apple Silicon); `swift-tools-version:5.9`, so it compiles in **Swift 5 language mode**
- One AI at a time over `URLSession.bytes` with SSE streaming (`AI.stream` in `TidyCore/Providers.swift`); its API key in the login Keychain

## Commands

```bash
bash build.sh            # compile (release, arm64), bundle Tidy.app, sign, install to /Applications, launch
bash release.sh 1.4 "- What changed"   # signed + notarized Tidy.zip, tag, GitHub release with those notes
python3 scripts/deploy-production.py --check  # inspect production before a deploy
python3 scripts/deploy-production.py          # guarded production deploy, only after Tommy approves
swift build              # compile only (fast check while iterating)
tail -50 build.log       # build.sh writes all its output here
log stream --predicate 'process == "Tidy"' --level debug   # runtime logs (NSLog)
```

Requires Apple's command line tools (`xcode-select --install`). Full Xcode isn't required.

## Layout

```
Package.swift
build.sh                     build + bundle + sign (Developer ID if present, else ad-hoc) + install
release.sh                   version bump, notarize, tag, `gh release create` with Tidy.zip
site/                        landing page (static HTML, Lens tokens) at tidy-app.tommymassaro.com
wrangler.jsonc               static-assets Cloudflare Worker serving site/; `scripts/deploy-production.py` publishes it
scripts/deploy-production.py guarded production deploy (docs/production-deploy.md, tests/)
.claude/settings.json        hook (scripts/hooks/block-raw-deploy) that refuses a raw `wrangler deploy`
Resources/Info.plist         LSUIElement=true (no Dock icon), bundle id com.tommymassaro.tidy
Resources/AppIcon.png        1024px source; build.sh turns it into AppIcon.icns with sips/iconutil
Sources/Tidy/
  TidyApp.swift              @main entry (String helpers now in TidyCore/Strings.swift)
  AppDelegate.swift          status item + menu, hotkey → trigger(), showSettings → the panel, hidden Edit menu
  HotKey.swift               Shortcut model (Carbon keycodes/modifiers) + HotKeyCenter (RegisterEventHotKey)
  Selection.swift            Accessibility check; copySelection() sends ⌘C; paste() sends ⌘V; clipboard snapshot/restore
  Diff.swift                 Styled (NSAttributedString for the panel; WordDiff is in TidyCore)
  Theme.swift                Lens design tokens: light/dark colors, glass, type metrics (from the UI handoff's CSS)
  Panel.swift                FloatingPanel, PanelController (show/close/replace, key handling, fit-to-content height),
                             PanelModel, PanelView (the Lens design) + small views, ProseView (NSTextView for the text)
  PanelPages.swift           The panel's tabbed Settings page + shared Lens parts (SettingRow, LensField, LensButton…)
  Wordmark.swift             The title bar's logo: the landing page's wordmark, drawn from the SVG's own path data
  SettingsView.swift         The Settings tabs: General, Modes, Voice, History (+ ShortcutRecorder, UpdatesRow)
  SetupView.swift            First-launch setup steps in the panel: key (checked), Accessibility, shortcut, practice run
  Store.swift                Mac Keychain and Store (Mode/HistoryItem now in TidyCore/Models.swift)
  Updater.swift              checks GitHub's latest release daily, downloads Tidy.zip, verifies team Y5V8Y3BH9A, swaps + relaunches
  UpdateWindow.swift         "A new version of Tidy is available." window, laid out like Sparkle's (notes, skip, remind, install)
```

## How a cleanup flows

1. `HotKeyCenter` (Carbon) fires → `AppDelegate.trigger()` records the frontmost app as `source`.
2. `Selection.copySelection()` waits for the hotkey's modifiers to be released, posts ⌘C via
   CGEvent, waits for `NSPasteboard.changeCount` to change, reads the string, then restores the
   user's previous clipboard.
3. `PanelController.show()` resets `PanelModel` and shows a **non-activating** `FloatingPanel`.
   The source app stays the active app, which is what makes paste-back work.
4. `PanelModel.start()` streams from `Claude.stream`; `Prompts.clean(_, streaming: true)` strips
   wrapper tags and fences as text arrives.
5. Text streams into the Final view. When it finishes, Final is editable and Changes shows the diff
   (`Styled.diff`); holding "Original" (or Space on it) shows the draft. Anything typed in the tray's
   one field reworks the version showing and adds a step to the trail (`PanelModel.steps`).
6. ⌘↩ → `PanelModel.commit(.replace)` saves a HistoryItem → `PanelController.replace()` closes the
   panel, makes sure the source app is frontmost, then `Selection.paste()` posts ⌘V and restores the clipboard.

## State & persistence (Store.swift)

| What | Where |
| --- | --- |
| API key (one, for the AI in use) | Keychain, service `com.tommymassaro.tidy`, account `anthropic-api-key`, `openai-api-key`, `gemini-api-key` or `grok-api-key` |
| provider (the AI in use; absent means Claude) | `UserDefaults` (`com.tommymassaro.tidy`) |
| model, shortcut, voiceProfile, useVoice, learnFromEdits, restoreClipboard, voiceUpdatedAt, charLimits, setupDone | `UserDefaults` (`com.tommymassaro.tidy`) |
| autoInstallUpdates, skippedUpdateVersion | `UserDefaults`, owned by `Updater` |
| modes, history (max 500) | JSON in `~/Library/Application Support/Tidy/` |

Voice learning: `HistoryItem.edited` is true when what was sent differs from Claude's suggestion.
`Store.learnVoice()` sends recent edited pairs, recent drafts, and optional pasted samples to Claude
and replaces `voiceProfile` with bullet points. It runs on demand (Settings › Voice) or, when
"Learn my writing style" (`learnFromEdits`) is on, by itself after three new edited sends. When
"Write in my voice" (`useVoice`) is on, the profile is appended to every system prompt.

## Conventions

- Keep **zero dependencies** unless there's a strong reason; ask Tommy before adding one.
- UI/state classes are `@MainActor`. Callbacks from C or AppKit that arrive on the main thread but
  aren't annotated (the Carbon handler, `NSEvent` local monitors) hop over with
  `Task { @MainActor in … }` or `MainActor.assumeIsolated { … }`. Never mutate a captured `var`
  from inside a `Task`; declare it inside the task.
- Callback properties are typed `(@MainActor (…) -> Void)?`.
- Panel keyboard shortcuts live in `PanelController.handleKey` (a local key monitor), not in
  SwiftUI `.keyboardShortcut`. Text views swallow Esc and some ⌘ combos, so the monitor is the
  reliable place. Standard editing (⌘C/V/X/A/Z) is also forwarded there with `NSApp.sendAction`.
- SwiftUI views that are created from another file and have `private` state need an explicit `init`
  (see `PanelView`).
- Use AppKit colors (`NSColor.labelColor`, `.systemRed.withAlphaComponent`) in attributed strings
  so they adapt to light/dark mode automatically.
- Copy in the UI is plain and direct. No exclamation marks, no "Oops".
- Model IDs live only in `Claude.models` (Claude) and `AIProvider.models` (the others, in
  `TidyCore/Providers.swift`). Check current IDs before changing them: https://docs.claude.com,
  developers.openai.com/api/docs/models, ai.google.dev/gemini-api/docs/models, docs.x.ai/developers/models.

## AI providers (Mac)

Tidy writes with **one AI at a time**: Claude, ChatGPT, Gemini or Grok (`AIProvider`), each with the
user's own API key. Tommy chose one over several to keep it simple.

- `Store.provider` is the AI in use. `Store.connect(_:key:)` is the only way it changes: it saves the new key,
  switches, resets the model to that AI's default, then removes the old AI's key from the Keychain. If the
  new key can't be saved, nothing changes. Someone updating has no saved provider, which means Claude, and
  their key and model carry over.
- "Your AI" in Settings › General and setup's first step are the same view, `KeyConnectionEditor`: the AI in
  use with **Change**, which opens the list of four and a key field. A key is checked (`AI.checkKey`, a free
  models request) before it's saved, so a rejected key never replaces a working AI.
- The model menu lists only the AI in use's models. Text goes only to that AI; there's no fallback to another.
- Wire formats (`AI.request`, `TextStreamDecoder`): ChatGPT and Grok use the Responses API with `store: false`
  (both keep responses 30 days otherwise); Gemini uses its OpenAI-compatible chat completions endpoint. The
  decoder accepts both Responses events and chat-completions chunks. Each model gets the lowest thinking
  setting it accepts (`AIProvider.effort`), so rewrites stay quick. Claude still goes through `Claude.stream`.
- Gemini's free tier lets Google use the text and have people review it, and its terms require the paid tier
  for apps offered in the EEA, UK and Switzerland. Tidy can't tell a free key from a paid one, so the notice
  shows for every Gemini key.
- The UI says "Grok", never a company name: xAI's own docs mix "xAI" and "SpaceXSI".
- The iPhone app still uses Claude only (`Claude` and `RewriteSession` in TidyCore are unchanged).
- **Not yet tested with real ChatGPT, Gemini or Grok keys.** The request shapes are unit-tested against the
  companies' docs, some of which were incomplete (Grok's streaming events, Gemini's output limit).

## Gotchas

- **Signing:** `build.sh` signs with Tommy's "Developer ID Application: Thomas Massaro (Y5V8Y3BH9A)",
  so the Accessibility grant and Keychain access survive rebuilds. On a Mac without that certificate it
  falls back to ad-hoc signing, which gives every build a new signature; then it runs
  `tccutil reset Accessibility com.tommymassaro.tidy` so macOS asks again cleanly.
- The repo is **public** (github.com/tmass1/tidy). Don't commit keys, personal data or private notes.
- Notarization needs a keychain profile named `tidy-notary` (see the top of `release.sh`); only Tommy can create it.
- `RegisterEventHotKey` fails if another app already owns the combo (Tommy's old Hammerspoon
  script used ⌥⌘C; it's commented out in `~/.hammerspoon/init.lua`). `Store.hotKeyRegistered`
  drives a warning in Settings.
- ⌘C/⌘V are posted to the physical C and V keys (`kVK_ANSI_*`), which is wrong on non-QWERTY layouts.
- The app has no visible main menu, but `AppDelegate.installMainMenu()` must stay: it's what gives
  text fields their Edit commands.
- Don't make the panel activating. A normal activating window breaks returning focus to the source app.
- **Updates** don't use Sparkle (Tommy decided against the dependency and the download size). `Updater` reads
  GitHub's latest release; the release body's "- " bullets are the update window's notes, so `release.sh` takes
  written notes (default: app commit subjects since the last tag, not site/docs). A daily check opens the window
  without activating Tidy, and waits while the panel is open; the menu's "Update to Tidy X…" opens it activated.
  Skip only stops the automatic window for that version. Auto-install installs silently once the panel closes.

## Panel design (Lens)

The panel implements the approved **Lens** design (light and dark, subtle glass). The source of truth is
the design handoff package (`Tidy-UI-Claude-Handoff`: `screenshots/lens-*.png`, `source/latest/styles.css`,
`glass-finish.css`). Margin and Compare in that package are alternatives, not built.

- CSS px map 1:1 to points. Colors live only in `Theme`; don't hardcode new ones in views.
- CSS gives text a 1.5x line box; `lineBox(_:)` reproduces it. Without it rows come out short.
- The panel is borderless (24 pt corners, glass in `Glass`), 602 pt wide, and its height follows the
  content (`PanelHeightKey` → `PanelController.fit`), growing downward with the top edge fixed.
- The text is an NSTextView (`ProseView`), not TextEditor, so line height, tracking and the diff's
  rounded highlights (`HighlightLayoutManager`) match the design.
- Reduce Transparency swaps the glass for an opaque surface.
- The title bar's logo (`Wordmark`, 54 × 30 pt) is the landing page's wordmark, not text: `Wordmark.swift` holds
  the same outlines as `site/assets/tidy-app-wordmark.svg`, in `Theme.ink` with the dot in `Theme.brandDot`. A test
  fails if the two drift apart, so a new logo means updating both (and the `-dark` SVG) together.
- **All settings live in the panel**, on one Settings page with tabs: General, Modes, Voice, History
  (`PanelModel.page == .settings`, tab in `Store.settingsTab`). There is no separate Settings window.
  The sliders icon opens General, the clock icon opens History, and either toggles back to the text.
  The menu bar's Settings… / History… / Check for Updates…, ⌘, and first launch (no API key) all call
  `PanelController.showSettings`, which opens the panel there. Esc steps back (history entry → list →
  text → closed). There's no mock for the tabs, so they're built from the panel's parts (`SettingRow`,
  `CheckboxRow`, `LensField`, `LensButton`, `SmallButton`). Modes and History drill in (list → item) to
  fit the 602 pt width. Clicking outside the panel doesn't close it while Settings is showing.
- **Setup** is a third page (`PanelModel.page == .setup`, step in `setupStep`), opened on first launch while
  `Store.setupDone` is false and from General › More options › Review setup. Four named steps:
  Connection, Selection access, Shortcut, Start writing. Connection and General reuse `KeyConnectionEditor`;
  keys are validated with a free models request to the chosen AI, then saved with checked Keychain update/add operations.
  Success remains visible until Continue. Accessibility polls its current state but waits for Continue.
  The last step offers Start writing (closes setup) or Rewrite sample (a clearly labeled live API call).
  While setup is open, the hotkey still advances the shortcut step and runs the sample on the final step.
  Esc steps back, then closes. While recording a shortcut, the recorder owns keyboard events and Esc only
  cancels recording. Panel close ends recording. The sample label remains after completion; Exit sample clears it.
- General shows readiness only when key, Accessibility and shortcut are available; a saved key gets a
  deliberate Change key action. Maintenance/preferences are under More options. Panel close explicitly
  cancels the shared connection lifecycle, including checks whose underlying request completes late.
- `scripts/build-desktop-preview.sh` builds a separate DEBUG-only `build/Tidy Preview.app` with a distinct
  bundle ID, temporary settings/files, no Keychain access, no global hotkey registration, and a recorded
  rewrite transport. Voice learning is blocked in that preview. It does not install over Tidy. The preview
  bundle always takes the isolated startup path; `--setup` and `--disconnected` choose alternate states.
- **Control tray** (the bottom of the editor): mode chips stay on their own row above it; inside it are
  the trail of steps (only once there's a change), the one text field (`Theme.well`), and the status line
  with Replace. A mode run starts a new trail; each typed change adds a step built on the version showing
  (`PanelModel.record`); clicking a step goes back to it (`goToStep`) and later steps drop off on the next
  change; the bookmark saves the steps up to the current one as a mode (`saveStepsAsMode`). Trails longer
  than five collapse to first › … › last three. This came from the "V4" mock on the design canvas.
- Character limit: click the count in the status line to set "Max characters" for the current app
  (`Store.charLimits`, keyed by bundle id). With a limit the count reads "164 / 300 characters" (red when
  over), `Prompts.user` tells Claude it's a hard limit, and setting a limit below the current result
  reruns it. Esc cancels the field.
- `HighlightLayoutManager` only tightens backgrounds that come from the text's own `.backgroundColor`
  (the diff). Text selection must stay a normal contiguous block.
- Closing: Esc, ⌘W, ⌥⌘C again, the × in the title bar, or a click anywhere outside the panel (a
  global mouse monitor, installed only while the panel is open). The × isn't in the Lens mock; it
  was added at Tommy's request.

## Landing page (keep it in step with the app)

- `site/index.html` is **light only** (no dark-mode styles), except the footer (`.site-foot`), which uses the
  app's dark `Theme` colors scoped to itself and has the Tidy UI banner. Headlines use Newsreader, self-hosted in
  `site/assets/fonts/` (OFL); everything else is the system font, like the app.
- `site/privacy.html`, `terms.html` and `setup.html` are the reading pages, served at `/privacy`, `/terms` and
  `/setup`, modeled on Mark's. They share `assets/page.css` and `assets/page.js`. **They state facts about the app
  and site, so keep them true:** a change to what the app sends or stores, its settings, its messages or the site's
  analytics updates them and their "Last updated" date in the same change, along with the home page's "Every
  connection Tidy makes" table.
- Third-party requests: PostHog (`assets/analytics.js`, loaded by the home page and setup guide, cookie-free like
  Mark's: `persistence: "memory"`) and the Web Analytics script Cloudflare adds to pages as it serves them.
- Below everything is the shared **signature bar** (`<tommy-signature appearance="light" current-product="tidy">`,
  `site/signature/`), the same one as Tidy UI's site. Don't edit `signature.js`; copy in a new version of the
  whole folder when there is one. Its Inter is also declared in the page's own `@font-face`, because Chrome
  ignores fonts declared inside a shadow root. The component pins itself to the window; Tommy wants it at the
  end of the page instead, so `tommy-signature { transform: translateZ(0) }` makes the element the containing
  block for its fixed footer and the bar fills the 52 pt the element reserves after `.site-foot`.
- The hero (`.demo`) is a hand-built HTML copy of the panel, animated by a small inline script: select a
  draft, ⌥⌘C, the cleanup streams in, Changes, a typed change with the trail, ⌘↩ replaces. Its colors
  are the `Theme` tokens (light) copied into the page's `:root`; its metrics come from `Panel.swift`.
  The captions under it (`.steps-live`) light up from the demo's `phase` events, so a new or reordered
  step in the script needs its caption updated too.
  The six "details" cards each show a small looping copy of part of the app (the trail and field, the voice
  profile, the character-limit meter, History search, Original, the menu bar menu in its real item order); they
  are pure CSS keyframes that run only while on screen.
  Other sections also echo the app: the mode names and ⌘ numbers, the diff colors, "Ready to replace ·
  N words", the trail, the Original button, the menu bar's "Update to Tidy X…".
- **Any change to the panel's UI or copy updates the site in the same change.** That covers layout,
  tokens, labels, placeholders, status lines and modes in `Panel.swift`, `PanelPages.swift`, `Theme.swift`
  and `Store.swift`. Update the demo's markup, styles and script and the sections that echo the app,
  re-render `assets/hero-light.png` (the og:image), then use the guarded production command in `AGENTS.md` after Tommy approves.
- With reduced motion (or no JavaScript) the demo shows its static finished frame, so the markup's
  default state must stay a complete, correct panel.

## iOS companion (prototype)

`iOS/TidyMobile.xcodeproj` contains the SwiftUI companion and a text Share extension. Its targets
use the same `TidyCore` library as the Mac executable. `Sources/TidyCore` owns `Models.swift`,
`Prompts.swift`, `Claude.swift`, `Providers.swift` (the Mac's other AIs), `WordDiff.swift`, `Strings.swift`, plus the mobile rewrite lifecycle,
strict stream parser and validated mode-file transfer. The extraction retains Mac storage contracts; desktop setup refinements are documented in `docs/mac/SETUP-AUDIT.md`.

Read `iOS/README.md`, `docs/ios/AUDIT.md`, and `docs/ios/VERIFICATION.md` before extending mobile.
The iOS App Group and Keychain group are device-local sharing, not cross-device sync. Preview
transport is DEBUG-only and visibly labeled. No provider key is bundled; no Mac key is migrated.
Do not run build.sh for iOS work (it installs and launches the Mac app). Use `swift test`, then
Xcode's TidyMobile scheme. Keep the companion distinct from the unrelated Tidy UI design-system site.
