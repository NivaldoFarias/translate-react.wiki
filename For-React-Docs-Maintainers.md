# For React Docs Maintainers

For people who review PRs on `reactjs/<lang>.react.dev` forks. Operators (fork Actions, secrets, polling) should use [Workflow — Operating translate-react (forks)](Workflow#operating-translate-react-forks) and [Configuration](Configuration).

## Bot PRs

- Author: [translate-react bot](https://github.com/apps/translate-react-bot) per default, fallbacks to fork owner when bot is not installed
- Branch: `translate/<path>` (one branch per file under `src/content/`)
- Source for translation: upstream default branch on `reactjs/<lang>.react.dev`, not the fork topic branch
- Body includes a maintainer link to this page (locale-specific wording from the PR template)
- Technical block: generation date, branch, LLM model, workflow run link when available

## Conflicted or stale PRs

If an older PR on the same path cannot merge, discovery **keeps the file in the work queue** and does not close the old PR during discovery. A later run may open a **new** PR whose body can include an `> [!IMPORTANT]` notice about the conflicting PR (see [Workflow — Stage 4](Workflow#stage-4-file-filtering) and [Stage 5](Workflow#stage-5-batch-translation)).

## Review checklist

- Glossary / locale guidelines followed (upstream `GLOSSARY.md` is passed to the model)
- Frontmatter: `title` unchanged; `description` translated; YAML values on a **single line**
- Fenced code: function, class, and hook identifiers unchanged; only prose outside fences changes
- Links and paths: no unrelated file edits; one file per PR when possible
- Human-review `> [!IMPORTANT]` block in the PR body: treat as required maintainer attention, not optional flavor text

## Progress comments

Run summaries are posted on the **translate-react runner** repository (not on the locale fork). Comments start with the GitHub Actions ref, workflow name, and run ID. They list PRs **opened in that run** (`pullRequestProgress === Created`), not every open PR on the fork.

## Tool issues

Use the [Bug report](https://github.com/NivaldoFarias/translate-react/issues/new?template=bug_report.yml) issue template on translate-react. Include:

- Link to the locale PR
- Tool version from the PR body or Actions log
- Locale and file path if relevant
- Surface (Actions vs local CLI) and logs when you have them

Security concerns: [`SECURITY.md`](https://github.com/NivaldoFarias/translate-react/blob/main/SECURITY.md). See also [FAQ](FAQ).
