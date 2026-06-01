# Configuration

Environment variables are validated at runtime with Zod. Source of truth:

- [`src/app/schemas/env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/schemas/env.schema.ts)
- Defaults: [`src/app/constants/environment.constants.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/constants/environment.constants.ts)
- Local template: [`.env.example`](https://github.com/NivaldoFarias/translate-react/blob/main/.env.example)

**Production path:** fork GitHub Actions workflows use secrets and variables ([Workflow — Operating translate-react (forks)](Workflow#operating-translate-react-forks)). **Local development:** the CLI reads `.env` from the repo root (`bun run dev` / `bun start`). Poll and resolve scripts use [`src/ci/schemas/env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/ci/schemas/env.schema.ts).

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

| Variable              | Default           | Description                                               |
| --------------------- | ----------------- | --------------------------------------------------------- |
| `REPO_FORK_OWNER`     | `nivaldofarias`   | Fork owner username/organization                          |
| `REPO_FORK_NAME`      | `pt-br.react.dev` | Fork repository name                                      |
| `REPO_UPSTREAM_OWNER` | `reactjs`         | Upstream owner username/organization[^repo-upstream-test] |
| `REPO_UPSTREAM_NAME`  | `pt-br.react.dev` | Upstream repository name                                  |
| `GH_REQUEST_TIMEOUT`  | `30000`           | GitHub API timeout (milliseconds)                         |
| `GH_PAT_TOKEN`        | —                 | Fallback PAT for 403 errors[^gh-pat-token]                |

</details>

<details>
<summary><b>LLM Configuration</b></summary>

| Variable             | Default                                    | Description                                    |
| -------------------- | ------------------------------------------ | ---------------------------------------------- |
| `LLM_MODEL`          | `google/gemini-2.0-flash-exp:free`         | Model ID for translation                       |
| `LLM_API_BASE_URL`   | `https://openrouter.ai/api/v1`             | LLM API endpoint                               |
| `OPENAI_PROJECT_ID`  | —                                          | Optional: OpenAI project ID for tracking       |
| `MAX_TOKENS`         | `8192`                                     | Maximum tokens per LLM response                |
| `HEADER_APP_URL`     | `package.json` field `homepage`            | App URL for OpenRouter `HTTP-Referer` tracking |
| `HEADER_APP_TITLE`   | `package.json` fields `name` and `version` | App title for OpenRouter `X-Title`             |
| `MAX_RETRY_ATTEMPTS` | `3`                                        | Maximum number of retries for LLM API requests |

</details>

<details>
<summary><b>Translation Settings</b></summary>

| Variable                                | Default | Description                                                                                                                                                                                   |
| --------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `TARGET_LANGUAGE`                       | `pt-br` | React locale for translated output; in Actions, `workflow.yml` sets this from `matrix.lang`                                                                                                   |
| `SOURCE_LANGUAGE`                       | `en`    | Source locale for detection labels; React English docs — default `en`, omit in CI                                                                                                             |
| `BATCH_SIZE`                            | `1`     | Files to process in parallel                                                                                                                                                                  |
| `TRANSLATION_GUIDELINES_FILE`           | —       | Override guidelines filename (skips auto-discovery)                                                                                                                                           |
| `MASK_VERBATIM_LARGE_FENCES`            | `false` | When `true`, very large fenced code blocks are sent as short HTML placeholders to the LLM and restored afterward (saves tokens; prose **inside** those fences is not translated while masked) |
| `MASK_VERBATIM_LARGE_FENCES_MIN_TOKENS` | `120`   | Tiktoken-based threshold (same estimator as chunking) for treating a fence as verbatim when masking is enabled                                                                                |
| `LLM_MAX_REQUESTS_PER_MINUTE`           | `0`     | Max LLM requests per rolling minute (`0` disables); see schema JSDoc for OpenRouter free-tier use                                                                                             |
| `MAX_LLM_CONCURRENCY`                   | `4`     | Concurrent LLM requests                                                                                                                                                                       |

</details>

<details>
<summary><b>Development / debug</b></summary>

| Variable         | Default       | Description                                                            |
| ---------------- | ------------- | ---------------------------------------------------------------------- |
| `NODE_ENV`       | `development` | Runtime environment                                                    |
| `LOG_LEVEL`      | `info`        | Logging verbosity (`trace`\|`debug`\|`info`\|`warn`\|`error`\|`fatal`) |
| `LOG_TO_CONSOLE` | `true`        | Enable console logging in addition to file logs                        |

</details>

<details>
<summary><b>GitHub Actions (set by the runner)</b></summary>

Optional; used for workflow run links in PR bodies and progress comments:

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

## Troubleshooting

### Common issues

| Error                                                   | Solution                                                           |
| ------------------------------------------------------- | ------------------------------------------------------------------ |
| `GH_TOKEN: String must contain at least 1 character(s)` | Set `GH_TOKEN` and `LLM_API_KEY` in `.env`                         |
| GitHub API error (`404` / `403` / `429`)                | Verify repository and token scope; tool auto-retries on rate limit |
| LLM API error (quota / rate limit)                      | Check API credits; switch providers via `LLM_API_BASE_URL`         |

### Debug mode

`LOG_LEVEL="debug" bun run dev`

Workflow-level failures: [Workflow — Error recovery](Workflow#error-recovery).

---

[^gh-pat-token]: Optional fallback token for permission-related failures. When the primary `GH_TOKEN` receives a `403` (`Forbidden`) error, the client automatically retries with this PAT. Useful when GitHub App tokens have different permission scopes than PATs for certain operations.

[^repo-upstream-test]: For dry runs, set to your GitHub username in `.env` or repository variable `REPO_UPSTREAM_OWNER` so PRs open against your fork; the translation workflow applies this to every matrix locale (see `.github/workflows/workflow.yml`).
