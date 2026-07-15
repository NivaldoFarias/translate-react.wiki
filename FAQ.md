## Where is the full documentation?

This wiki holds operator and maintainer depth. The [repository README](https://github.com/NivaldoFarias/translate-react/blob/main/README.md) is the entry hub: **How it works**, quick start, prerequisites, and links here. See also the README [Documentation](https://github.com/NivaldoFarias/translate-react/blob/main/README.md#documentation) table.

## Where are environment variable tables?

[Configuration](Configuration) (schema: [`env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/schemas/env.schema.ts)).

## Why did poll not run translation?

Upstream SHA unchanged since the last successful run for that locale (`UPSTREAM_SHA_*` variables). See [Workflow: Automated upstream polling](Workflow#automated-upstream-polling).

## Do I need an LLM API key?

Yes on forks that run Actions. There is no hosted backend.

## Local run without GitHub?

Use `tests/integration/workflow.integration.spec.ts` with mocked GitHub. See [Workflow: Local LLM exercise](Workflow#local-llm-exercise-integration-tests).

## Maintainer vs operator?

- **Maintainer**: reviews translation PRs → [For React Docs Maintainers](For-React-Docs-Maintainers)
- **Operator**: fork Actions, secrets, polling → [Workflow: Operating translate-react (forks)](Workflow#operating-translate-react-forks)

## How does markdown body translation work?

By default the runner translates prose **segments** (AST extract → structured `segmentBatch` LLM calls → offset reinsert). Fenced code, inline code, MDX expressions, and JSX wrappers stay frozen. There is no env flag to toggle this path.

When remark reports parse warnings, or segment batches fail after in-batch recovery, the runner falls back to legacy full-body translation (optional `MASK_VERBATIM_LARGE_FENCES`, then direct or chunked LLM). See [Workflow: Markdown body translation](Workflow#markdown-body-translation).

## Why did a page use full-body fallback?

Check logs at `LOG_LEVEL=debug` for `Segment extraction unsafe` or `Segment batch translation failed; falling back to full-body translation`. Common causes: remark parse warnings on unusual MDX, or persistent batch failures after split and per-segment retries. Fallback is expected and safe; the file still translates.

## How do I fix a bot PR after requesting changes?

**Maintainers:** edit the file on the PR branch and push. The runner does not re-translate from review text. See [For React Docs Maintainers: Applying review feedback](For-React-Docs-Maintainers#applying-review-feedback).

**Fork operators:** for one file with an open PR, use [Workflow: Targeted file re-translation](Workflow#targeted-file-re-translation) (`file_path` in Actions or `--file` locally) instead of re-running the whole locale.

## How do I report a bug or request a feature?

Open an issue on [translate-react](https://github.com/NivaldoFarias/translate-react/issues/new/choose). Use **Bug report** for failures (include tool version, surface, and locale). Use **Feature request** for enhancements or new locales. Security issues: [GitHub Security Advisories](https://github.com/NivaldoFarias/translate-react/security/advisories/new) or [`SECURITY.md`](https://github.com/NivaldoFarias/translate-react/blob/main/SECURITY.md).

## How do I sponsor the project?

[Sponsor on GitHub](https://github.com/sponsors/NivaldoFarias). The repository [FUNDING.yml](https://github.com/NivaldoFarias/translate-react/blob/main/.github/FUNDING.yml) drives the **Sponsor** button on the main repo.

## Where is the Code of Conduct?

[`CODE_OF_CONDUCT.md`](https://github.com/NivaldoFarias/translate-react/blob/main/CODE_OF_CONDUCT.md) in the main repository.

## Is 1.0 the current release goal?

No. The project is `0.x` until `reactjs` org maintainers can install the bot on a locale repo with minimal setup. See [Workflow: Stable 1.x expectations](Workflow#stable-1x-expectations).

## Where are smoke run outputs?

Gitignored `artifacts/smoke/` locally; failed CI smoke jobs and manual [`smoke.yml`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/workflows/smoke.yml) runs upload the same tree as a zip artifact. See [Workflow: Manual workflow smoke](Workflow#manual-workflow-smoke-smokeyml) and [CONTRIBUTING: Workflow smoke](https://github.com/NivaldoFarias/translate-react/blob/main/CONTRIBUTING.md#workflow-smoke).

## When does CI run real-LLM smoke?

On pull requests only, when the diff touches `src/app/services/translator/`, `src/app/services/runner/`, or `src/app/locales/`. Required `pt-br` job blocks merge; other configured locales run as optional matrix jobs. See [Workflow: CI workflow smoke gate](Workflow#ci-workflow-smoke-gate).

## Where did `docs/` go?

Content moved to this wiki (drafts in `.cursor/wiki/` until published). `CHANGELOG.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` stay in the repo.
