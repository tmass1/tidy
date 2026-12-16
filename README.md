# Tidy

Clean up any message before you send it. Select text in any app, press **⌥⌘C**, and a panel
streams a cleaned-up version from the AI you chose (Claude, ChatGPT, Gemini or Grok) with the changes highlighted. **⌘↩** puts it back
in place of your selection.

**Download:** https://tidy-app.tommymassaro.com (macOS 14+, Apple Silicon). Tidy updates itself from
the [latest release](https://github.com/tmass1/tidy/releases/latest).

## Build & install from source

1. Install Apple's command line tools if you don't have them: `xcode-select --install`
2. In this folder: `bash build.sh`
   It compiles, installs to /Applications, and opens Tidy (the ✨ wand in your menu bar).
3. In setup or Settings, choose your AI (Claude, ChatGPT, Gemini or Grok) and connect its API key. Tidy uses one AI at a time and checks the key before saving; **Change** switches to another. Setup links to where each key is created.
4. Allow Tidy under System Settings › Privacy & Security › Accessibility.

With a Developer ID certificate in your keychain, `build.sh` signs with it and the Accessibility
grant survives rebuilds. Without one it signs ad-hoc, and macOS asks for Accessibility again after
every rebuild.

## Releasing

`bash release.sh 1.1` bumps the version, builds a signed and notarized `Tidy.zip`, tags `v1.1` and
publishes a GitHub release. The app's updater and the landing page's Download button both use the
latest release. See the top of `release.sh` for the one-time notarization setup.

The landing page lives in `site/` and is served at https://tidy-app.tommymassaro.com by a static-assets
Cloudflare Worker (`wrangler.jsonc`), like the other tommymassaro.com sites. Publish changes with
`python3 scripts/deploy-production.py` (run it with `--check` first), which makes sure nothing already
live is left out; see `docs/production-deploy.md`.

## In the panel

| Key | Does |
| --- | --- |
| ⌘↩ | Replace your selection (or paste into the app you came from) |
| ⌘⇧C | Copy the result |
| ⌘1–9 | Switch mode and rerun |
| ⌘R | Run again |
| ⌘D | Toggle Changes / Final (edit in Final) |
| ↩ in the tweak field | Rework the result: "warmer close", "mention Friday" |
| esc | Cancel |

## Files

- Settings & voice profile: `defaults read com.tommymassaro.tidy`
- Modes and history: `~/Library/Application Support/Tidy/`
- API key: your login Keychain (service `com.tommymassaro.tidy`)

## How this repo is worked on

Tidy is built with AI coding agents (Claude Code and Codex) working alongside me. `CLAUDE.md`,
`AGENTS.md` and the notes in `docs/` (`HANDOFF.md`, `PROJECT-MEMORY.md`, `agent-workflow.md` and the
dated plans) are their working memory: decisions, current state and the rules they follow. They are
kept in the repo on purpose, so every session starts from the same page.

## iPhone companion prototype

The native SwiftUI app and text Share extension live in [iOS/](iOS/README.md). Open
`iOS/TidyMobile.xcodeproj` and run the TidyMobile scheme. A labeled sample preview works without
an API key; live use retains the Mac app’s personal Anthropic key model. Shared prompts, modes,
streaming and word diff now live in `Sources/TidyCore`, used by both platforms.

See the [source audit](docs/ios/AUDIT.md) and [verification report](docs/ios/VERIFICATION.md).
iOS settings are shared locally with its extension; automatic Mac/iPhone synchronization is not implemented.

## Desktop design preview

`bash scripts/build-desktop-preview.sh` builds `build/Tidy Preview.app` without installing over Tidy.
Open that app to try the revised Settings and setup. Its app menu offers Settings, Setup walkthrough,
Recorded sample and Toggle appearance. Data is temporary and rewrites are recorded; no API requests
or real Keychain access occur. The regular app’s sample remains a live API rewrite and is labeled accordingly.
Run `swift test` for the shared and Mac regression suites. See `docs/mac/SETUP-AUDIT.md` for the audit.

## License

MIT (see `LICENSE`). The fonts keep their own licenses (`site/assets/fonts/OFL.txt`).
`site/signature/` is Tommy's shared signature bar and isn't covered by the MIT License: its product
names, icons and wordmark stay his, and Inter has its own license (`assets/INTER-LICENSE.txt` there).
