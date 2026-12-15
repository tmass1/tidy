# Tidy: project memory

_Last updated 15 December 2026._

This file holds what a Claude session needs to know about Tidy beyond the code, so a Claude Project
on claude.ai/code (or any new session) starts with the same rules, decisions and history as the
sessions that built it. Read it together with:

- `CLAUDE.md`: how the app and the site work (architecture, conventions, gotchas)
- `AGENTS.md` and `docs/production-deploy.md`: how the site is deployed
- `docs/agent-workflow.md`: how Claude and Codex share the repository
- `docs/HANDOFF.md`: product history, decisions and the QA checklist

The repository is **public**. Nothing in this file is secret, and nothing secret should be added to it.

## Working with Tommy

Tommy Massaro owns Tidy. Tommy is a product designer and design engineer, still getting used to Git,
branches and agents.

- **Explain in plain language.** Keep Tommy oriented, and flag anything that needs a decision.
- **Design and copy are product decisions.** Ask before changing how something looks or what it says,
  beyond fixing what's clearly broken. UI copy is plain and direct, with no exclamation marks.
- **Check in first.** Before the first task that changes files, after a break, after another session
  merged work, or on "check in", report one short line each, and change nothing yet:
  1. project, folder and branch, and which branch releases come from (`main`)
  2. uncommitted changes
  3. whether the branch is behind `main` or GitHub (fetch first; offer a fast-forward and wait for a yes)
  4. whether another session's folder has uncommitted work or recent commits in the files the task touches (look only)
  5. whether the tools are installed and the tests pass
  6. whether there's a production deploy check (there is: `scripts/deploy-production.py`)
- **Stay in your own folder and branch.** Never change branches, edit, clean, reset or stash in another
  session's folder. Explain the risk and ask first before anything that could lose work.
- **Commit only when asked.** When a task is done and tested, ask whether to commit it.
- **End every task with a report:**
  - what changed
  - what's committed and what isn't
  - whether it's pushed or only on one computer
  - whether anything was deployed
  - what's left for Tommy
- **Then "Where we stand":** what's live, what's done but not live, what's waiting and on whom. Finish
  with one recommended next step as a single question Tommy can answer in a word. Ask one thing at a
  time, and don't let an unanswered question get buried.
- **Keep `docs/HANDOFF.md` current** as work lands.

## Deploying and releasing

- **Ask for the target first.** Before any deploy, ask which target (production is the only one) and
  wait for the answer. An approval covers one deploy only.
- **Deploy only through the check.** Run `python3 scripts/deploy-production.py --check`, show Tommy the
  complete output (what the deploy adds, the reminders), and then, after a yes, run
  `python3 scripts/deploy-production.py --yes`. Never run `wrangler deploy` directly, and never work
  around a stop: fix its cause, usually by merging the branch that holds the live commit.
- **Never deploy from a branch that's missing live work.** After a deploy from a side branch, remind
  Tommy to merge it into `main`.
- **The check verifies the live site afterwards.** It retries for up to 90 seconds, because Cloudflare
  takes a moment to serve a new version everywhere. It prints the rollback command before deploying.
- **Releases:** `bash release.sh <version> "<notes>"` bumps the version, builds, notarizes, tags and
  publishes `Tidy.zip` on GitHub. Its "- " bullets become the in-app update window's notes. Only Tommy
  asks for a release.
- **`bash build.sh`** replaces `/Applications/Tidy.app` and launches it. Ask before running it, because
  another agent may be using the installed app.
- **When the panel's UI or copy changes,** the landing page changes in the same commit (see `CLAUDE.md`,
  "Landing page").

## Settings in this repository

- **`.claude/settings.json`:** a PreToolUse hook (`scripts/hooks/block-raw-deploy`) that refuses a raw
  `wrangler deploy`, `publish` or `versions deploy` and points to the deploy check. It allows
  `--dry-run`, `rollback`, `dev` and read-only commands. A command that merely contains that text (for
  example inside a heredoc) can be refused too: write such text with a script file instead.
- **`.claude/launch.json`:** the `site` preview, `npx wrangler dev --port 5261 --compatibility-date
  2026-04-08`. Claude previews on 5261 and Codex on 5260. The older compatibility date is needed
  because the installed Wrangler is older than the date in `wrangler.jsonc`.
- **Commits:** author email `5264968+tmass1@users.noreply.github.com`. End messages with the
  `Co-Authored-By` line for the model in use.
- **Checks:** `swift build` while iterating; `swift test` (Swift tests) and
  `python3 -m unittest discover -s tests` (deploy check and hook tests) before handing off.

## Where things run

- **Tommy's Mac** holds three checkouts in `~/Dropbox/Claude/`:
  - `Tidy`: the original, always on `main`, Tommy's own. Agents don't edit there.
  - `Tidy-workspaces/claude`: Claude's worktree.
  - `Tidy-workspaces/codex`: Codex's worktree, on `codex/ios-companion`. Read only for Claude.
- **Codex** owns merging into `main` unless Tommy says otherwise. Don't push `main` unless Tommy asks.
- **Only Tommy's Mac** has the Developer ID certificate, the `tidy-notary` profile, the Cloudflare login
  and the installed app. A cloud session can edit, test on Linux where it can, and open pull requests,
  but it can't build the Mac app, release, deploy the site or test the app on screen.

## Decisions made

- **Separate projects.** Tidy (this app) and Tidy UI (the design-system site) are separate repositories.
  The `logo/` files stay where they are.
- **One AI at a time.** Tidy writes with Claude, ChatGPT, Gemini or Grok, using the user's own key.
  Tommy chose one at a time over several keys to keep it simple. Switching removes the old key.
- **No Sparkle.** Updates come from GitHub releases through Tidy's own `Updater`.
- **Zero dependencies** unless Tommy agrees to one.
- **The panel's logo is the landing page's wordmark.** `Wordmark.swift` holds the same outlines as
  `site/assets/tidy-app-wordmark.svg`, and a test fails if they drift apart.
- **Reading pages.** `/privacy`, `/terms` and `/setup` follow the model of Mark's site. They state facts
  about the app, so a change to what the app sends or stores updates them and their "Last updated" date.
- **Analytics.** The site uses PostHog cookie-free (`persistence: "memory"`). Cloudflare adds its own Web
  Analytics script. The app has no analytics.
- **The hero has no "View the source" link** (removed at Tommy's request).

## Current state (15 December 2026)

- **App:** Tidy 1.4 is released (tag `v1.4`, notarized). It adds the choice of four AIs and the new
  panel logo. ChatGPT is confirmed working on Tommy's Mac.
- **Site:** live at https://tidy-app.tommymassaro.com from commit `a45516b` (branch
  `claude/visit-time`, now merged into `main`). It shows 1.4 and the four-AI wording, and counts time on
  page by way of tommymassaro.com.
- **Branches:** `main` is at `a45516b`. Codex's `codex/ios-companion` is behind `main`. Old branches
  still on GitHub: `claude/ai-providers`, `claude/visit-time`, `claude/subdomain-analytics` (all merged)
  and `cabin-desk` (old, unmerged).

## Open items

- **Test Gemini and Grok with real keys.** Grok's streaming events and Gemini's output limit came from
  incomplete documentation.
- **Model choices to decide:** the default model for each AI (balanced or fastest), and whether the
  "fastest / balanced / most careful" labels hold up when measured.
- **The Gemini notice:** decide its tone ("Free keys aren't private…").
- **Legal review:** have the Privacy and Terms wording and Google's Gemini terms reviewed.
- **iPhone app:** it still uses Claude only and shows a text "tidy" logo. Decide whether it gets the
  same choice of AI.
- **Smaller items:**
  - The menu bar icon is still the wand.
  - The design canvas ("Tidy AI models") shows the old text wordmark.
  - Codex should merge `main` into `codex/ios-companion`.
- **Housekeeping:**
  - `docs/agent-workflow.md` names local folder paths in a public repo.
  - Codex's old worktree in `~/.codex/worktrees/` has uncommitted files.
- **Release notes:** the site changes since 1.4 have none yet.

## Lessons learned

- **Test folders.** macOS ignores case, so `Tests/` (Swift) and `tests/` (Python) are one folder on disk
  but two in Git. `git add Tests/…` can silently skip a new Swift test file. Stage it with
  `git update-index --add --cacheinfo 100644,$(git hash-object -w tests/<path>),Tests/<path>` and check
  with `git status`.
- **Cloudflare's script.** Cloudflare injects its analytics script into served HTML, so compare live
  pages with that script stripped.
- **Privacy while testing.** Never read cookie values or print keys while testing, even on localhost.
  Check that a Keychain item exists without printing it.
