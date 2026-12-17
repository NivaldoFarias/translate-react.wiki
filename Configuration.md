Variables are validated at runtime with Zod. Source of truth:

- [`src/app/schemas/env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/schemas/env.schema.ts)
- Defaults: [`src/app/constants/environment.constants.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/constants/environment.constants.ts)
- Local template: [`.env.example`](https://github.com/NivaldoFarias/translate-react/blob/main/.env.example)

**Fork Actions:** secrets and variables in [Workflow: Operating translate-react (forks)](Workflow#operating-translate-react-forks). **Local CLI:** reads `.env` from the repo root (`bun run dev` / `bun start`). Poll and matrix scripts use [`src/ci/schemas/env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/ci/schemas/env.schema.ts).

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
| `SCHEDULED_TRANSLATION_ENABLED` | unset | Repository variable read by `poll.yml` only. Polls start translation when it is exactly `true`. See [Workflow: Turning scheduled translation on](Workflow#turning-scheduled-translation-on). |

</details>

<details>
<summary><b>LLM Configuration</b></summary>

| Variable             | Default                                    | Description                                                                                                   |
| -------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `LLM_MODEL`          | `openai/gpt-oss-20b:free`                  | Translation model. Override per run with `--model`, workflow `llm_model`, or smoke `llm_model`. |
| `LLM_API_BASE_URL`   | `https://openrouter.ai/api/v1`             | LLM API endpoint. The provider must accept `max_completion_tokens`. |
| `OPENAI_PROJECT_ID`  | —                                          | Optional: OpenAI project ID for tracking                                                                      |
| `MAX_TOKENS`         | `8192`                                     | Maximum tokens per LLM response, sent as `max_completion_tokens` |
| `HEADER_APP_URL`     | `package.json` field `homepage`            | App URL for OpenRouter `HTTP-Referer` tracking                                                                |
| `HEADER_APP_TITLE`   | `package.json` fields `name` and `version` | App title for OpenRouter `X-Title`                                                                            |
| `MAX_RETRY_ATTEMPTS` | `3`                                        | p-retry attempts on transient LLM API errors (not guard retries) |

</details>

<details>
<summary><b>Translation Settings</b></summary>

| Variable                                | Default | Description                                                                                                                                                                                                                                           |
| --------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TARGET_LANGUAGE`                       | `pt-br` | React locale for translated output; in Actions, `workflow.yml` sets this from `matrix.lang`                                                                                                                                                           |
| `SOURCE_LANGUAGE`                       | `en`    | Source locale for detection labels (default `en`; omit in CI) |
| `BATCH_SIZE`                            | `1`     | Files to process in parallel                                                                                                                                                                                                                          |
| `TRANSLATION_GUIDELINES_FILE`           | —       | Override guidelines filename (skips auto-discovery)                                                                                                                                                                                                   |
| `TRANSLATION_FILE_PATHS`                | —       | Comma-separated paths for targeted re-translation (`--file` / `-f` or workflow `file_path`). See [Workflow: Targeted file re-translation](Workflow#targeted-file-re-translation). |
| `MAX_FILES_PER_RUN`                     | `3`     | Files one scheduled or manual run processes, refreshes included (`0` removes the cap). Targeted runs ignore it. See [Workflow: Run limits](Workflow#run-limits). |
| `MAX_OPEN_TRANSLATION_PRS`              | `10`    | Open translation PRs at which a run stops opening new ones; refreshes still run (`0` removes the ceiling). |
| `MASK_VERBATIM_LARGE_FENCES`            | `false` | Legacy full-body fallback only: replace very large fences with placeholders before the LLM call. Segment path always uses the unmasked body. |
| `MASK_VERBATIM_LARGE_FENCES_MIN_TOKENS` | `120`   | Tiktoken threshold for verbatim fence masking on the legacy path |
| `LLM_MAX_REQUESTS_PER_MINUTE`           | `0`     | Max LLM requests per rolling minute (`0` disables); see schema JSDoc for OpenRouter free-tier use                                                                                                                                                     |
| `MAX_LLM_CONCURRENCY`                   | `4`     | Concurrent LLM requests. Must be a positive integer; a value such as `2.5` fails validation. |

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
| `LLM_MAX_REQUESTS_PER_MINUTE` | `0` (off) | Per-job rolling per-minute cap. Set when the provider returns 429. Free-tier models: use `MAX_LLM_CONCURRENCY: 1` and enable this limit. |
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
| Blank GitHub Environment variable (`vars.*` or `KEY=`)  | Blank values count as unset; schema defaults apply. Set a real value or remove the variable. |
| GitHub API error (`404` / `403` / `429`)                | Verify repository and token scope; tool auto-retries on rate limit                                                                                     |
| LLM API error (quota / rate limit)                      | Check API credits; lower `MAX_LLM_CONCURRENCY` or set `LLM_MAX_REQUESTS_PER_MINUTE`; see [Parallel matrix locales](#parallel-matrix-locales--capacity) |
| LLM credit or API key limit exhausted (`402`, or `403 Key limit exceeded`) | The run stops calling the LLM for that file instead of retrying. Add credits or raise the key limit, then run again. |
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

[^gh-pat-token]: Fallback PAT when the primary `GH_TOKEN` gets `403 Forbidden`. Retries automatically with this token when set.

[^repo-upstream-test]: For dry runs, set your GitHub username in `.env` or `REPO_UPSTREAM_OWNER` so PRs open against your fork (applies to every matrix locale).
