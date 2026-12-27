# AGENTS.md

This file is for the coding agent working in this repo. Read it at the start of a session.

## What this repo is

**claude-budget-mcp** is a small local MCP server (stdio) that gives a Claude Code agent the 5-hour and weekly usage figures `/usage` shows for a Claude subscription. Sister project of grok-budget-mcp; keep the two consistent where the services allow. Spec and decisions: `SPEC.md`. User docs: `README.md`.

License: **MIT** (`LICENSE`). Copyright line: "claude-budget-mcp contributors"; keep it that way.

## How to work here

- Reference environment: `nix/reference-env` (Node.js 22) is binding for build and test. `nix/node-24` is the newer major CI also runs. `nix develop ./nix/reference-env -c npm test`. Each `flake.lock` is committed; Dependabot updates it. Nix (capitalized) is the Nix package manager, not the German word "nix" ("nothing"): in repos with this reference environment, install and use Nix on the machine for local builds and tests. Downloading the environment's derivations into `/nix/store` via `nix develop` is expected and wanted for these local builds and tests. `-c` takes a single executable, so use `bash -c '...'` for shell syntax.
- TypeScript on Node.js 22+ (ESM), official MCP SDK (`@modelcontextprotocol/sdk`) as the only runtime dependency. Ask before adding a dependency. CI runs Node 22 and 24; `@types/node` stays on ^22.
- Layout: `src/index.ts` (stdio entry), `src/server.ts` (tool registration, error mapping), `src/budget.ts` (one call = read credentials, one request, map), `src/auth.ts` (read-only `.credentials.json`), `src/usage.ts` (HTTP client and field mapping), `src/errors.ts` (error codes), `src/version.ts` (version read from `package.json` at runtime), `test/` (`node:test`, mocked fetch, synthetic fixtures in `test/fixtures/`), `scripts/smoke.mjs` (manual check with a real login).
- **Token handling is read-only** (SPEC Q4, do not reopen): read `claudeAiOauth.accessToken`, `expiresAt` and `subscriptionType` only; never refresh, never write the credentials file, never call an auth endpoint. Never log, print or return the token, the `Authorization` header, the raw upstream body, or OS error text. stdout is the MCP channel; diagnostics go to stderr.
- One HTTPS request per tool call. No retries, no caching, no polling. Honest `User-Agent` (SPEC Q6).
- **Never invent numbers.** Missing fields are `null` plus `warning`; nothing usable is `SHAPE_CHANGED`.
- Error codes in `src/errors.ts` match the error tables in `README.md` and `SPEC.md`; change them together.
- The endpoint is unofficial. Keep the README warning and say "unofficial" wherever the endpoint is described.
- Do not run `npm run smoke` or call the real endpoint as the agent: it uses the maintainer's real Claude login.

- Tests: `npm test` must pass before anything lands on `main`. Tests stay offline: no real accounts, tokens or live services.
- Release paths (only commits touching them can cut a release) are listed in `.github/release.json`.

## Shared rules

### Commits and changes

- [Conventional Commits](https://www.conventionalcommits.org/) for every commit: `feat:`, `fix:`, `perf:`, `docs:`, `test:`, `refactor:`, `chore:`, `ci:`, `build:`, optional scope, `!` for breaking changes.
- **Trivial changes go straight to `main`:** typos, small docs fixes, obvious small bugs, housekeeping. Keep commits small and focused; pull before you commit, CI pushes release commits to `main`.
- **Non-trivial findings become GitHub issues** (with the matching issue form): bugs you do not fix right away, design questions, anything that needs a decision. Do not hide them in a commit.
- **Never force-push** or rewrite pushed history; do not delete tags.
- **No comments, reviews, label changes, closes or merges on other people's issues and PRs** unless the maintainer asked for it in the session. Exception: Dependabot PRs (see below). Opening issues for your own findings and closing them with your own commits (`Closes #n`) is fine.
- **Never write the skip-CI token** (the word `skip` and `ci` in square brackets, or any of its variants) in a commit message, not even quoted or explained: GitHub then skips CI for that push and no release is cut. Only `release.py` puts it in its own release commits.

### Verify before claiming

- Run the command and cite its actual output; do not infer a result from reading code. For a bug fix, check that the test fails without the fix. State explicitly what could not be verified instead of implying it passed.
- After any push, run `git rev-list --count origin/<branch>..HEAD` and report the branch as pushed only when it prints `0`.
- Before `git reset --hard` or `git rebase`, record `git rev-parse HEAD`, so committed work is not lost.

### Versions and releases

- SemVer, one tag per artifact: `claude-budget-mcp/vX.Y.Z`.
- `feat:` bumps minor, `fix:`/`perf:` patch, `feat!:`/`fix!:` or a `BREAKING CHANGE:` footer major. **Before 1.0.0 a breaking change bumps the minor version** (0.3.x to 0.4.0, never to 1.0.0). Reaching 1.0.0 is a deliberate decision by the maintainer, not a side effect.
- `docs:`, `test:`, `refactor:`, `chore:`, `ci:`, `build:` never bump. A commit only counts when it touches a release path.
- **Release 1.0** (or any chosen version): an empty commit with the footer `Release-As: 1.0.0`, e.g. `git commit --allow-empty -m "chore: release 1.0" -m "Release-As: 1.0.0"`. With several artifacts in `.github/release.json`, name one per footer line: `Release-As: <name>@1.0.0` (the bare form is then ignored). It releases by itself, regardless of type or paths; upwards only (at or below the current version it is ignored with a warning); several footers: the highest wins. Only use it when the maintainer decided the version.
- After CI passes on a push to `main`, `.github/scripts/release.py` computes the version, updates the version file if there is one (commit `chore(release): …` by github-actions), creates the GitHub Release with notes and attaches the build. **Never tag, bump versions or create releases by hand.**

### Dependabot

- Commit prefixes (set in `.github/dependabot.yml`): runtime dependencies and shipped Docker base images `fix(deps):` (patch release), dev dependencies `chore(deps-dev):`, GitHub Actions `ci(deps):`, images that are not shipped (examples, tests) `chore(deps):`.
- **Never turn a dependency update into `feat!:`** or reword its title. A major dependency update is still `fix(deps)` / `chore(deps-dev)`. If it forces a breaking change on users (for example a new minimum runtime), that is a separate, deliberate commit after the maintainer decides.
- Never merge a Dependabot PR on green CI alone. Dependabot PRs arrive with `ready-for-maintainer` (set by `.github/dependabot.yml`); Maintainer reviews the content and sets `ready-for-qa`; QA merges (squash, keep the Dependabot title). Decisions go to the owner with `ready-for-human`.
- No Dependabot PRs are handed on during a release. Release PRs from 1.0.0 on are merged only by the owner. Details: `docs/agents/team.md`.

### Secrets

- Never commit, print, log or paste tokens, API keys, credentials, `.env` files, session files or real service responses: not in code, tests, fixtures, issues, PRs or commit messages. Use synthetic fixtures.
- Security problems are reported privately (`SECURITY.md`). Do not discuss an unfixed vulnerability in a public issue.

### Contributions

- Outside pull requests are welcome under MIT (see `CONTRIBUTING.md` and `.github/pull_request_template.md`). The maintainer reviews and merges them (squash, Conventional Commit title).
- `CONTRIBUTING.md` holds **only content for outside people**: license, how to report, how to build and test. Internal working rules (this file) never go there.

### Website

- Website: <https://pihme.github.io/claude-budget-mcp/>, generated onto the `gh-pages` branch from outside this repo. Do not edit `gh-pages` by hand.

## Do not invent

- Token refresh, writing `.credentials.json`, or another auth path (Keychain, `CLAUDE_CODE_OAUTH_TOKEN`, API keys) without a new SPEC decision
- Impersonating Claude Code (for example a `claude-code/…` User-Agent) to dodge rate limits
- Caching, polling or background refresh
- Dollar cost or extra-usage spend (out of scope in SPEC)
- Claims that the endpoint is an official or stable Anthropic API

## Agent skills

### Issue tracker

GitHub issues in `pihme/claude-budget-mcp`, via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Labels: `needs-triage`, `needs-info`, `needs-input`, `ready-for-maintainer`, `ready-for-development`, `ready-for-qa`, `ready-for-human`, `wontfix`, plus `bug` / `enhancement`. `ready-for-maintainer` is for Maintainer (website, docs fixes, smaller changes), `ready-for-development` is for Developer (larger feature and code work), and `ready-for-qa` is for QA. Team roles, labels, handover, merging and release mode: `docs/agents/team.md` (same in every repo; change it in presets first). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: decisions in `SPEC.md`, optional root `GLOSSARY.md`. See `docs/agents/domain.md`.
