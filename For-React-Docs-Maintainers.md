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

## Review feedback the bot can apply

After you comment on an open bot PR, the next translate-react run on that file will **not** treat the PR as finished. It keeps the same branch and PR, then tries to apply your feedback in this order:

1. **Mechanical patch** (no LLM): exact text from a `diff` fence or a before/after code block
2. **Section re-translation** (LLM on one heading range only): when your comment names the section `{/*slug*/}`
3. **Full re-translation** (last resort): entire file from upstream English again

Only **repository members, owners, and collaborators** count as maintainer feedback. Comments must be posted **after** the latest `docs: translate …` commit on the PR branch. Generic prose (“please fix the glossary”) still triggers a re-run but usually falls through to step 3 unless you use one of the formats below.

### When to use each format

| Goal                                             | Use                                                              |
| ------------------------------------------------ | ---------------------------------------------------------------- |
| One line or heading tweak                        | `diff` fence (preferred)                                         |
| Replace a wrong translated excerpt (whole block) | `**Traduzido…**` + `Sugestão de correção:` blocks (see below)    |
| Fix one section (wording, terminology)           | Mention the heading slug `{/*…*/}`; optional before/after blocks |
| Broad or subjective review                       | Any text (bot re-translates the full file)                       |

### 1. Single-line or small edits (`diff`)

Use a fenced **`diff`** block. Each `-` line must be immediately followed by a matching `+` line. The bot replaces the `-` text with the `+` text only when that exact `-` string appears **once** in the file.

````markdown
```diff
-## Solução de problemas {/*troubleshooting*/}
+## Solução de Problemas {/*troubleshooting*/}
```
````

Do not change slug comments (`{/*…*/}`) unless you intend to change anchors. The `-` / `+` lines must match the file on the PR branch **exactly** (spacing, punctuation).

### 2. Replace a translated block (before / after)

For a multi-line mistake, label the buggy excerpt and the correction. Headings must match the labels below (Portuguese labels used on pt-br.react.dev today).

````markdown
**Traduzido (com o bug):**

```markdown
### Otimizando para fora de uma animação {/_opting-out-of-an-animation_/}

Você pode usar a classe "none" para otimizar para fora de uma animação.
```

Sugestão de correção:

```markdown
### Desativando uma animação {/_opting-out-of-an-animation_/}

Você pode usar a classe "none" para desativar uma animação.
```
````

The bot swaps the first block for the second when both appear in your comment and the “buggy” block matches the PR file exactly once.

### 3. Section-scoped re-translation (slug)

Include the **slug comment** from the heading line in the PR file, e.g. `{/*opting-out-of-an-animation*/}`. The bot re-translates only that section from upstream English and merges it back, using your comment as hints.

You can combine this with the before/after blocks above, or write a short explanation next to the slug:

```markdown
Na seção com `{/*opting-out-of-an-animation*/}`: “opt-out” deve ser “desativar”, não “otimizar para fora”.
```

The slug must exist on a heading in the translated file. Other sections are left unchanged.

### What does not auto-apply

- Comments with no `diff`, no slug, and no Traduzido/Sugestão pair → full re-translation
- `-` text that appears zero or more than once in the file
- Edits to upstream English only (the bot patches the **translation** on the fork branch)
- Review on PRs that are closed or already merged

If you are unsure, use the **`diff`** format for the smallest change; it is the most reliable.

## Progress comments

Run summaries are posted on the **translate-react runner** repository (not on the locale fork). Comments start with the GitHub Actions ref, workflow name, and run ID. They list PRs **opened in that run** (`pullRequestProgress === Created`), not every open PR on the fork.

## Tool issues

Use the [Bug report](https://github.com/NivaldoFarias/translate-react/issues/new?template=bug_report.yml) issue template on translate-react. Include:

- Link to the locale PR
- Tool version from the PR body or Actions log
- Locale and file path if relevant
- Surface (Actions vs local CLI) and logs when you have them

Security concerns: [`SECURITY.md`](https://github.com/NivaldoFarias/translate-react/blob/main/SECURITY.md). See also [FAQ](FAQ).
