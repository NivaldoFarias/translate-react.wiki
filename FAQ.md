# FAQ

## Where is the full documentation?

This wiki holds operator and maintainer depth. The [repository README](https://github.com/NivaldoFarias/translate-react/blob/main/README.md) is the entry hub: **How it works**, quick start, prerequisites, and links here. See also the README [Documentation](https://github.com/NivaldoFarias/translate-react/blob/main/README.md#documentation) table.

## Where are environment variable tables?

[Configuration](Configuration) (schema: [`env.schema.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/schemas/env.schema.ts)).

## Why did poll not run translation?

Upstream SHA unchanged since the last successful run for that locale (`UPSTREAM_SHA_*` variables). See [Workflow — Automated upstream polling](Workflow#automated-upstream-polling).

## Do I need an LLM API key?

Yes on forks that run Actions. There is no hosted backend.

## Local run without GitHub?

Use `tests/integration/workflow.integration.spec.ts` with mocked GitHub. See [Workflow — Local LLM exercise](Workflow#local-llm-exercise-integration-tests).

## Maintainer vs operator?

- **Maintainer**: reviews translation PRs → [For React Docs Maintainers](For-React-Docs-Maintainers)
- **Operator**: fork Actions, secrets, polling → [Workflow — Operating translate-react (forks)](Workflow#operating-translate-react-forks)

## How does maintainer PR feedback work?

Comment on an open bot PR after the latest runner commit. The next run reuses the branch and PR, then **full re-translates** the file with your comment bodies in the LLM prompt. There is no mechanical `diff` application. Details: [For React Docs Maintainers — Review feedback](For-React-Docs-Maintainers#review-feedback-the-bot-applies).

## How do I report a bug or request a feature?

Open an issue on [translate-react](https://github.com/NivaldoFarias/translate-react/issues/new/choose). Use **Bug report** for failures (include tool version, surface, and locale). Use **Feature request** for enhancements or new locales. Security issues: [GitHub Security Advisories](https://github.com/NivaldoFarias/translate-react/security/advisories/new) or [`SECURITY.md`](https://github.com/NivaldoFarias/translate-react/blob/main/SECURITY.md).

## How do I sponsor the project?

[Sponsor on GitHub](https://github.com/sponsors/NivaldoFarias). The repository [FUNDING.yml](https://github.com/NivaldoFarias/translate-react/blob/main/.github/FUNDING.yml) drives the **Sponsor** button on the main repo.

## Where is the Code of Conduct?

[`CODE_OF_CONDUCT.md`](https://github.com/NivaldoFarias/translate-react/blob/main/CODE_OF_CONDUCT.md) in the main repository.

## Is 1.0 the current release goal?

No. The project is `0.x` until `reactjs` org maintainers can install the bot on a locale repo with minimal setup. See [Workflow — Stable 1.x expectations](Workflow#stable-1x-expectations).

## Where did `docs/` go?

Content moved to this wiki (drafts in `.cursor/wiki/` until published). `CHANGELOG.md`, `SECURITY.md`, and `CODE_OF_CONDUCT.md` stay in the repo.
