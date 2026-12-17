## Table of Contents

- [Overview](#overview)
  - [Actual `run()` order](#actual-run-order)
- [Automated upstream polling](#automated-upstream-polling)
  - [Turning scheduled translation on](#turning-scheduled-translation-on)
  - [Targeted file re-translation](#targeted-file-re-translation)
  - [Translation workflow concurrency](#translation-workflow-concurrency)
  - [Parallel matrix locales — capacity](#parallel-matrix-locales--capacity)
  - [Adding a locale](#adding-a-locale)
- [Operating translate-react (forks)](#operating-translate-react-forks)
- [Workflow smoke (`ci:smoke`)](#workflow-smoke-cismoke)
- [CI workflow smoke gate](#ci-workflow-smoke-gate)
- [Manual workflow smoke (`smoke.yml`)](#manual-workflow-smoke-smokeyml)
- [Releases and semantic versioning](#releases-and-semantic-versioning)
- [Stable 1.x expectations](#stable-1x-expectations)
- [GitHub repository settings (maintainers)](#github-repository-settings-maintainers)
- [Execution Stages](#execution-stages)
  - [Stage 1: Initialization](#stage-1-initialization)
  - [Stage 2: Repository Setup](#stage-2-repository-setup)
  - [Stage 3: Content Discovery](#stage-3-content-discovery)
  - [Stage 4: File Filtering](#stage-4-file-filtering)
  - [Stage 5: Batch Translation](#stage-5-batch-translation)
    - [Markdown body translation](#markdown-body-translation)
  - [Stage 6: Progress Reporting](#stage-6-progress-reporting)
- [Data Structures](#data-structures)
- [Error Recovery](#error-recovery)
  - [Empty discovery](#empty-discovery-no-files-to-translate)

## Overview

The sections below group behavior into **six conceptual stages**. For the exact call sequence, see [Actual `run()` order](#actual-run-order). Service layout: [Codebase](Codebase). Environment variables: [Configuration](Configuration).

```mermaid
flowchart TD
    A[1. Initialization] --> A1[LLM connectivity]
    A1 --> B[2. Repository Setup]
    B --> C[3. Content Discovery]
    C --> D[4. File Filtering]
    D --> E[5. Batch Translation]
    E --> F[6. Progress Reporting]

    B -->|Fork Out of Sync| B1[Sync Fork]
    B1 --> C

    C -.->|optional: pre-filled queue| C1[Skip file discovery]
    C1 -.-> D

    E -->|Per File| E1[Create Branch]
    E1 --> E2[Translate]
    E2 --> E3[Commit]
    E3 --> E4[Create PR]

    E -->|On Error| E5[Cleanup & Log]
    E5 --> E

    F --> G[Complete]

    classDef stage fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    classDef subprocess fill:#f3e5f5,stroke:#7b1fa2,stroke-width:1px
    classDef error fill:#ffebee,stroke:#d32f2f,stroke-width:1px

    class A,A1,B,C,D,E,F stage
    class B1,C1,E1,E2,E3,E4 subprocess
    class E5 error
```

### Actual `run()` order

Order in [`RunnerService.run()`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/runner/runner.service.ts), then [`main()`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/main.ts):

1. `verifyLLMConnectivity()`: translator API reachability
2. `verifyPermissions()`: wraps `verifyTokenPermissions` on fork and upstream
3. `syncFork()`: `forkExists()`, then `isForkSynced()` / `syncFork` if behind
4. `fetchRepositoryTree()`: upstream tree (markdown + `src/` filter applied in GitHub layer) and translation guidelines
5. `fetchFilesToTranslate()`: runs discovery unless `state.filesToTranslate` is pre-filled (tests). Returns `false` when no candidates; skips batch translation.
6. `processInBatches()`: per-file branch, translate, commit, PR when step 5 returned `true`.
7. `updateIssueWithResults()`: posts progress comment when applicable ([Stage 6](#stage-6-progress-reporting)).
8. `printFinalStatistics()`: logs success/failure counts and LLM rollup; `main` exits `0` when no exception was thrown.

## Automated upstream polling

Translation runs only when an upstream React docs repository (`reactjs/<lang>.react.dev`) has a **new default-branch commit** compared to the last successful workflow run for that locale.

### Components

| Piece                                                                                                                             | Role                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [`.github/locales.json`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/locales.json)                         | Registry of locales, upstream/fork repo names, and guidelines file             |
| [`.github/workflows/poll.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/poll.yml)             | Scheduled poll (every 6 hours) and optional `workflow_dispatch` dry run        |
| [`.github/workflows/workflow.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/workflow.yml)     | Reusable translation workflow (`workflow_call`) and manual `workflow_dispatch` |
| [`src/ci/actions/poll-upstream.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/ci/actions/poll-upstream.ts)   | Compares upstream SHAs to repository variables; outputs a matrix               |
| [`src/ci/actions/poll-gate.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/ci/actions/poll-gate.ts) | Decides whether a poll starts translation, and writes the step summary |
| [`src/ci/actions/select-matrix.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/ci/actions/select-matrix.ts) | Picks the polled matrix or the manually resolved one; an invalid or empty supplied matrix fails the job |
| [`src/ci/actions/resolve-matrix.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/ci/actions/resolve-matrix.ts) | Builds a matrix for manual runs (optional `--langs` via `citty`)               |

```mermaid
flowchart TD
  Cron[schedule / manual poll] --> PollJob[poll job]
  PollJob -->|SHAs changed| Gate{Enabled and not a dry run?}
  Gate -->|yes| Translate[workflow_call translation]
  Gate -->|no| Summary[step summary only]
  PollJob -->|no changes| Done[workflow ends]
  Translate --> Run[bun run start per matrix.lang]
  Run -->|success, no backlog| Var[gh variable set UPSTREAM_SHA_*]
  Run -->|backlog left| Hold[SHA unchanged, next poll runs again]
```

### Stored SHAs

For each `lang` in the registry, the workflow stores the processed upstream tip in a repository variable:

- Name: `UPSTREAM_SHA_<LANG>` with hyphens mapped to underscores (e.g. `pt-br` → `UPSTREAM_SHA_PT_BR`)
- Updated: only after a **successful** matrix job for that locale (`Record upstream SHA` step) that left no backlog, and **not** when a manual run sets `file_path` (targeted refresh only)
- Read: poll job via [`UpstreamShaVariableReader`](https://github.com/NivaldoFarias/translate-react/blob/main/src/ci/services/upstream/upstream-sha-variable.reader.ts)

If a translation run fails, the variable is left unchanged so the next poll still sees a mismatch and can retry.

### Run limits

Each run processes at most `MAX_FILES_PER_RUN` files (default `3`). Refreshes of open translation PRs count and go first, then new files, each group in path order. Once `MAX_OPEN_TRANSLATION_PRS` translation PRs are open (default `10`, counting upstream PRs from the fork's `translate/...` branches), the run stops opening new PRs but still refreshes open ones. Set either to `0` to remove it. Targeted runs (`file_path`) ignore both.

A run that leaves files for later, or has a failed file, writes `has_backlog=true` and keeps `UPSTREAM_SHA_<LANG>` where it was. The next poll sees the mismatch and dispatches another run, which picks up the next files. A file that keeps failing therefore makes every poll run again until it's fixed or the SHA is set by hand.

### Translation run summary

Each translation job writes a step summary for its locale, also when the run stops early (circuit breaker, startup failure). It shows:

- File counts: processed, succeeded, failed, left for a later run by `MAX_FILES_PER_RUN`, and held by `MAX_OPEN_TRANSLATION_PRS`
- PRs opened and updated, with links
- Prompt and completion tokens, and cost when the provider reports it
- Failed files with the first line of their error, and advisory guard issue counts
- Degraded paths: GitHub calls that fell back to `GH_PAT_TOKEN` after a 403, and files discovery kept after a check failed open
- Open translation PRs whose latest maintainer review requests changes

Failed files and fail-opens also show as warning annotations on the run. PAT fallbacks only appear in the summary, because some 403s are expected. A hard failure turns the job red, and the summary shows its message under "Run stopped early".

### Turning scheduled translation on

Scheduled translation is off by default. A poll starts translation only when all of these hold:

- The locale's row in [`.github/locales.json`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/locales.json) has `"scheduled": true`. The poll skips every other locale, and doesn't check its upstream.
- At least one scheduled locale's upstream changed.
- The `SCHEDULED_TRANSLATION_ENABLED` repository variable is exactly `true`.
- The poll was not started with **dry run**.

Otherwise the poll still detects changes for scheduled locales and writes a step summary with the changed locales, their upstream SHAs and the reason. Manual **Run Translation Workflow** runs read neither `scheduled` nor the variable, so any locale can still be run by hand.

To roll back, set `"scheduled": false` on the locale, or clear `SCHEDULED_TRANSLATION_ENABLED` to stop every locale.

The translation job doesn't cancel a run in progress: a newer run for the same locale waits for it to finish.

Each poll also calls the workflow `enable` API, so GitHub does not disable the schedule after 60 days without repository activity.

### Triggers

| Trigger                             | Workflow       | Behaviour                                                                                                                                                                                                                                                                                                                          |
| ----------------------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cron `0 */6 * * *`                  | `poll.yml`     | Poll all locales; call translation for changed upstreams when [scheduled translation is on](#turning-scheduled-translation-on) |
| Manual **Poll upstream React docs** | `poll.yml`     | Same poll and same gate; enable **dry run** to log changes without starting translation |
| Manual **Run Translation Workflow** | `workflow.yml` | Skip poll; run `ci:resolve-matrix` for `langs` input (empty = all configured). Optional `file_path` limits the run to one repository path and refreshes that file in place (see [Targeted file re-translation](#targeted-file-re-translation)). Optional `llm_model` overrides the environment `LLM_MODEL` for that dispatch only. |

### Targeted file re-translation

Use this when a single page needs a fresh LLM pass while keeping the existing open PR (for example after tightening locale prompt rules or responding to maintainer review on one file). Poll and normal full-locale runs still skip paths with mergeable open PRs.

**GitHub Actions:** **Run Translation Workflow** → set `langs` to one locale and `file_path` to the repository path (for example `src/content/reference/rsc/use-client.md`). The workflow passes `--file` to `bun run start`, re-translates only that path, refreshes the `translate/…` branch without closing the PR, and **does not** update `UPSTREAM_SHA_*` (upstream default did not change).

**Local CLI:**

```bash
bun run start -- \
  --lang ru \
  --file src/content/reference/rsc/use-client.md \
  --fork-owner <fork-owner> \
  --fork-name ru.react.dev \
  --upstream-owner reactjs \
  --upstream-name en.react.dev \
  --translation-guidelines-file TRANSLATION.md
```

Repeat `--file` or pass comma-separated paths in one value. Setting any `--file` value writes `TRANSLATION_FILE_PATHS` before env validation. Add `--model` to override `LLM_MODEL` for that local run. See [Configuration: Translation settings](Configuration#translation-settings).

Maintainer review workflow: [For React Docs Maintainers: Applying review feedback](For-React-Docs-Maintainers#applying-review-feedback).

### Translation workflow concurrency

Concurrency applies at the **matrix job** level in [`workflow.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/workflow.yml), not across the whole workflow run.

| Scope                      | Group                      | `cancel-in-progress` | Effect                                                                                                                     |
| -------------------------- | -------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Each matrix locale job     | `translation-<lang>-<ref>` | `true`               | A newer run for the **same locale** on the **same ref** cancels the in-flight job for that locale only.                    |
| Sibling locales in one run | —                          | —                    | `pt-br` and `ru` jobs in the same workflow run are independent; one locale starting another run does not cancel the other. |
| Poll job                   | `upstream-poll-<ref>`      | `false`              | Overlapping polls do not abort SHA detection mid-run.                                                                      |

**Manual vs poll:** Poll and manual translation both call the same reusable workflow. A manual **Run Translation Workflow** while a poll-triggered run is in flight can still cancel **matching locale** jobs (same `translation-<lang>-<ref>` group), but not jobs for other locales.

**Verify (manual):** Dispatch with `langs: pt-br,ru`, then start a second dispatch with `langs: pt-br` only. Expect the first run’s `pt-br` job to cancel; the first run’s `ru` job should keep running.

### Parallel matrix locales — capacity

When poll fans out to several changed upstreams, GitHub runs one matrix job per locale in parallel. Each job reads the same repository variables (`MAX_LLM_CONCURRENCY`, `LLM_MODEL`, and so on) from the selected environment.

**Effective LLM load (approximate):**

```text
parallel_locale_jobs × MAX_LLM_CONCURRENCY
```

Example: two locales and `MAX_LLM_CONCURRENCY: 4` → up to eight concurrent LLM requests across runners. Defaults suit a single locale; see [Configuration: Parallel matrix locales](Configuration#parallel-matrix-locales--capacity) for knobs and suggested environment values.

**Workflow timeouts:** Each translation job in [`workflow.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/workflow.yml) is limited to 240 minutes, and the matrix preparation job to 10. A slow locale does not extend the limit for siblings; each matrix job has its own clock. [`poll.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/poll.yml) and [`release.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/release.yml) still cap at 15 minutes. CI smoke jobs cap at 120 minutes (see [CI workflow smoke gate](#ci-workflow-smoke-gate)).

**When to stagger instead of fan-out:**

- Poll returns multiple changed locales and you hit LLM rate limits or OpenRouter free-tier caps → lower concurrency and/or set `LLM_MAX_REQUESTS_PER_MINUTE`, or run `workflow_dispatch` with `langs: pt-br`, then `ru`, while debugging.
- First week with two production locales → prefer manual single-locale runs until quotas are understood.

**GitHub API pressure:** Each job uses the bot token (and optional `GH_PAT_TOKEN` on `403`). Symptoms: rate-limit errors in logs; ensure PAT fallback is documented in [Configuration: GitHub configuration](Configuration#github-configuration).

### Adding a locale

Checklist for enabling a new locale in this repository and on your fork (no codegen; edit files by hand).

- [ ] **Upstream and fork:** Fork [`reactjs/<lang>.react.dev`](https://github.com/reactjs) (not `en.react.dev`). Install the [translate-react bot](https://github.com/apps/translate-react-bot) on the fork with write access.
- [ ] **Registry:** Add one object to [`.github/locales.json`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/locales.json) (`lang`, `upstream_owner`, `upstream_name`, `fork_name`, optional `translation_guidelines_file`, and `scheduled`, which defaults to `false`). Poll compares each locale’s **own** upstream default branch SHA to `UPSTREAM_SHA_<LANG>` (hyphens → underscores). Leave the variable unset until the first successful run; unset is treated as “changed” on the next poll. See [Stored SHAs](#stored-shas).
- [ ] **Locale module:** Add `src/app/locales/<lang>/` with `locale.ts`, `rules.ts`, and `repairs/` (`index.ts`, `constants.ts`, `definition.ts`). Copy an existing locale as a template. Register the definition in [`registry.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/registry.ts). When production validates locale-specific mechanical glitches, register the repair hook in [`repairs/registry.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/repairs/registry.ts).
- [ ] **Layout and parity tests:** Run `bun test tests/app/locales/locale-module-layout.spec.ts` and `bun test tests/ci/locale-registry-parity.spec.ts` (or full `bun test`). Layout enforces `module-layout.constants.ts`; parity enforces `.github/locales.json` ↔ `registry.ts`.
- [ ] **Smoke dispatch UI:** Add the locale to the `lang` choice list in [`.github/workflows/smoke.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/smoke.yml) (GitHub `choice` options are static; keep them in sync with `.github/locales.json`).
- [ ] **Fork Actions:** Configure secrets and variables on the repo that runs workflows ([Operating translate-react (forks)](#operating-translate-react-forks)). No edit to the workflow matrix YAML is required; poll and `ci:resolve-matrix` read the registry.
- [ ] **Upstream issue (optional but recommended):** Ensure an open **Translation Progress** issue exists on the locale upstream repo (title contains `Translation Progress`). The runner posts compiled results there when PRs are opened ([Stage 6](#stage-6-progress-reporting)).
- [ ] **Dry run:** `workflow_dispatch` → **Run Translation Workflow**, `environment: development`, `langs: <code>`. Or locally: `bun run ci:resolve-matrix --langs <code>` with `GH_TOKEN` and `GITHUB_OUTPUT` set (see below).

### Local commands

```bash
export GH_TOKEN=...
export GITHUB_OUTPUT=/tmp/github-output
export GITHUB_REPOSITORY=owner/translate-react
export GITHUB_REPOSITORY_OWNER=owner

bun run ci:poll-upstream
bun run ci:resolve-matrix --langs pt-br,ru
```

### Permissions

The translation workflow needs `actions: write` on `GITHUB_TOKEN` (or the bot token used with `gh variable set`) so successful runs can update repository variables. The poll workflow only reads variables and repositories, and uses `actions: write` to keep its own schedule enabled.

## Operating translate-react (forks)

No hosted backend: you provide `LLM_API_KEY` and pay or quota-manage with the provider. Translation Actions use the [translate-react bot app](https://github.com/apps/translate-react-bot). Wire secrets (`BOT_APP_ID`, `BOT_PRIVATE_KEY`, `LLM_API_KEY`, optional `GH_PAT_TOKEN` / `OPENAI_PROJECT_ID`) and variables (`LLM_MODEL`, and others) in [`.github/workflows/workflow.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/workflow.yml) and [`.github/workflows/poll.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/poll.yml). Review PRs on the locale fork. Note this tool's version (logs, `package.json`, or CI ref) when comparing runs.

Rate and cost knobs: [Configuration](Configuration) and [Workflow: Parallel matrix locales](Workflow#parallel-matrix-locales--capacity).

## Workflow smoke (`ci:smoke`)

For a real LLM pass with mocked GitHub, use [`ci:smoke`](https://github.com/NivaldoFarias/translate-react/blob/main/package.json) (fixtures under [`tests/fixtures/md/`](https://github.com/NivaldoFarias/translate-react/blob/main/tests/fixtures/md/)). Configure `LLM_API_KEY` and related vars in `.env` the same way as production runs.

```bash
bun run ci:smoke -- --profile quick
bun run ci:smoke -- --profile quick --lang ru
bun run ci:smoke -- --files use-client.md --lang ru --model openai/gpt-oss-20b:free
```

[`tests/integration/workflow.integration.spec.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/tests/integration/workflow.integration.spec.ts) mocks both GitHub and the LLM in CI; use it for fast regression tests without API calls.

`full` runs skip `describing-the-ui.md` for locales other than `pt-br`, because that fixture is already in Portuguese.

## CI workflow smoke gate

When a pull request changes `src/app/services/translator/`, `src/app/services/runner/`, or `src/app/locales/`, [`ci.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/ci.yml) runs real-LLM workflow smoke via the shared [`run-workflow-smoke`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/actions/run-workflow-smoke/action.yml) composite action:

| Job                   | Locale  | Blocks merge | When it runs                                     |
| --------------------- | ------- | ------------ | ------------------------------------------------ |
| `smoke`               | `pt-br` | yes          | `pull_request` only (not push to `main`/`dev`)   |
| `smoke-extra-locales` | others  | no           | Same gate; `continue-on-error: true` matrix jobs |

Both smoke jobs cap at 120 minutes and upload `artifacts/smoke/` on every run. Download with `gh run download <run_id> --dir artifacts/smoke/<run_id>`. Run locally before pushing: `bun run ci:smoke -- --profile quick --lang <locale>`.

## Manual workflow smoke (`smoke.yml`)

Same harness as [Workflow smoke (`ci:smoke`)](#workflow-smoke-cismoke). Commands and output layout are identical; this section covers Actions dispatch only.

Manual **[Smoke Workflow](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/smoke.yml)** (`workflow_dispatch`) inputs:

| Input         | Default       | Role                                                                                                                                                               |
| ------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `profile`     | `quick`       | Fixture set: `quick`, `workflow`, or `full` (ignored when `files` is set)                                                                                          |
| `environment` | `development` | GitHub Environment for LLM secrets and variables (`development` or `production`)                                                                                   |
| `lang`        | `pt-br`       | Target locale (`TARGET_LANGUAGE`); must be registered in [`.github/locales.json`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/locales.json) |
| `files`       | _(empty)_     | Comma-separated fixture basenames under `tests/fixtures/md/`; overrides `profile` when set                                                                         |
| `llm_model`   | _(empty)_     | When set, replaces the environment `LLM_MODEL` for that run only                                                                                                   |

The job uploads `artifacts/smoke/` as a standard zip artifact named `smoke-<lang>-<files-or-profile>-<run_id>`. Download with:

```bash
gh run download <run_id> --dir artifacts/smoke/<run_id>
```

PR CI uses the same composite action for the required `pt-br` gate and optional extra locales; those jobs always use the environment `LLM_MODEL` (no dispatch override).

## Releases and semantic versioning

Semver is [`package.json`](https://github.com/NivaldoFarias/translate-react/blob/main/package.json) `version` (OpenRouter title defaults use `name` + `version` from there; see [`src/app/constants/`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/constants/)).

Accumulate entries under `## [Unreleased]` in [`CHANGELOG.md`](https://github.com/NivaldoFarias/translate-react/blob/main/CHANGELOG.md) during development. CI on `main` / `dev` fails a bumped `package.json` `version` when its section lacks a date, footer link, or entries (`ci:verify-changelog` in [`.github/workflows/ci.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/ci.yml)).

1. `bun run release:prepare patch|minor|major` — bump [`package.json`](https://github.com/NivaldoFarias/translate-react/blob/main/package.json) and promote `## [Unreleased]` to `## [X.Y.Z] - YYYY-MM-DD` with a footer link (no git tag).
2. Open a `dev` → `main` PR titled `release X.Y.Z`.
3. Merge with a merge commit, not a squash. [`release.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/release.yml) tags the merge commit `vX.Y.Z` and publishes the GitHub Release from the curated changelog section. Non-release merges are a no-op; use the workflow manual trigger to re-run. Fork operators pin tool refs in workflow YAML.

Rough bump rules: **patch** — fixes / internal prompts, same env contract; **minor** — new optional env or backward-compatible behavior; **major** — breaking env or workflow contract.

## Stable 1.x expectations

A `1.0.0` release is not the current goal. When it ships, it should mean:

- Stable required env names in [`env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/schemas/env.schema.ts)
- Documented run sequence: LLM check → GitHub → sync → discover → translate → PRs → optional issue comment
- A path for `reactjs` org maintainers to install the bot on a locale repo with minimal setup

Until then, expect `0.x`. Pin the tool ref in your fork workflow when you need a fixed version.

## GitHub repository settings (maintainers)

Check occasionally alongside workflow YAML (`permissions` in [`.github/workflows/ci.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/ci.yml), etc.).

- **Actions → General** — `GITHUB_TOKEN` default permission (read vs write); fork workflow approval; log/artifact retention.
- **Rulesets / branch protection** — CI required on default branch; force-push policy.
- **Secrets and variables** — secrets for keys; variables for defaults (`LLM_MODEL`, `SCHEDULED_TRANSLATION_ENABLED`, optional `HEADER_APP_*`); use **environments** with protection rules if you gate `development` / `production` runs.
- **Security** — Dependabot is configured in [`.github/dependabot.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/dependabot.yml) (weekly `bun` and `github-actions` updates targeting the `dev` branch on this repo). Enable secret scanning on your fork if available; report issues per [`SECURITY.md`](https://github.com/NivaldoFarias/translate-react/blob/main/SECURITY.md).
- **Community** — Issue templates, PR template, [`CODE_OF_CONDUCT.md`](https://github.com/NivaldoFarias/translate-react/blob/main/CODE_OF_CONDUCT.md), and [`.github/CODEOWNERS`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/CODEOWNERS) live in the main repository.
- **Collaborators** — Who approves external fork workflow runs; who edits secrets.

## Execution Stages

The six stages below match the overview diagram. For conflict handling and branch-tip `sha` behavior, see Stage 4 and Stage 5.

### Stage 1: Initialization

**At import / process startup:** Zod validates `env` when the module loads; [`composition.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/composition.ts) constructs service singletons; `BaseRunnerService` registers signal cleanup (`registerCleanup`).

**At `run()` start:** `verifyLLMConnectivity()` runs before any GitHub setup.

**Operations (combined):** env validation → logger → composition wiring → cleanup registration → LLM connectivity check

### Stage 2: Repository Setup

Verifies GitHub token permissions and synchronizes fork with upstream.

```mermaid
flowchart LR
    A[Verify Token] --> B{Valid?}
    B -->|No| C[Error]
    B -->|Yes| D[Fork exists check]
    D --> E{Fork Synced?}
    E -->|Yes| F[Continue]
    E -->|No| G[Sync Fork] --> F
```

**Operations:** `verifyPermissions` (uses `verifyTokenPermissions` on fork and upstream); then `syncFork`: `forkExists` → `isForkSynced` → `syncFork` when behind

### Stage 3: Content Discovery

Fetches the **upstream** Git tree via `getRepositoryTree`, which applies `filterMarkdownFiles` before the runner sees items: `.md` paths under `src/` (with a `/` in the path). The runner then patches filenames, loads translation guidelines (optional), and stores `repositoryTree`.

```mermaid
flowchart LR
    A[Fetch upstream tree] --> B[filterMarkdownFiles in API layer]
    B --> C[Patch filenames / SHA]
    C --> D[Fetch translation guidelines]
    D --> E[Ready for filtering pipeline]
```

**Filter criteria (in `filterMarkdownFiles`):** `.md` suffix, path contains `src/`, path contains `/`, and non-empty `path` (SHA enforced when building `PatchedRepositoryTreeItem` in the runner)

### Stage 4: File Filtering

Multi-step pipeline to minimize unnecessary translations. **Conflicted open PRs are not closed here:** they are recorded in `invalidPRsByFile`, the file stays in the queue, and close/delete/recreate happens during batch translation when branches or PRs are handled.

```mermaid
flowchart LR
    A[Candidates] --> B{Has Open PR?}
    B -->|Yes| C{PR Has Conflicts?}
    C -->|No| D[Skip]
    C -->|Yes| E[Queue for Re-translation]
    B -->|No| F[Batch Fetch Content]
    F --> G{Already Translated?}
    G -->|Yes| D
    G -->|No| E
```

**Pipeline:**

1. Deduplicate by `path`
2. Optional restrict to `TRANSLATION_FILE_PATHS`
3. Language cache lookup (bypassed for targeted paths)
4. Open PR filter (`TranslationPullRequestValidityManager`)
5. Content fetch (batched)
6. Language detection

Open PR filter skips mergeable PRs with translated fork content (except targeted paths). Re-queues on conflict, `out_of_sync`, `not_translated`, or targeted re-translation.

**Source content (`getFile`):** Loads each candidate from the **upstream** default branch (`main`). The runner does not read fork blobs or `translate/...` branch tips, so an existing translation cannot be mistaken for English source.

**PR file list reliability (`filterByPRs`):** Open PRs are mapped to changed paths via `getPullRequestFiles`, which retries transient failures. If the file list for a PR cannot be loaded after retries, discovery **fails** instead of omitting that PR from the map (which would queue already-translated paths for another run).

### Stage 5: Batch Translation

Processes queued files: translation → commit → branch update → PR.

```mermaid
stateDiagram-v2
    [*] --> Translate
    Translate --> Commit : valid
    Translate --> [*] : error or no-op (branch untouched)
    Commit --> MoveBranch
    MoveBranch --> CreatePR
    CreatePR --> [*]
    CreatePR --> Cleanup : error
    Cleanup --> [*] : skips branches with an open PR
```

**Operations:**

- **Existing PR guard:** Before translating, `processFile` checks `findPullRequestByBranch` + `checkPullRequestStatus`. Mergeable open PRs with translated fork content skip translate/commit unless the path is listed in `TRANSLATION_FILE_PATHS`.
- **Out of sync:** When `invalidReason === out_of_sync`, reuses branch and PR, refreshes the branch from the fork default tip, re-translates from upstream English, and updates the PR body (see [For React Docs Maintainers](For-React-Docs-Maintainers)).
- **Targeted re-translation:** When `TRANSLATION_FILE_PATHS` includes the file, the same branch/PR refresh path as `out_of_sync` applies even if the PR is otherwise valid.
- Translate: frontmatter `description` (when present) plus markdown body via the **segment-first** path ([Markdown body translation](#markdown-body-translation)); legacy full-body or chunked translation when segment extraction or batching cannot complete safely
- Commit: `commitTranslation` builds the commit on the fork tip, then moves or creates the branch (see [Commit, then move the branch](#commit-then-move-the-branch)) → `openTranslationPullRequest`
- Error: `cleanupFailedTranslation` (keeps branches with an open PR), circuit-breaker at `MAX_CONSECUTIVE_FAILURES`

#### Markdown body translation

The default body path is **AST segment translation** (`TranslatorService.translateMarkdownBody`). There is no feature flag: every run tries segments first and falls back to the legacy full-body path when needed.

```mermaid
flowchart TD
    A[Unmasked markdown body] --> B{Segment extraction safe?}
    B -->|parse warnings| L[Legacy full-body path]
    B -->|yes| C[Pack segments into token-budgeted batches]
    C --> D[Structured segmentBatch LLM calls]
    D --> E[Offset reinsert from source slices]
    E --> E1[Mechanical post-assembly repairs]
    E1 --> F[Post-translation guards]
    D -->|batch failure after split / per-segment retries| L
    L --> G{Optional MASK_VERBATIM on legacy work file}
    G --> H{Over CHUNKS token budget?}
    H -->|yes| I[Markdown chunking + parallel chunks]
    H -->|no| J[Direct full-body LLM]
    I --> F
    J --> F
```

**Translatable (segment path):** prose text, comments in JavaScript and TypeScript fences, and frontmatter `description` (separate frontmatter batch).

**Inline groups:** a paragraph or heading with inline code, links or emphasis is sent as one segment. Its markup is replaced by tags (`<c0>` for code, `<s0>` for a link or emphasis), so the model can move it to fit the target language. The original markup is restored afterwards. If the model drops or changes a tag, or joins or adds lines, the group is rejected and its text is translated as separate segments ([`inline-groups.util.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/markdown/segments/inline-groups.util.ts)).

**Frozen (kept exactly as in the source):** fenced code apart from its comments, inline code, link URLs, MDX expressions (including `{/*slug*/}` comments), JSX component wrappers, and the text of `<ConsoleBlock>` and `<ConsoleLogLine>`, which mirrors what the runtime prints.

**Segment batches:** `remark-parse` + `remark-mdx` + `remark-gfm` extract segments with byte offsets; [`packSegmentsIntoBatches`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/markdown/segments/segment-batch.util.ts) respects the chunking token budget and estimated JSON response size, and caps at **20 segments per batch** (`SEGMENT_BATCH_MAX_ITEMS_PER_BATCH`). The LLM receives opaque `sN` keys in JSON (not long mdast paths); responses are remapped before reinsert. [`SegmentBatchTranslator`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/llm/segment-batch.translator.ts) owns the recovery below. [`TranslationLlmClient.callLanguageModelSegmentBatch`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/llm/translation-llm.client.ts) sends one request, retries transport errors and validates the JSON.

**In-batch recovery (before fallback):**

1. **Drop-only partial responses:** follow-up calls request only missing segment ids (up to 3 rounds).
2. **Quote-cut translations:** a translation that looks cut at a straight double quote is requested once more, then kept.
3. **Unusable output on multi-item batches** (truncation, invalid JSON, schema failure, rewritten ids): split the batch in half and retry.
4. **Persistent batch failure:** retry each segment individually, unless the error is run-fatal (no credit, key limit, daily free-model quota, 401).

**Legacy fallback** (`translateMarkdownBodyLegacy`): used when remark reports parse warnings or segment batch translation throws after recovery. On this path only, optional `MASK_VERBATIM_LARGE_FENCES` may replace very large fences with HTML comment placeholders before the LLM ([`markdown-verbatim-fences.util.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/utils/markdown-verbatim-fences.util.ts)); prose inside those fences is not translated while masked. Oversized bodies use `ChunksManager` and the `CHUNKS` budget in [`chunking.constants.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/chunking/chunking.constants.ts).

**Logs (`LOG_LEVEL=debug`):** `Segment translation metrics` (segment count, translatable char ratio), `LLM segment batch call successful` (batch size, `partialFollowUpRounds`), `LLM segment batch sub-call successful` (token usage per call), and fallback lines `Segment extraction unsafe` or `Segment batch translation failed; falling back to full-body translation`.

**Post-translation guards** run on the assembled file after mechanical repairs regardless of path. Blocking guards (`contentRatio`, `nonEmptyContent`) still prevent opening a PR; advisory guards ship as `reviewerNotices` in the PR body. See [Codebase: Post-translation validation](Codebase#translator-service).

#### Commit, then move the branch

`commitTranslation` builds the translation commit with the Git Data API (`git.createTree` on the fork default tip's tree, then `git.createCommit` with the tip as its only parent). Only then does it point the `translate/...` branch at that commit: a forced `git.updateRef` when the branch exists, `git.createRef` when it doesn't.

The branch is never deleted and recreated, and it isn't touched until the translation has finished and the commit exists. An open PR keeps its head the whole time, and a failed or no-op translation leaves the branch as it was. Deleting the head of an open PR leaves it unmergeable even after the branch comes back (pt-br #1182).

#### Stale PR conflict handling

**Discovery (`filterByPRs`):** Open PRs are listed; each touched file gets `checkPullRequestStatus`. Valid PRs are skipped. `out_of_sync` PRs stay in the work queue; `invalidPRsByFile` drives the PR body `> [!NOTE]` ([`pr-body.builder.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/pr-body.builder.ts)). PRs are not closed during discovery.

Each translation PR body also links reviewers to [For React Docs Maintainers](https://github.com/NivaldoFarias/translate-react/wiki/For-React-Docs-Maintainers) (locale-specific text from the PR template).

**Translation (`TranslationBranchLifecycleManager.commitTranslation`):** Runs after the translation finishes. Behavior depends on why the existing PR is invalid:

- **`out_of_sync`** (the common conflict case reaching this stage): the branch moves to the new commit, and the **same PR is reused**. It's refreshed in place, not closed. `openTranslationPullRequest` updates that PR's body instead of opening a new one.
- **`TRANSLATION_FILE_PATHS`** (targeted re-translation with an open PR): same refresh-in-place behavior as `out_of_sync`.
- **Any other invalid reason with an existing PR:** if the PR has a qualifying `APPROVED` review, it's preserved the same way. Otherwise the workflow comments on and closes the PR, then moves the branch to the new commit and opens a new PR.

Branch cleanup never deletes a branch with an open PR: neither after a failed file (`cleanupFailedTranslation`) nor on SIGINT (`GitHubBranch.cleanup`).

```mermaid
flowchart TD
    A[Existing PR at translate time] --> B{"checkPullRequestStatus polls if mergeable null"}
    B -->|clean| C[Reuse branch / PR, skip translation]
    B -->|"dirty / unknown / null after retries"| D{invalidReason}
    D -->|out_of_sync| E[Refresh branch, keep same PR]
    D -->|other + approved review| E
    D -->|other, no approved review| F[Comment + close PR]
    E --> I[Re-translate from current upstream]
    F --> I
    I --> J[Commit on fork tip, move branch with forced update]
    J --> K[Open or update PR]
```

**Conflict detection:** The workflow fetches `mergeable` and `mergeable_state` for each existing PR. GitHub computes `mergeable` asynchronously, so when the value is `null` the workflow polls up to 3 times (2 s apart). A PR is treated as conflicted when:

- `mergeable === false` and `mergeable_state === "dirty"`
- `mergeable === false` and `mergeable_state === "unknown"`
- `mergeable` remains `null` after all polling attempts (conservative fallback)

**Why not merge conflicts by hand:** Merging hunks mixes old and new wording. Re-translating from current upstream keeps glossary usage consistent.

When `invalidPRsByFile` is set, the PR body adds a `> [!NOTE]` about the branch refresh. Every PR body opens with the locale draft notice, a `> [!TIP]` link to [For React Docs Maintainers](For-React-Docs-Maintainers), and optional advisory `<details>` when guards report issues.

### Stage 6: Progress Reporting

After batches finish, the runner may add a **new** comment on the upstream **Translation Progress**
issue (`reactjs/<lang>.react.dev`, title contains `Translation Progress`) with a compiled summary.
Commenting is **skipped** when any of the following is true:

- There are zero `ProcessedFileResult` rows
- There are zero candidate `filesToTranslate`
- **No pull request was created or updated** in this run (`hasReportableProgressComment` is false — typical for failure-only runs)
- Issue search finds no matching open issue (warn and continue)

Otherwise `issues.createComment` runs on the upstream repo. The comment body includes:

- A prefix with the workflow run URL and `` `translate-react@<version>` `` when `GITHUB_*` Actions context is present (locale-specific wording from [`pt-br/locale.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/pt-br/locale.ts) and sibling locale modules)
- **`### PRs criados`** (or locale equivalent) for `pullRequestProgress === created`
- **`### PRs atualizados`** for `pullRequestProgress === reused` (existing PR received a new commit)

Final counts, per-file LLM usage, and advisory-guard rollups are logged via `printFinalStatistics`.
**Process cleanup** on success path is normal exit; `registerCleanup` runs on termination signals.

**Operations:** `PRManager.updateIssue` → `GitHubService.commentCompiledResultsOnIssue` (early
return when skipped as above) → `printFinalStatistics` → `main` logs statistics and exits `0`

## Data Structures

| Structure             | Purpose                        | Key fields                                                                                                                                                                               |
| --------------------- | ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TranslationFile`     | File candidate for translation | `content`, `filename`, `path`, `sha`, `logger` — see [`translation-file.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/translation-file.ts) |
| `ProcessedFileResult` | Outcome per file               | `filename`, `branch`, `translation`, `pullRequest`, `pullRequestProgress` (`created` / `reused`), `reviewerNotices`, `llmUsage`, `error`                                                 |
| `RunnerState`         | In-memory workflow state       | `repositoryTree`, `filesToTranslate`, `processedResults`, optional `invalidPRsByFile`                                                                                                    |

Shared types: [`src/app/services/github/types.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/github/types.ts), [`src/app/locales/types.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/types.ts). Runner-only types (`RunnerState`, dependencies): [`runner.types.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/runner/runner.types.ts).

## Error Recovery

```mermaid
flowchart TD
    A[Per-file failure in batch] --> B[cleanupFailedTranslation]
    B --> C[Increment consecutiveFailures]
    C --> D{consecutiveFailures >= MAX_CONSECUTIVE_FAILURES?}
    D -->|Yes| E[Throw ApplicationError stop batches]
    D -->|No| F[Log error record ProcessedFileResult]
    F --> G[Next file]

    H[Failure inside run try block] --> I[Log + rethrow to main]

    P[Runner completes in main] --> Q[Log statistics + exit 0]
```

**Error handling strategy:**

- **Per file:** On failure after the commit, `cleanupFailedTranslation` deletes the translation branch unless it has an open PR; the result is stored with `error` set; processing continues with the next file unless the circuit breaker trips.
- **Circuit breaker:** After `MAX_CONSECUTIVE_FAILURES` consecutive failures, `processFile` throws and `run()` fails. Files process serially within a batch, so later batches do not run.
- **Run-fatal LLM errors:** When a file fails with an error `isRunFatalLlmError` matches (no credit, key limit, daily free-model quota, 401), the batch manager records the file as failed, then rethrows the original error so `run()` fails at once and the step summary names the cause.
- **Workflow-level:** `RunnerService.run()` wraps the body in `try`/`catch`, logs `Translation workflow failed`, then **rethrows** so `main` can exit with code `1`.

### Empty discovery (no files to translate)

When `FileDiscoveryManager.discoverFiles` returns zero files (for example every path already has a mergeable open PR, or language detection treats content as already translated), `fetchFilesToTranslate` logs at **info** and returns `false`. `RunnerService.run()` **does not** call `processInBatches`, then continues with `updateIssueWithResults` and `printFinalStatistics`.
