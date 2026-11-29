<p align="center">
  <img src="docs/assets/icons/git-pull-request.svg" width="64" height="64" alt="Pull Request Review">
</p>

<h1 align="center">Evidence Review Bot</h1>

<p align="center">
  Open-source PR review engine<br>
  <strong>Deterministic rules · Traceable evidence · Review coverage · Platform-agnostic</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square" alt="License: Apache-2.0"></a>
  <a href="https://github.com/ACatNight/evidence-review-bot/actions/workflows/quality.yml?query=branch%3Agithub"><img src="https://github.com/ACatNight/evidence-review-bot/actions/workflows/quality.yml/badge.svg?branch=github" alt="GitHub branch quality check status"></a>
  <a href="package.json"><img src="https://img.shields.io/badge/Node.js-22.22.2-417E38?style=flat-square&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js 22.22.2"></a>
  <a href="tsconfig.json"><img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript 5.9"></a>
</p>

<p align="center">
  <a href="https://github.com/ACatNight/evidence-review-bot/tree/github"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub repository"></a>
  <a href="https://gitee.com/mournic/evidence-review-bot/tree/gitee"><img src="https://img.shields.io/badge/Gitee-C71D23?style=flat-square&amp;logo=gitee&amp;logoColor=white" alt="Gitee repository"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="#local-review">Local Review</a> ·
  <a href="#current-capabilities">Current Capabilities</a> ·
  <a href="#reports-and-protocol">Reports and Protocol</a> ·
  <a href="#integrating-with-real-prs">Integration Guide</a> ·
  <a href="#development-and-verification">Development</a> ·
  <a href="#contributing">Contributing</a>
</p>

---

Evidence Review Bot receives PR events from platforms, reads the change snapshot at a fixed commit, runs review, and publishes the results back to the code hosting platform. Reports state **what was checked, what was found, and which scopes were not completed**. The project is currently in a runnable pilot phase, suitable for local scanning, platform integration testing, and report format evaluation; production-scale detection still needs validation against more real projects.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/assets/icons/scan-line.svg" width="24" height="24" alt="">
      <strong>Deterministic rules</strong><br>
      Start with explicit credential format rules, recording match locations and redaction candidates.
    </td>
    <td width="50%" valign="top">
      <img src="docs/assets/icons/file-search.svg" width="24" height="24" alt="">
      <strong>Evidence and snapshots</strong><br>
      Results are bound to a specific commit, retaining rules, code locations, and evidence sources.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/assets/icons/chart-no-axes-combined.svg" width="24" height="24" alt="">
      <strong>Review coverage</strong><br>
      Clearly show checked scope, reasons for partial completion, and checks that did not run.
    </td>
    <td width="50%" valign="top">
      <img src="docs/assets/icons/git-pull-request.svg" width="24" height="24" alt="">
      <strong>Platform integration</strong><br>
      GitHub Check and Gitee Chinese PR comments share the same review core.
    </td>
  </tr>
</table>

## Quick Start

Requires Git, Node.js **22.22.2**, and npm. Start with a local scan from the repository; no database, platform account, or AI key is required:

```bash
git clone --branch github https://github.com/ACatNight/evidence-review-bot.git
cd evidence-review-bot
npm ci
npm run review -- scan --repo ../my-project --head WORKTREE
```

Replace `../my-project` with the path to an existing Git repository with commits; add double quotes if the path contains spaces. The command reads changes in that repository's worktree relative to `HEAD` and outputs a Chinese report.

You can also get the same code from Gitee by replacing the clone command above with:

```bash
git clone --branch gitee https://gitee.com/mournic/evidence-review-bot.git
```

To preview only the platform report format, run:

```bash
npm run demo:report -- github
npm run demo:report -- gitee
```

These commands generate **offline synthetic reports** showing candidates, coverage, and unchecked scope; they do not scan a real repository and cannot be used to judge detection accuracy. To automatically review PRs, configure according to the [integration steps](#integrating-with-real-prs).

## Local Review

Local scanning requires Git; no database, platform account, or AI key is required. After installing dependencies, run it in this tool's directory; use `--repo` to specify your own project:

```bash
npm run review -- scan --repo ../my-project --staged
npm run review -- scan --repo ../my-project --head WORKTREE
npm run review -- scan --repo ../my-project --base origin/main --head HEAD
```

| Use case | Option | What is actually read |
| --- | --- | --- |
| Pre-commit check | `--staged` | Changes in the staging area relative to `HEAD`; subsequent unstaged modifications are not included |
| In-development check | `--head WORKTREE` | Changes in the worktree relative to `HEAD`; only tracked or staged files |
| Branch comparison | `--base origin/main --head HEAD` | Changes from the merge-base of the two commits to the target commit |

Untracked files must be `git add`ed first. If `--repo` is omitted, the current directory is checked; if all range options are omitted, `HEAD~1` and `HEAD` are compared. After the first commit, use `--staged` or `--head WORKTREE`; an empty repository with no commits requires an initial commit first. Local scanning only handles added and modified files, not deleted files.

Text reports default to Chinese; use `--lang en` to switch to English. Export a JSON report for other tools or CI:

```bash
npm run --silent review -- scan --repo ../my-project --staged --format json --output reports/review.json
```

`--output` is relative to the directory where the command is run, and parent directories are created automatically; existing files are refused by default, add `--force` to replace them. If `--output` is omitted, the report is written to stdout. Use `npm run --silent review` to avoid npm notices mixing into JSON; build errors and runtime diagnostics go to stderr. For repeated scans, run `npm run build` first, then call `node dist/src/entrypoints/cli.js scan ...` directly to skip rebuilding each time.

Each run processes at most 50 files, and each text file at most 256 KB; out-of-limit scopes are marked incomplete. This entry point only executes SEC-001 and does not call models or start the target project's lint, build, or tests. Avoid modifying the worktree or staging area during a scan, to prevent reading content from different points in time.

Exit codes: `0` no candidates (empty ranges are marked `not_run`), `1` candidates found, `2` argument error, `3` incomplete coverage, `4` execution failure. Only scopes where checks actually ran can be judged from these codes; a return of `0` does not mean the code is safe. The npm package has not been published yet; use the command entry in the repository for now.

FAQ: If the base branch cannot be found, run `git fetch` first; if CI lacks common history, use a full checkout (e.g., `fetch-depth: 0`); if there are merge conflicts, resolve and stage them first. `npm run review -- --help` shows all options.

## Current Capabilities

| Capability | Current status | Boundary |
| --- | --- | --- |
| Local Git scanning | Implemented | Commits, staging area, and worktree; text or protocol JSON; SEC-001 only |
| Review protocol 1.0 | Basic contract implemented | Candidates, evidence references, per-item coverage, and reasons for not checking; used for JSON integration |
| GitHub PR automated review | Test repository path implemented | GitHub App Webhook, fixed SHA snapshot, Check summary |
| Gitee PR automated review | Test repository path implemented | Repository WebHook, fixed SHA snapshot, Chinese PR comment report |
| Deterministic rule SEC-001 | Implemented | Only matches specified GitHub Tokens and PEM formats; does not verify credential validity |
| AI security review | Optional, disabled by default | Sends best-effort redacted changed code only for authorized repositories; output is candidates pending manual verification |
| Review coverage | Displayed | Distinguishes checked, partially completed, and not run; coverage is not a security score or detection rate |
| Target project's lint, build, tests, dependency audit | Not executed yet | This project's CI has independent quality checks; target PR reports still mark them as not run |
| npm package, management UI, Docker Compose, cross-platform installer | Not provided yet | Currently run from the repository; deployment scripts target Windows local pilot |
| GitLab, feedback, suppression, replay, full audit | Planned | Currently no implementation available for users to enable |

**Zero candidates do not mean the code is safe.** File read failures, limit overruns, AI call failures, and checks that did not run are reflected in the report. SEC-001 currently recognizes GitHub classic tokens, fine-grained PATs, and some PEM private key formats, and only reports candidates involving lines changed in this change; other service secrets, ordinary passwords, and complex PEM variants may be missed. See the [rule implementation](src/rules/secret.ts) for complete matching conditions.

## Reports and Protocol

Text reports provide scan scope, snapshot identifier, candidate locations, redacted summaries, and coverage status of each check. JSON output uses `protocolVersion: "1.0"` and is suitable for CI or other tools:

| Field | Content |
| --- | --- |
| `runId`, `engineVersion`, `ruleSetVersion` | Identifiers for this result and engine/rule versions |
| `status` | `passed`, `findings`, `partial`, or `failed` |
| `findings` | Rule, severity, code location, explanation, remediation suggestion, and evidence reference |
| `evidence` | Code source, rule or model basis, and dependencies |
| `coverage`, `skipped`, `checks` | Per-item processing scope, reasons for not checking, and check status |

Consumers should check both `status` and per-item coverage. For an empty change, the overall status may be `passed` while SEC-001 is `not_run`; a `partial` status may also contain discovered candidates. `confidence: "deterministic"` indicates a reproducible rule match; credential validity still requires manual verification.

Use `npm run demo:protocol` to view a synthetic JSON example. See [protocol types](src/protocol/types.ts) for field definitions, and [Local Review](#local-review) for local export examples.

Protocol entry points perform runtime validation on requests and results: unknown fields, missing fields, invalid enums, non-integer line numbers, and contradictory completion states are rejected; evidence references must exist and be acyclic. `parseReviewResult` parses external JSON, `validateReviewRequest` and `validateReviewResult` can directly validate unknown data, and after validation they provide TypeScript type narrowing. Custom metadata should be stored outside protocol objects; the current 1.0 format does not accept additional fields.

## How It Works

```mermaid
flowchart LR
    A[GitHub App / Gitee WebHook] --> B[Platform adapter]
    B --> C[PR snapshot at fixed SHA]
    C --> D[Review engine]
    D --> E[Deterministic rules]
    D --> F[Optional AI analysis]
    E --> G[Candidates, evidence, and coverage status]
    F --> G
    G --> H[GitHub Check / Gitee Chinese comment]
```

Platform integration, task processing, and report publishing are implemented separately; domain contracts and coverage calculation are in `src/domain/`, and rules are in `src/rules/`. Reports are bound to a specific commit, and PR status is verified before publishing to avoid mistaking results from an old snapshot for current results.

## Integrating with Real PRs

The currently operable deployment path is a **Windows local pilot**. It requires PostgreSQL, Node.js, an HTTPS Webhook address accessible to the platform, and authorization materials for the chosen platform. After initial configuration, the scripts can build, migrate, and start the API and Worker; they do not create platform apps, databases, or public ingress on your behalf. Docker Compose, cross-platform installers, and the management UI are not yet provided.

Prepare the following materials and keep secret files outside the repository:

| Configuration | What to fill in |
| --- | --- |
| Database | Connection URL for a created PostgreSQL database, and a separately stored password file |
| GitHub App | App ID, private key file, Webhook Secret file consistent with the platform |
| Review HMAC | Hex file content of at least 32 random bytes; keep unchanged at startup |
| Public ingress | HTTPS address; when using ngrok, also fill in client path, fixed domain, and token file |
| Gitee (optional) | Personal token file, repository owner and name, numeric ID, Webhook secret file |

Run the configuration wizard in the repository root, then start the services:

Windows users can also double-click **`review-bot.cmd`** in the repository root to configure, start, check status, and stop via menu. The menu start installs missing dependencies, builds the project, migrates the database, and starts services; for first use, select "1. Configure", fill in the materials, then select "2. Start". Configuration and secrets are stored outside the repository; if the Webhook Secret and Review HMAC file paths are left blank, DPAPI files are generated automatically and can only be decrypted by the current Windows user. The GitHub App private key, database password, Gitee token, and public ingress still need to be prepared in advance.

```powershell
powershell -NoProfile -File .\scripts\configure-windows.ps1
powershell -NoProfile -File .\scripts\start-windows.ps1
```

Configuration is stored outside the repository and only records secret paths. To change the save directory, set `EVIDENCE_REVIEW_BOT_HOME` first. Stop services with `powershell -NoProfile -File .\scripts\stop-windows.ps1`.

The auto-generated Webhook Secret needs to be filled into the platform. In the menu, select **5 → github or gitee** to copy the configured secret to the clipboard, then paste it into the platform Webhook Secret input. You can also manually copy it in local PowerShell (do not paste it into chat or Issues):

```powershell
. .\scripts\local-common.ps1
Read-ReviewBotSecret (Join-Path (Get-ReviewBotHome) 'github-webhook-secret.dpapi') | Set-Clipboard
# For Gitee use gitee-webhook-secret.dpapi; if you filled in your own secret path, read that file.
```

After copying, ensure the platform secret matches the local one. Status check shows managed processes, API/database connectivity, and log locations, but cannot prove that the platform has delivered events or that review has completed. First acceptance order: **service healthy → platform delivery succeeded → Worker completed → report appears in PR**. Gitee reports are in the PR comment area; GitHub reports are currently in the PR Checks area; GitHub App permissions do not need comment write permission. The beginning of the report shows the conclusion, candidate count, and next-step suggestions; when partial, it clearly indicates unchecked scope.

The GitHub App must be installed on the target repository, with repository permissions set to `Contents: Read-only`, `Pull requests: Read-only`, `Checks: Read and write`, subscribed to `Pull request` events, and callback URL set to `https://your-domain/webhooks/github`.

For Gitee, in the target repository go to "Manage → WebHooks" and subscribe to Pull Request, set the URL to `https://your-domain/webhooks/gitee`, and prefer the signature secret method; the personal token must be able to read the repository and publish PR comments. The current startup script and Worker still require GitHub App configuration, **deployments with only Gitee cannot yet be completed independently**.

After startup, check `/healthz`, then create a test PR and confirm the platform delivery record, task execution, and report publishing in order. The local machine and public ingress need to keep running; automatic review stops after shutdown.

AI review can be enabled separately in the configuration wizard; it requires a model service, secret file, and a list of repositories allowed to transmit code. Code is redacted on a best-effort basis; before enabling, confirm that sending to the chosen service is allowed; model output still requires manual verification.

## Development and Verification

```bash
npm ci
npm run lint
npm run check
npm test
```

To run local quality gates in one go, use `npm run verify`, which runs format check, lint, type check, and tests in sequence. Dependency vulnerability check uses `npm run audit`, reads only the lockfile, and does not install or execute project scripts.

The recommended development order is: run `npm ci` first, run `npm run format` after changes, and run `npm run verify` and `npm run audit` before committing. Tests run serially by default to avoid interference between shared databases and temporary repositories; database integration tests are skipped when `TEST_DATABASE_URL` is not set.

`npm test` builds the project and runs tests; database integration tests require `TEST_DATABASE_URL` pointing to a dedicated PostgreSQL database named `evidence_review_bot_test`. Tests clean test data in that database; do not use a business database. This repository's GitHub Actions also runs npm dependency audit and CodeQL. These are **quality checks for the project itself**, not checks executed on PRs of integrated repositories.

## Contributing

Welcome to provide reproducible bugs, deployment issues, and test repository feedback via Issues. Before submitting code, run the local checks above; changes involving detection rules should also explain positive examples, negative examples, false-positive boundaries, and coverage changes. For security issues, avoid pasting real credentials or private code in public Issues.

Use Conventional Commits for commit messages, e.g., `feat: add rule`, `fix: fix snapshot reading`, `chore: update quality gates`. Changes involving report protocol, platform adapters, or rules should update corresponding tests and README capability boundaries.

## License

This project is licensed under the [Apache License 2.0](LICENSE).

README icons come from [Lucide](https://lucide.dev/), badges are provided by [Shields.io](https://shields.io/) and GitHub Actions, and technology logos come from [Simple Icons](https://simpleicons.org/). See [asset notes](docs/assets/README.md) for icon sources, modifications, and licenses.
