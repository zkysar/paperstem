# Paperstem

Notes for Claude — kept terse. Read [README.md](README.md) for product context.

## Architecture in one paragraph

Two-process app. **Hono server** ([src/server/](src/server/)) on default port `8787` serves the API and, in prod, the built client. Storage: **SQLite** at `./dev.sqlite` (path overridable via `DATABASE_PATH`), audio under `$PAPERSTEM_AUDIO_ROOT` (a Fly volume in production, a local folder in dev). **Vite + React** ([src/client/](src/client/)) on default port `5173`, proxies `/api/*` and `/auth/callback` to the API. Magic-link auth → DB-backed sessions in a cookie. Tests: `vitest`, split into client + server projects. A `/ws/presence` WebSocket endpoint (via `@hono/node-ws`) carries Google-Docs-style project presence with an in-memory registry — no DB writes; see [docs/superpowers/specs/2026-05-16-project-presence-design.md](docs/superpowers/specs/2026-05-16-project-presence-design.md).

## Running locally

```bash
npm run dev
```

That's it. The launcher ([bin/dev.ts](bin/dev.ts)) picks two free ports from the OS, wires them through env, and spawns both the API server and Vite. **Each invocation gets fresh random ports**, so multiple worktrees can run side-by-side without collision and without a port-offset convention to remember. The first lines of output are:

```
  paperstem dev
    UI:  http://localhost:58679
    API: http://localhost:58678
```

Open the UI URL the launcher prints. Don't hardcode `5173` or `8787` in your head — read the printed URLs each time.

`with-secrets.sh` runs in front of the launcher and pulls `GMAIL_*` from macOS Keychain, so secrets never live in env files or shell history.

The relevant env knobs (set automatically by the launcher; only override if you want a fixed port):

| Var | What it does |
|---|---|
| `PORT` | Hono API listen port |
| `PAPERSTEM_VITE_PORT` | Vite dev server port |
| `PAPERSTEM_API_PORT` | Where Vite's `/api` and `/auth/callback` proxy points (must match `PORT`) |
| `PAPERSTEM_AUDIO_ROOT` | Root directory for audio storage (defaults to `${cwd}/audio-dev`) |

`npm run dev:client` and `npm run dev:server` are still available for running one process in isolation.

### Sharing state with the main checkout

A worktree by default uses `./dev.sqlite` (its own empty DB). To share users/sessions/projects with the main checkout, point at its DB:

```bash
DATABASE_PATH=/Users/zachkysar/projects/apps/paperstem/dev.sqlite ...
```

The session cookie survives a server restart because sessions are DB-backed.

### Skipping the magic-link flow in dev

`npm run dev` defaults `PAPERSTEM_DEV_AUTO_LOGIN` to `dev@paperstem.local`, so
the launcher always prints a `Dev login:` URL under the UI/API lines and the
client auto-follows it on first load (via `devLoginUrl` in `/api/me`). Open the
UI and you're logged in — no magic link, no manual curl. To use a different
identity, set the env var to that email; to disable, set it to empty
(`PAPERSTEM_DEV_AUTO_LOGIN= npm run dev`). The route is only registered when
`NODE_ENV !== 'production'` and the env var is non-empty.

## Audio storage

Audio lives on the local filesystem under `$PAPERSTEM_AUDIO_ROOT`. In production this is a Fly volume mounted into the container; in dev `npm run dev` defaults the var to `${cwd}/audio-dev` (and `mkdir -p`s it). The launcher prints `Audio: <path>` in its header. All storage ops (`createFolder`, `uploadFile`, `getFile`, `listFolder`, `find*`, `deleteFile`, `updateFile`) read/write under that root. IDs are bare `base64url(relpath)`. HTTP Range is honored, so audio seeking works.

## Verifying changes

- `npx vitest run` — all 93+ tests, ~3s.
- `npx tsc --noEmit` — typecheck.
- For UI changes, refresh http://localhost:<vite-port> and exercise the feature. Don't claim a UI fix is done without loading it in a browser. **Check the mobile viewport too** — resize to a phone width (~390px) or use the browser devtools device toolbar and confirm the change still looks right. Paperstem is used on phones; a UX change that only works on desktop isn't done.
- `npm run test:e2e` — Playwright journeys (spawns the dev server, drives Chromium, ~30s). **Required for large UI features** that introduce a new cross-component flow; **recommended** for any change touching playback timing, zoom/layout, or modals/drawers — historically those are where vitest-only coverage misses real-browser regressions (see PR #133). CI runs it on every PR; see [docs/testing.md § End-to-end tests](docs/testing.md#end-to-end-tests-playwright) for how to add a new journey.

### Showing the user work-in-progress

If you have the Claude Preview MCP available (`preview_start`, `preview_screenshot`, etc.), strongly prefer using it to show Zach the change before opening the PR. The flow that works well:

1. **Start `npm run dev` early in the task** (background it), not after edits are done. Vite cold-start and dependency resolution cost the same time whether the server boots now or later, so kicking it off up front means it's ready when you need a screenshot. Once the launcher prints UI/API URLs, run `preview_start` against the Vite URL.
2. **Lean on HMR.** After edits to `src/client/`, the running Vite picks them up automatically. No restart needed for normal UI work; `preview_screenshot` (or `preview_snapshot` for layout questions) just shows the new state.
3. **Post a screenshot inline before opening the PR** for any UI-visible change. Zach would rather see the result than read a diff description. A short caption ("here's the new ribbon collapsed state") with the screenshot beats a paragraph of prose. For anything touching layout, navigation, or interactive controls, **include a mobile-width screenshot alongside the desktop one** (set the preview viewport to ~390px wide). Catching a broken mobile layout before the PR is far cheaper than catching it in review.

This is a strong default, not a hard rule. Skip it when the change is purely server-side with no UI surface, when the dev server is already known to be broken, or when the task is small enough that booting the server costs more than it's worth. But for anything user-visible, treat the screenshot as part of "done."

A pre-push hook in [scripts/git-hooks/pre-push](scripts/git-hooks/pre-push) runs `npm run build` and `vitest` before any push and blocks if either fails (matches CI). It also refuses direct pushes to `main` — open a PR instead (see below). New checkouts must opt in once: `git config core.hooksPath scripts/git-hooks`. Bypass with `git push --no-verify`.

## Tests

Before writing a new test file, open [docs/testing.md](docs/testing.md), find the matching category (server route handler, server lib, client component, client hook, etc.), and copy from the canonical example named in that section. Don't invent a new harness shape — the env-var prelude, dynamic-import ordering, helper factories, and `reset()` pattern are load-bearing and already documented.

## Review delegation by change size

Before finishing a piece of work, measure the diff against `main` (`git diff --stat main...HEAD`) and dispatch independent reviewer subagents based on size. Reviewers must be spawned via the `Agent` tool so they run with fresh context and reach independent conclusions — don't self-review.

- **Over 200 lines changed**: spawn one independent reviewer agent. A single general-purpose reviewer with the diff and the goal of the change is enough.
- **Over 500 lines changed**: spawn five independent reviewer agents in parallel (single message, multiple `Agent` tool calls), each with a distinct topic so coverage doesn't overlap. Default topic split: (1) correctness and edge cases, (2) test coverage and verification, (3) architecture and abstraction fit, (4) security and data handling, (5) performance and resource use. Swap topics out if one is obviously irrelevant to the diff, but keep five distinct angles.
- **UI implications** (any change touching `src/client/`, CSS, copy, accessibility, or user-visible behavior — regardless of line count): also spawn a UX reviewer, and explicitly ask them to evaluate the change at both desktop and mobile (~390px) widths. This is additive — a 600-line UI change gets the five topical reviewers *and* the UX reviewer.

Wait for reviewers to return, address their feedback (or document why you're not), and only then move on to the PR steps below.

## Shipping changes — PRs only

**Do not merge work into `main` locally and push.** Every change lands through a GitHub PR, even tiny ones. `main` has branch protection requiring a PR; the local pre-push hook also refuses direct `main` pushes. This keeps history reviewable and CI honest.

Workflow when finishing a piece of work:

1. Push the worktree/feature branch: `git push -u origin <branch>`.
2. Open a PR against `main` with `gh pr create`.
3. Immediately enable auto-merge: `gh pr merge --auto --squash --delete-branch`. GitHub merges the PR and deletes the branch as soon as required checks pass, so there's no need to come back and click merge.

Don't `git checkout main && git merge <branch> && git push` — the hook will block it and that's intentional. If you genuinely need to bypass (rare; e.g. recovering a broken remote), use `--no-verify` and say so explicitly.

## Deployment

Two Fly.io apps, deployed by [.github/workflows/ci.yml](.github/workflows/ci.yml):

| App | Config | Trigger |
|---|---|---|
| `paperstem-dev` (https://paperstem-dev.fly.dev) | [fly.dev.toml](fly.dev.toml) | every push to `main` |
| `paperstem` (https://paperstem.fly.dev) | [fly.toml](fly.toml) | tag push matching `v*` (e.g. `git tag v1.2.3 && git push origin v1.2.3`) |

Both use the same [Dockerfile](Dockerfile). The `APP_VERSION` build arg is baked in as an env var; the server returns it from `/api/version` and the client renders it in the avatar dropdown. Dev builds get `dev-<short-sha>`, prod builds get the tag name (`v1.2.3`).

### One-time setup

```bash
# Dev app + volume
fly apps create paperstem-dev
fly volumes create paperstem_dev_data --region sjc --size 1 -a paperstem-dev

# Secrets — both apps need GMAIL_* (mailer.ts crashes at import without them).
# Repeat for -a paperstem.
# BUG_REPORT_TO is optional — bug-report emails are sent to GMAIL_USER if
# unset. Set it to redirect them to a different inbox.
fly secrets set -a paperstem-dev \
  GMAIL_USER=... GMAIL_APP_PASSWORD=... \
  BUG_REPORT_TO=...

# GitHub Actions token (one token works for both apps)
fly tokens create deploy -x 999999h
# Add the output as repo secret FLY_API_TOKEN at:
# https://github.com/<owner>/paperstem/settings/secrets/actions
```

## Things that bite

- **`mailer.ts` throws at module import** if `GMAIL_USER`/`GMAIL_APP_PASSWORD` aren't set. Use placeholders in dev unless you actually need to send a magic link.
- **`tsx watch` swallows the first stack trace** sometimes — if the server seems silently dead, kill and run without `watch` to see the real error.
- **Vite SPA fallback** serves `index.html` for unknown HTML routes; static debug pages in `src/client/` won't load unless registered as inputs.
- **Worktree-versus-main config drift**: if you start Vite or the server from the wrong directory, you'll be running the wrong branch's config. Check `ps -p <pid> -o command` to confirm which checkout the running process belongs to.
