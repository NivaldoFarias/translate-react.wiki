# FAQ

## Where is the full documentation?

On this wiki. The repository [README](https://github.com/NivaldoFarias/translate-react/blob/main/README.md) is the entry hub with links here.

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

## Is 1.0 the current release goal?

No. The project is `0.x` until `reactjs` org maintainers can install the bot on a locale repo with minimal setup. See [Workflow — Stable 1.x expectations](Workflow#stable-1x-expectations).

## Where did `docs/` go?

Content moved to this wiki (drafts in `.cursor/wiki/` until published). `CHANGELOG.md` and `SECURITY.md` stay in the repo.
