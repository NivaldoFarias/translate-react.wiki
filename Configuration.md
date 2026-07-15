Environment variables are validated at runtime with Zod. Source of truth:

- [`src/app/schemas/env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/schemas/env.schema.ts)
- Defaults: [`src/app/constants/environment.constants.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/constants/environment.constants.ts)
- Local template: [`.env.example`](https://github.com/NivaldoFarias/translate-react/blob/main/.env.example)

**Production path:** fork GitHub Actions workflows use secrets and variables ([Workflow: Operating translate-react (forks)](Workflow#operating-translate-react-forks)). **Local development:** the CLI reads `.env` from the repo root (`bun run dev` / `bun start`). Poll and resolve scripts use [`src/ci/schemas/env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/ci/schemas/env.schema.ts).

## Required environment variables

Set in `.env` or in the GitHub Actions environment:

| Variable      | Description                                                |
| ------------- | ---------------------------------------------------------- |
| `GH_TOKEN`    | GitHub Personal Access Token with `repo` scope             |
| `LLM_API_KEY` | API key for LLM service (OpenAI, OpenRouter, Azure OpenAI) |

## Optional environment variables

> [!IMPORTANT]
> Optional defaults live under [`src/app/constants/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/constants).

<details>
<summary><b>GitHub Configuration</b></summary>

| Variable              | Default           | Description                                                                        |
| --------------------- | ----------------- | ---------------------------------------------------------------------------------- |
| `REPO_FORK_OWNER`     | `nivaldofarias`   | Fork owner username/organization                                                   |
| `REPO_FORK_NAME`      | `pt-br.react.dev` | Fork repository name                                                               |
| `REPO_UPSTREAM_OWNER` | `reactjs`         | Upstream owner username/organization[^repo-upstream-test]                          |
| `REPO_UPSTREAM_NAME`  | `pt-br.react.dev` | Upstream repository name                                                           |
| `GH_REQUEST_TIMEOUT`  | `30000`           | GitHub API timeout (milliseconds)                                                  |
| `GH_PAT_TOKEN`        | —                 | Fallback PAT for 403 errors[^gh-pat-token]                                         |
| `BUN_VERSION`         | `1.3.14` in CI    | Bun runtime for GitHub Actions (repository variable; `setup-bun-deps` defaults when unset or blank) |

</details>

<details>
<summary><b>LLM Configuration</b></summary>

| Variable             | Default                                    | Description                                                                                                   |
| -------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `LLM_MODEL`          | `openai/gpt-oss-20b:free`                  | Model ID for translation. Override per run with `--model` on `bun run start` / `bun run ci:smoke`, manual **Run Translation Workflow** `llm_model`, or manual **Smoke Workflow** `llm_model` without changing environment variables. |
| `LLM_API_BASE_URL`   | `https://openrouter.ai/api/v1`             | LLM API endpoint                                                                                              |
| `OPENAI_PROJECT_ID`  | —                                          | Optional: OpenAI project ID for tracking                                                                      |
| `MAX_TOKENS`         | `8192`                                     | Maximum tokens per LLM response                                                                               |
| `HEADER_APP_URL`     | `package.json` field `homepage`            | App URL for OpenRouter `HTTP-Referer` tracking                                                                |
| `HEADER_APP_TITLE`   | `package.json` fields `name` and `version` | App title for OpenRouter `X-Title`                                                                            |
| `MAX_RETRY_ATTEMPTS` | `3`                                        | Maximum p-retry attempts per LLM chat completion on transient API errors (not post-translation guard retries) |

</details>

<details>
<summary><b>Translation Settings</b></summary>

| Variable                                | Default | Description                                                                                                                                                                                                                                           |
| --------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TARGET_LANGUAGE`                       | `pt-br` | React locale for translated output; in Actions, `workflow.yml` sets this from `matrix.lang`                                                                                                                                                           |
| `SOURCE_LANGUAGE`                       | `en`    | Source locale for detection labels; React English docs — default `en`, omit in CI                                                                                                                                                                     |
| `BATCH_SIZE`                            | `1`     | Files to process in parallel                                                                                                                                                                                                                          |
| `TRANSLATION_GUIDELINES_FILE`           | —       | Override guidelines filename (skips auto-discovery)                                                                                                                                                                                                   |
| `TRANSLATION_FILE_PATHS`                | —       | Comma-separated repository paths for targeted re-translation; limits discovery to those paths and bypasses valid-PR skip. Set via `--file` / `-f` on the CLI or `file_path` on manual **Run Translation Workflow**. See [Workflow: Targeted file re-translation](Workflow#targeted-file-re-translation). |
| `MASK_VERBATIM_LARGE_FENCES`            | `false` | Legacy full-body fallback only: when `true`, very large fences are sent as short HTML placeholders to the LLM and restored afterward (prose **inside** those fences is not translated while masked). The default segment path uses the unmasked body. |
| `MASK_VERBATIM_LARGE_FENCES_MIN_TOKENS` | `120`   | Tiktoken-based threshold (same estimator as chunking) for treating a fence as verbatim when masking is enabled on the legacy path                                                                                                                     |
| `LLM_MAX_REQUESTS_PER_MINUTE`           | `0`     | Max LLM requests per rolling minute (`0` disables); see schema JSDoc for OpenRouter free-tier use                                                                                                                                                     |
| `MAX_LLM_CONCURRENCY`                   | `4`     | Concurrent LLM requests                                                                                                                                                                                                                               |

Segment-batch limits (`SEGMENT_BATCH_MAX_ITEMS_PER_BATCH`, partial follow-up rounds) are constants in [`translator.constants.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/translator.constants.ts), not env vars. There is no flag to disable segment-first translation.

</details>

<details>
<summary><b>Development / debug</b></summary>

| Variable           | Default       | Description                                                            |
| ------------------ | ------------- | ---------------------------------------------------------------------- |
| `NODE_ENV`         | `development` | Runtime environment                                                    |
| `LOG_LEVEL`        | `info`        | Logging verbosity (`trace`\|`debug`\|`info`\|`warn`\|`error`\|`fatal`) |
| `LOG_TO_CONSOLE`   | `true`        | Enable console logging in addition to file logs                        |
| `SMOKE_OUTPUT_DIR` | —           | Override `ci:smoke` output directory (same as `--out-dir`/`-o`)        |

</details>

<details>
<summary><b>GitHub Actions (set by the runner)</b></summary>

Optional; used for workflow run links in translation-progress issue comments (not in PR bodies):

| Variable            | Description                        |
| ------------------- | ---------------------------------- |
| `GITHUB_ACTIONS`    | Set when running in Actions        |
| `GITHUB_SERVER_URL` | GitHub host URL                    |
| `GITHUB_REPOSITORY` | `owner/repo` for the workflow repo |
| `GITHUB_RUN_ID`     | Workflow run id                    |
| `GITHUB_WORKFLOW`   | Workflow display name              |
| `GITHUB_REF`        | Full ref (e.g. `refs/heads/main`)  |
| `GITHUB_REF_NAME`   | Short branch or tag name           |

</details>

## Parallel matrix locales — capacity

When [poll](Workflow#automated-upstream-polling) starts translation for more than one changed locale, GitHub runs matrix jobs in parallel. Each job uses the same environment variables from the workflow run. Tune these on the fork (repository variables or **development** / **production** environments) before adding a third locale.

| Variable                      | Default   | Role in parallel runs                                                                                                                                                                                                                                                                                          |
| ----------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `MAX_LLM_CONCURRENCY`         | `4`       | Concurrent in-flight LLM calls **per matrix job**. Effective peak ≈ `locales_in_matrix × MAX_LLM_CONCURRENCY`.                                                                                                                                                                                                 |
| `LLM_MAX_REQUESTS_PER_MINUTE` | `0` (off) | Rolling per-minute cap **per job**; set when OpenRouter or provider returns 429. Schema JSDoc in [`env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/schemas/env.schema.ts) notes free-tier models (~15–16 req/min): keep `MAX_LLM_CONCURRENCY` at `1` and enable this limit. |
| `BATCH_SIZE`                  | `1`       | Files processed in parallel inside one job (usually leave at `1` for large pages).                                                                                                                                                                                                                             |
| `MAX_RETRY_ATTEMPTS`          | `3`       | p-retry attempts per LLM chat completion on transient API errors only.                                                                                                                                                                                                                                         |
| `GH_REQUEST_TIMEOUT`          | `30000`   | GitHub REST timeout (ms) per request.                                                                                                                                                                                                                                                                          |

**Suggested environment presets (wiki only; set in GitHub Settings):**

| Environment   | Locales running together | Starting point                                                                                                             |
| ------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| `development` | 1 (manual `langs`)       | Defaults (`MAX_LLM_CONCURRENCY: 4`, `LLM_MAX_REQUESTS_PER_MINUTE: 0`)                                                      |
| `production`  | 2+ from poll             | `MAX_LLM_CONCURRENCY: 2`, `LLM_MAX_REQUESTS_PER_MINUTE: 15` on OpenRouter free models; raise only after observing headroom |

Workflow job timeouts: [Workflow: Parallel matrix locales](Workflow#parallel-matrix-locales--capacity). Staggering via manual `langs` is documented there.

## Troubleshooting

### Common issues

| Error                                                   | Solution                                                                                                                                               |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `GH_TOKEN: String must contain at least 1 character(s)` | Set `GH_TOKEN` and `LLM_API_KEY` in `.env`                                                                                                             |
| Blank GitHub Environment variable (`vars.*` or `KEY=`)  | Treated as unset for `TARGET_LANGUAGE`, `HEADER_APP_*`, `LLM_MODEL`, and `REPO_*`; schema defaults apply. Set a real value or remove the variable.   |
| GitHub API error (`404` / `403` / `429`)                | Verify repository and token scope; tool auto-retries on rate limit                                                                                     |
| LLM API error (quota / rate limit)                      | Check API credits; lower `MAX_LLM_CONCURRENCY` or set `LLM_MAX_REQUESTS_PER_MINUTE`; see [Parallel matrix locales](#parallel-matrix-locales--capacity) |
| Many locales in one poll run                            | Same as above; or run `workflow_dispatch` with one `langs` value at a time                                                                             |
| Refresh one file with an open PR                        | Manual **Run Translation Workflow** with `file_path`, or local `bun run start -- --file <path>` — see [Workflow: Targeted file re-translation](Workflow#targeted-file-re-translation) |

### Debug mode

`LOG_LEVEL="debug" bun run dev`

Workflow-level failures: [Workflow: Error recovery](Workflow#error-recovery).

## Locale registry (`.github/locales.json`)

Poll and manual translation matrix jobs read [`.github/locales.json`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/locales.json). Each row must include `lang`, `upstream_owner`, `upstream_name`, `fork_name`, and `translation_guidelines_file`.

| Field                         | Required | Description                                                                                                                                                        |
| ----------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `lang`                        | yes      | Locale id passed to `TARGET_LANGUAGE` in matrix jobs                                                                                                               |
| `upstream_owner`              | yes      | GitHub owner of the locale docs source repo (usually `reactjs`)                                                                                                    |
| `upstream_name`               | yes      | Locale upstream repo name (e.g. `pt-br.react.dev`)                                                                                                                 |
| `fork_name`                   | yes      | Fork repo name under the fork owner                                                                                                                                |
| `translation_guidelines_file` | yes      | Guidelines filename at the fork default branch                                                                                                                     |
| `fork_owner`                  | no       | GitHub owner for this locale's fork when it differs from the workflow default (`GITHUB_REPOSITORY_OWNER`). Omit for forks under the same owner as the runner repo. |

When `fork_owner` is omitted, poll and resolve-matrix stamp `fork_owner` on each matrix row from the workflow context. When set, that value is used for the locale row only.

> [!NOTE]
> [`create-github-app-token`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/workflow.yml) still requests a token for `github.repository_owner`. Forks under a **different** owner need a follow-up workflow/auth change (per-job token scoped to `matrix.fork_owner`, or PAT fallback) before translation jobs can commit to those forks.

---

[^gh-pat-token]: Optional fallback token for permission-related failures. When the primary `GH_TOKEN` receives a `403` (`Forbidden`) error, the client automatically retries with this PAT. Useful when GitHub App tokens have different permission scopes than PATs for certain operations.

[^repo-upstream-test]: For dry runs, set to your GitHub username in `.env` or repository variable `REPO_UPSTREAM_OWNER` so PRs open against your fork; the translation workflow applies this to every matrix locale (see `.github/workflows/workflow.yml`).
