For people who review PRs on `reactjs/<lang>.react.dev` forks. Operators (fork Actions, secrets, polling) should use [Workflow: Operating translate-react (forks)](Workflow#operating-translate-react-forks) and [Configuration](Configuration).

## Bot PRs

- Author: [translate-react bot](https://github.com/apps/translate-react-bot) by default; falls back to the fork owner when the bot is not installed
- Branch: `translate/<path>` (one branch per file under `src/content/`)
- Source for translation: upstream default branch on `reactjs/<lang>.react.dev`, not the fork topic branch
- Body: **draft** opening paragraph (manual validation before merge), optional stale-PR `> [!NOTE]`, `> [!TIP]` link to this page, optional advisory validation `<details>` when guards report issues
- Operator metadata (model, tokens, content ratio, runner version) is logged at `debug` when the PR is built, not shown in the PR body

Bot PRs are **drafts for locale contributors**, not merge-ready translations. Validate the content manually before merging. If you find issues, fix them on the `translate/…` branch (push commits or open a PR targeting that branch on the fork) or use **Request changes** / issue comments on the bot PR.

## When a PR is treated as finished

An open bot PR is **skipped** on the next run only when all of the following hold:

- The PR is mergeable with its base (no conflicts)
- Fork content on the translation branch reads as translated (language detection)

Pending **`CHANGES_REQUESTED`** reviews do **not** invalidate the PR or trigger a new translation on poll. Fix issues on the branch yourself, ask the fork operator for a [targeted file re-translation](Workflow#targeted-file-re-translation), or close the PR and let a later upstream change queue a fresh run.

See [Workflow: Stage 4](Workflow#stage-4-file-filtering) and [Stage 5](Workflow#stage-5-batch-translation).

## Conflicted or stale PRs

If an open PR on the same path cannot merge with its base (`out_of_sync`), discovery **keeps the file in the work queue** and does not close the PR during discovery. During translation, the branch is refreshed from the current upstream source and **the same PR is reused** (not closed or recreated); its body is updated with a `> [!NOTE]` about the refresh. An open PR with a qualifying `APPROVED` review is preserved the same way even for other invalid reasons. Only an unapproved PR invalid for a reason other than `out_of_sync` gets commented on and closed before a fresh branch and PR are created.

## Review checklist

- Glossary / locale guidelines followed (upstream `GLOSSARY.md` is passed to the model)
- Frontmatter: `title` unchanged; `description` translated; YAML values on a **single line**
- Fenced code: function, class, and hook identifiers unchanged; static JSX demo text inside fences unchanged (enforced by the `fenceJsxStaticText` guard on pt-br and similar locale rules elsewhere)
- Links and paths: no unrelated file edits; one file per PR when possible; MDN docs links should use the target locale slug (mechanical rewrite runs before guards)
- Human-review opening paragraph in the PR body: treat as a **draft** that needs manual validation, not optional flavor text
- Advisory validation `<details>` (when present): mechanical checks failed but the PR still opened; fix listed items before merge

## Applying review feedback

The runner does **not** re-translate from pull request review text automatically. After **Request changes**, you can:

1. **Edit on the branch** (usual path): fix the translation on the `translate/…` branch yourself, push, then re-request review.
2. **Ask the fork operator** to run a [targeted file re-translation](Workflow#targeted-file-re-translation) for that path when a full LLM refresh with updated locale rules is preferable to hand-editing.

### Practical workflow (manual edits)

1. Check out the PR branch locally or use the GitHub web editor on the fork
2. Apply glossary, locale, and structural fixes directly in the markdown file
3. Push commits to the same branch; the open PR updates automatically
4. Resolve the review thread when satisfied

Use the review UI to record what was wrong; that history is for humans, not for an automated follow-up pass.

### Writing useful review notes

Even though the bot will not parse reviews automatically, clear notes help the next human editor:

- Quote the wrong excerpt and state the expected wording or terminology
- Reference glossary terms or locale rules when relevant
- For heading fixes, include the slug comment from the file (e.g. `{/*troubleshooting*/}`)

Example review body:

```markdown
Na seção `{/*opting-out-of-an-animation*/}`: “opt-out” deve ser “desativar”, não “otimizar para fora”.
```

### When upstream changes again

If English source changes on `reactjs/<lang>.react.dev` while your PR is open, poll may refresh the same branch from upstream (`out_of_sync`). That is a full re-translation from current English, not a review-driven fix. Re-check your manual edits after such a refresh.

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
