For people who review PRs on `reactjs/<lang>.react.dev` forks. Operators (fork Actions, secrets, polling) should use [Workflow — Operating translate-react (forks)](Workflow#operating-translate-react-forks) and [Configuration](Configuration).

## Bot PRs

- Author: [translate-react bot](https://github.com/apps/translate-react-bot) by default; falls back to the fork owner when the bot is not installed
- Branch: `translate/<path>` (one branch per file under `src/content/`)
- Source for translation: upstream default branch on `reactjs/<lang>.react.dev`, not the fork topic branch
- Body: locale intro, optional stale-PR `> [!NOTE]`, required human-review `> [!IMPORTANT]`, optional advisory `> [!WARNING]` validation table, and a link to this page
- Operator metadata (model, tokens, content ratio, runner version) is logged at `debug` when the PR is built, not shown in the PR body

## When a PR is treated as finished

An open bot PR is **skipped** on the next run only when all of the following hold:

- The PR is mergeable with its base (no conflicts)
- Fork content on the translation branch reads as translated (language detection)
- No **member, owner, or collaborator** left an issue comment on the PR **after** the latest `docs: translate …` commit on that branch

Otherwise the file stays in the work queue. See [Workflow — Stage 4](Workflow#stage-4-file-filtering) and [Stage 5](Workflow#stage-5-batch-translation).

## Conflicted or stale PRs

If an older PR on the same path cannot merge, discovery **keeps the file in the work queue** and does not close the old PR during discovery. During translation, the workflow may close the conflicted PR, delete the branch, and open a **new** PR whose body can include a `> [!NOTE]` about the closed PR.

## Review checklist

- Glossary / locale guidelines followed (upstream `GLOSSARY.md` is passed to the model)
- Frontmatter: `title` unchanged; `description` translated; YAML values on a **single line**
- Fenced code: function, class, and hook identifiers unchanged; static JSX demo text inside fences unchanged (enforced by the `fenceJsxStaticText` guard on pt-br and similar locale rules elsewhere)
- Links and paths: no unrelated file edits; one file per PR when possible
- Human-review `> [!IMPORTANT]` block in the PR body: treat as required maintainer attention, not optional flavor text
- `> [!WARNING]` advisory table (when present): mechanical checks failed but the PR still opened; fix listed items before merge

## Review feedback the bot applies

When maintainer feedback invalidates an otherwise valid PR, the next run:

1. **Reuses** the same `translate/…` branch and open PR
2. **Re-translates the entire file** from current upstream English (one LLM pass)
3. Injects your PR issue-comment bodies into the LLM system prompt under **MAINTAINER REVIEW**

There is **no** mechanical `diff` parsing, slug-scoped re-translation, or before/after block swapping today. Write feedback the model can follow on a full pass.

### Who counts and when

| Rule                 | Detail                                                                                  |
| -------------------- | --------------------------------------------------------------------------------------- |
| Authors              | Repository **members**, **owners**, and **collaborators** only                          |
| Timing               | Comment must be posted **after** the latest `docs: translate …` commit on the PR branch |
| Closed or merged PRs | Ignored                                                                                 |

### Writing effective feedback

- Quote the wrong excerpt and state the expected wording or terminology
- Reference glossary terms or locale rules when relevant
- For heading fixes, include the slug comment from the file (e.g. `{/*troubleshooting*/}`) so the model can locate the section
- Before/after examples and `diff`-style snippets are fine as **hints**; the runner does not apply them mechanically

Example:

```markdown
Na seção `{/*opting-out-of-an-animation*/}`: “opt-out” deve ser “desativar”, não “otimizar para fora”.
```

### What does not trigger remediation

- Comments from outside collaborators or bots (except where noted in runner constants)
- Comments on closed or merged PRs
- Feedback posted before the latest runner translation commit on the branch

## Progress comments

Run summaries are posted as **new comments** on the open **Translation Progress** issue on the **upstream locale repository** (`reactjs/<lang>.react.dev`), not on the translate-react runner repo.

When the workflow runs in GitHub Actions, the comment prefix links to the workflow run and `` `translate-react@<version>` `` (from `package.json` at run time). The body lists pull requests from **that run only**, in two sections when both apply:

- **Created** — a new PR was opened (`pullRequestProgress === created`)
- **Updated** — an existing open PR received a new commit (`pullRequestProgress === reused`)

See [Workflow — Stage 6: Progress Reporting](Workflow#stage-6-progress-reporting).

## Tool issues

Use the [Bug report](https://github.com/NivaldoFarias/translate-react/issues/new?template=bug_report.yml) issue template on translate-react. Include:

- Link to the locale PR
- Tool version from the progress-comment prefix, Actions log, or `package.json` on the ref that ran
- Locale and file path if relevant
- Surface (Actions vs local CLI) and logs when you have them

Security concerns: [`SECURITY.md`](https://github.com/NivaldoFarias/translate-react/blob/main/SECURITY.md). See also [FAQ](FAQ).
