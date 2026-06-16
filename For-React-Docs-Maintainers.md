For people who review PRs on `reactjs/<lang>.react.dev` forks. Operators (fork Actions, secrets, polling) should use [Workflow: Operating translate-react (forks)](Workflow#operating-translate-react-forks) and [Configuration](Configuration).

## Bot PRs

- Author: [translate-react bot](https://github.com/apps/translate-react-bot) by default; falls back to the fork owner when the bot is not installed
- Branch: `translate/<path>` (one branch per file under `src/content/`)
- Source for translation: upstream default branch on `reactjs/<lang>.react.dev`, not the fork topic branch
- Body: human-review opening paragraph, optional stale-PR `> [!NOTE]`, `> [!TIP]` link to this page, optional advisory validation `<details>` when guards report issues
- Operator metadata (model, tokens, content ratio, runner version) is logged at `debug` when the PR is built, not shown in the PR body

## When a PR is treated as finished

An open bot PR is **skipped** on the next run only when all of the following hold:

- The PR is mergeable with its base (no conflicts)
- Fork content on the translation branch reads as translated (language detection)
- No unresolved **`CHANGES_REQUESTED`** pull request review from a qualifying reviewer **after** the latest `docs: translate …` commit on that branch

Otherwise the file stays in the work queue. See [Workflow: Stage 4](Workflow#stage-4-file-filtering) and [Stage 5](Workflow#stage-5-batch-translation).

## Conflicted or stale PRs

If an older PR on the same path cannot merge, discovery **keeps the file in the work queue** and does not close the old PR during discovery. During translation, the workflow may close the conflicted PR, delete the branch, and open a **new** PR whose body can include a `> [!NOTE]` about the closed PR.

## Review checklist

- Glossary / locale guidelines followed (upstream `GLOSSARY.md` is passed to the model)
- Frontmatter: `title` unchanged; `description` translated; YAML values on a **single line**
- Fenced code: function, class, and hook identifiers unchanged; static JSX demo text inside fences unchanged (enforced by the `fenceJsxStaticText` guard on pt-br and similar locale rules elsewhere)
- Links and paths: no unrelated file edits; one file per PR when possible
- Human-review opening paragraph in the PR body: treat as required maintainer attention, not optional flavor text
- Advisory validation `<details>` (when present): mechanical checks failed but the PR still opened; fix listed items before merge

## Review feedback the bot applies

When review feedback invalidates an otherwise valid PR, the next run:

1. **Reuses** the same `translate/…` branch and open PR
2. **Re-translates the entire file** from current upstream English (one LLM pass)
3. Injects your **`CHANGES_REQUESTED` review bodies** and matching **inline review comments** into the LLM system prompt under **MAINTAINER REVIEW**

There is **no** mechanical `diff` parsing, slug-scoped re-translation, or before/after block swapping today. Write feedback the model can follow on a full pass.

### Who counts and when

| Rule                 | Detail                                                                                              |
| -------------------- | --------------------------------------------------------------------------------------------------- |
| Trigger              | Submit a pull request review with **Request changes** (`CHANGES_REQUESTED`)                         |
| Authors              | Repository **members**, **owners**, **collaborators**, and **contributors**                         |
| Timing               | Review must be submitted **after** the latest `docs: translate …` commit on the PR branch           |
| Superseded           | If your **newest** review after that commit is **Approve** or **Comment**, remediation does not run |
| Closed or merged PRs | Ignored                                                                                             |

> [!IMPORTANT]
> Use **Request changes** on the PR review UI for actionable fixes. Conversation comments and `@`-mentions do not trigger automated remediation. Inline diff comments count when they are part of a **`CHANGES_REQUESTED`** review; put broader instructions in the review summary when possible.

### Writing effective feedback

- Put actionable instructions in the **review body** (the summary GitHub shows with your review decision) or in **inline comments** on the diff when you submit **Request changes**
- Quote the wrong excerpt and state the expected wording or terminology
- Reference glossary terms or locale rules when relevant
- For heading fixes, include the slug comment from the file (e.g. `{/*troubleshooting*/}`) so the model can locate the section
- Before/after examples and `diff`-style snippets are fine as **hints**; the runner does not apply them mechanically

Example review body:

```markdown
Na seção `{/*opting-out-of-an-animation*/}`: “opt-out” deve ser “desativar”, não “otimizar para fora”.
```

### What does not trigger remediation

- PR conversation comments without a **`CHANGES_REQUESTED`** review
- **`Comment`** or **`Approve`** reviews when that is your latest review after the runner commit
- Reviews from outside collaborators (`NONE`, `FIRST_TIMER`, etc.) and bots (`github-actions[bot]`, `vercel[bot]`)
- Reviews submitted before the latest runner translation commit on the branch
- Comments on closed or merged PRs

## Progress comments

Run summaries are posted as **new comments** on the open **Translation Progress** issue on the **upstream locale repository** (`reactjs/<lang>.react.dev`), not on the translate-react runner repo.

When the workflow runs in GitHub Actions, the comment prefix links to the workflow run and `` `translate-react@<version>` `` (from `package.json` at run time). The body lists pull requests from **that run only**, in two sections when both apply:

- **Created** — a new PR was opened (`pullRequestProgress === created`)
- **Updated** — an existing open PR received a new commit (`pullRequestProgress === reused`)

See [Workflow: Stage 6: Progress Reporting](Workflow#stage-6-progress-reporting).

## Tool issues

Use the [Bug report](https://github.com/NivaldoFarias/translate-react/issues/new?template=bug_report.yml) issue template on translate-react. Include:

- Link to the locale PR
- Tool version from the progress-comment prefix, Actions log, or `package.json` on the ref that ran
- Locale and file path if relevant
- Surface (Actions vs local CLI) and logs when you have them

Security concerns: [`SECURITY.md`](https://github.com/NivaldoFarias/translate-react/blob/main/SECURITY.md). See also [FAQ](FAQ).
