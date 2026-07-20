Layout and services for the `translate-react` repository. Run order and stages: [Workflow](Workflow). Environment variables: [Configuration](Configuration). Community files (Dependabot, issue/PR templates, funding, code of conduct): [Workflow: GitHub repository settings (maintainers)](Workflow#github-repository-settings-maintainers).

## Source tree

```plaintext
src/
├── app/                    # translation CLI
│   ├── main.ts
│   ├── composition.ts
│   ├── schemas/env.schema.ts
│   ├── constants/
│   ├── clients/
│   ├── services/
│   │   ├── runner/workflow/
│   │   ├── translator/
│   │   ├── github/types.ts
│   │   └── …
│   ├── locales/
│   │   ├── index.ts
│   │   ├── types.ts
│   │   ├── registry.ts
│   │   ├── locale.service.ts
│   │   ├── module-layout.constants.ts
│   │   ├── rules.util.ts
│   │   ├── guard-labels.util.ts
│   │   ├── pr-body.builder.ts
│   │   ├── repairs/
│   │   │   ├── index.ts
│   │   │   ├── types.ts
│   │   │   ├── repairs.factory.ts
│   │   │   ├── repairs.util.ts
│   │   │   └── registry.ts
│   │   └── <lang>/
│   │       ├── locale.ts
│   │       ├── rules.ts
│   │       └── repairs/
│   │           ├── index.ts
│   │           ├── constants.ts
│   │           └── definition.ts
│   └── utils/common.util.ts
├── ci/                     # GitHub Actions helpers
│   ├── actions/            # poll-upstream, resolve-matrix
│   ├── schemas/env.schema.ts
│   ├── services/upstream/
│   └── utils/
└── shared/                 # errors, logger, bare Octokit, shared Zod
    ├── schemas/
    ├── constants/
    ├── clients/octokit/
    └── utils/
```

## Import rules

- **`github/`** and **`locales/`** use `@/app/services/github/types` and `@/app/locales/types`. They must not import `@/app/services/runner/`.
- **`ci/**`** must not import `app/\*\*` runner/composition.
- **`app/**`** must not import `ci/\*\*`.
- **`shared/**`** must not import `app/**`or`ci/**`.
- New singletons belong in [`composition.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/composition.ts).

## Tests and commands

`tests/` mirrors `src/` where practical. CI specs: `tests/ci/schemas/`, `tests/ci/services/upstream/`. Fixtures: `tests/fixtures/md/`.

| Task       | Command                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------- |
| Run        | `bun run start`                                                                             |
| Dev        | `bun run dev`                                                                               |
| Test       | `bun run test`                                                                              |
| Type check | `bun run type-check`                                                                        |
| Lint       | `bun run lint` (ESLint + `eslint-plugin-yml` on `.github` YAML + `actionlint` on workflows) |

## System overview

[`main.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/main.ts) imports `runnerService` from [`composition.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/composition.ts). **RunnerService** drives GitHub, translator, language detector, and cache (see [Workflow](Workflow)). **GitHubService** and **TranslatorService** call the GitHub REST API and the configured LLM endpoint. Errors reach [`handleTopLevelError`](https://github.com/NivaldoFarias/translate-react/blob/main/src/shared/errors/error.helpers.ts) in `main.ts` (Pino, then `process.exit(1)`).

```mermaid
graph TB
    subgraph "Entry Point"
        CLI[CLI / main.ts]
        Comp[composition.ts]
    end

    subgraph "Orchestration Layer"
        Runner[Runner Service]
    end

    subgraph "Domain Services"
        GitHub[GitHub Service]
        Translator[Translator Service]
        LangDetector[Language Detector]
        Cache[Cache Service]
        CommentBuilder[Comment Builder]
    end

    subgraph "Cross-Cutting Concerns"
        ErrorHandler[Top-Level Error Handler]
        Logger[Pino Logger]
    end

    subgraph "External Systems"
        GitHubAPI[GitHub REST API]
        LLMAPI[LLM API<br/>OpenAI/OpenRouter]
    end

    CLI --> Comp
    Comp --> Runner
    Runner --> GitHub
    Runner --> Translator
    Runner --> LangDetector
    Runner --> Cache

    GitHub --> GitHubAPI
    Translator --> LLMAPI
    Translator --> LangDetector

    CLI -.-> ErrorHandler
    ErrorHandler --> Logger

    classDef entryPoint fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    classDef orchestration fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef domain fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    classDef external fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    classDef crossCutting fill:#fce4ec,stroke:#c2185b,stroke-width:2px

    class CLI entryPoint
    class Runner orchestration
    class GitHub,Translator,LangDetector,Cache,CommentBuilder domain
    class GitHubAPI,LLMAPI external
    class ErrorHandler,Logger crossCutting
```

## Service architecture

A single **GitHubService** exposes all GitHub operations, internally composing five implementation classes:

```mermaid
classDiagram
    class GitHubService {
        -repository: GitHubRepository
        -repositoryContent: GitHubRepositoryContent
        -pullRequest: GitHubPullRequest
        -progressIssue: GitHubProgressIssue
        -branch: GitHubBranch
    }
    class GitHubRepository {
        +getDefaultBranch()
        +getRepositoryTree()
        +syncFork()
    }
    class GitHubRepositoryContent {
        +getFile()
        +commitTranslation()
    }
    class GitHubPullRequest {
        +createPullRequest()
        +updatePullRequestBody()
        +checkPullRequestStatus()
    }
    class GitHubProgressIssue {
        +commentCompiledResultsOnIssue()
    }
    class GitHubBranch {
        +createBranch()
        +getBranch()
        +refreshTranslationBranchPreservePr()
        +deleteBranch()
    }
    GitHubService *-- GitHubRepository
    GitHubService *-- GitHubRepositoryContent
    GitHubService *-- GitHubPullRequest
    GitHubService *-- GitHubProgressIssue
    GitHubService *-- GitHubBranch
```

## Core services

### Runner Service

Code under `src/app/services/runner/`. [`RunnerService.run()`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/runner/runner.service.ts) keeps `RunnerState` in memory and delegates to workflow stages in [`runner/workflow/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/services/runner/workflow) (discovery, batch, PR). Details: [Workflow](Workflow).

### Shared workflow types

[`github/types.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/github/types.ts) and [`locales/types.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/types.ts) hold cross-cutting DTOs (`ProcessedFileResult`, `ReviewerValidationNotice`, tree items, PR status, workflow statistics). **GitHub** and **locales** share these modules; they do not import `runner/`.

### GitHub Service

Single public API (`services/github/`) for all GitHub operations. Internally composes five classes:

- **GitHubRepository**: Fork sync, tree fetching (`.md` in `src/`), token verification, translation guidelines retrieval
- **GitHubRepositoryContent**: Upstream default-branch source reads (`getFile`), commits (branch-tip `sha` before contents API writes)
- **GitHubPullRequest**: PR listing/create/update (with retried PR file lists), status/conflict checks, reviews and issue comments
- **GitHubProgressIssue**: Translation-progress issue comments on the upstream locale repo
- **GitHubBranch**: Low-level branch create/get/refresh/delete; the runner's `TranslationBranchLifecycleManager` orchestrates branch reuse, reset, and cleanup on top of these

Public methods delegate to the appropriate internal class. `github.content.ts` is a thin compatibility re-export (`CommitTranslationOptions`, `PullRequestOptions`) kept for existing imports.

### Translator Service

[`TranslatorService`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/translator.service.ts) coordinates translation. Supporting code lives alongside it:

- [`translation-file.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/translation-file.ts) — file entity
- [`pipeline/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/services/translator/pipeline) — single-pass translate → assemble → validate (`TranslationPipelineManager`)
- [`llm/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/services/translator/llm) — prompts, [`TranslationLlmClient`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/llm/translation-llm.client.ts) (OpenAI + retries)
- [`validation/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/services/translator/validation) — post-translation guards
- [`postprocess/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/services/translator/postprocess) — shared mechanical repairs (`applyMechanicalTranslationRepairs` in `translation-output-cleanup.ts`) and chunk reassembly
- [`chunking/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/services/translator/chunking) — token limits and markdown splitting
- [`markdown/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/services/translator/markdown) — frontmatter, fence cleanup, regexes
- [`markdown/segments/`](https://github.com/NivaldoFarias/translate-react/tree/main/src/app/services/translator/markdown/segments) — AST extract, token-budgeted batch packing, offset reinsert

**Markdown body (default):** segment-first via `translateMarkdownBody` — extract translatable mdast segments on the **unmasked** body, batch structured `segmentBatch` LLM calls (opaque `sN` keys), reinsert by byte offset. Parse warnings or exhausted batch recovery fall back to `translateMarkdownBodyLegacy`. Operator detail: [Workflow: Markdown body translation](Workflow#markdown-body-translation).

```mermaid
flowchart TD
    A[Unmasked body] --> B{Segment extraction safe?}
    B -->|no| L[Legacy full-body path]
    B -->|yes| C[segmentBatch LLM calls]
    C --> D[Offset reinsert]
    D --> D1[Mechanical repairs]
    D1 --> E[Post-translation guards]
    C -->|failure after recovery| L
    L --> F{MASK_VERBATIM on legacy file?}
    F --> G{Over CHUNKS budget?}
    G -->|yes| H[Chunked full-body]
    G -->|no| I[Direct full-body]
    H --> E
    I --> E
    E --> J{Blocking guards?}
    J -->|contentRatio / nonEmptyContent| K[Fail file]
    J -->|advisory| M[Ship with reviewerNotices]
    J -->|clean| N[Output]
    M --> N
```

**Large-fence masking (legacy path only):** When `MASK_VERBATIM_LARGE_FENCES` is enabled, fences at or above `MASK_VERBATIM_LARGE_FENCES_MIN_TOKENS` (tiktoken estimate) are replaced with HTML comment placeholders on the **legacy** work file before full-body LLM calls, then restored. The segment path always uses the unmasked body. See [`markdown-verbatim-fences.util.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/utils/markdown-verbatim-fences.util.ts).

**Content chunking (legacy path):** When the legacy body exceeds the safe token budget in [`ChunksManager`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/chunking/chunks.manager.ts), LangChain `MarkdownTextSplitter` splits the body; chunks translate in parallel and reassemble (`CHUNKS` in [`chunking.constants.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/translator/chunking/chunking.constants.ts)).

**Post-assembly mechanical repairs:** After segment or legacy reinsert, `applyMechanicalTranslationRepairs()` runs shared cleanup (directive echo artifacts, link-label spacing, MDX spacing, heading markers, inline-code spacing), optional locale hooks from [`repairs/registry.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/repairs/registry.ts), MDN docs URL locale rewrites (`ru`, `pt-BR`), and trailing-newline alignment. Guards run on the repaired output.

**Post-translation validation:** Guards in `validation/guards/` run once after assembly. `partitionPostTranslationValidationIssues` splits outcomes:

| Class    | Guard ids                                                                                                                  | Effect                                                                                 |
| -------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Blocking | `contentRatio`, `nonEmptyContent`                                                                                          | `ApplicationError`; no PR for that file                                                |
| Advisory | `headingsPreserved`, `markdownLinksPreserved`, `frontmatterPreserved`, `fenceFunctionIdentifiers`, `fenceJsxStaticText`, … | PR ships with `reviewerNotices` → grouped `<details>` and per-violation `diff` in body |

`markdownLinksPreserved` and `extraMarkdownLinks` compare MDN docs URLs via `canonicalizeMarkdownLinkUrlForComparison()` so mechanical `en-US`→target rewrites do not false-positive advisory notices.

There are no guard-driven LLM retries. Pull request review feedback is **not** fed back into the translator; maintainers fix open PRs on the branch manually ([For React Docs Maintainers](For-React-Docs-Maintainers)).

**Translation guidelines**: Loaded from upstream `GLOSSARY.md`, passed to the LLM as system instruction.

### Locale modules

Locale copy, prompt rules, and production-validated mechanical repairs live under `src/app/locales/`. Shared infrastructure sits at the module root; each production locale has its own `<lang>/` folder.

```plaintext
src/app/locales/
├── registry.ts              # LOCALE_DEFINITIONS + resolve helpers
├── locale.service.ts        # thin resolver over registry.ts
├── module-layout.constants.ts
├── rules.util.ts
├── guard-labels.util.ts
├── pr-body.builder.ts
├── repairs/                 # shared mechanical-repair factory + registry
└── <lang>/
    ├── locale.ts            # wiring only (imports ./rules)
    ├── rules.ts             # LLM prompt rules
    └── repairs/
        ├── index.ts         # apply hook + barrel exports
        ├── constants.ts     # phrase/regex tables
        └── definition.ts    # declarative pass graph
```

**Per-locale files**

| File                    | Role                                                                           |
| ----------------------- | ------------------------------------------------------------------------------ |
| `locale.ts`             | Progress-comment copy, PR title/body wiring, imports rules from `./rules` only |
| `rules.ts`              | Locale-specific and segment-specific LLM prompt rules                          |
| `repairs/constants.ts`  | Phrase and regex tables for mechanical repairs                                 |
| `repairs/definition.ts` | Declarative repair pass graph built with `repairs/repairs.factory.ts`          |
| `repairs/index.ts`      | `apply<Lang>LocaleMechanicalRepairs()` and re-exports                          |

Locales with many per-pass test helpers (for example `ru`) may add `repairs/helpers.ts` and re-export from `repairs/index.ts`.

**Registration (onboarding a new locale)**

1. Add the `<lang>/` module files above (copy an existing locale as a template).
2. Register the locale definition in [`registry.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/registry.ts).
3. When production validates mechanical glitches, register the repair hook in [`repairs/registry.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/repairs/registry.ts).
4. Run `bun test tests/app/locales/locale-module-layout.spec.ts` and `bun test tests/ci/locale-registry-parity.spec.ts`.

[`LocaleService`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/locales/locale.service.ts) resolves definitions from `registry.ts` at runtime. [`src/app/services/locale/`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/services/locale/index.ts) re-exports it for existing imports. Parity with [`.github/locales.json`](https://github.com/NivaldoFarias/translate-react/blob/main/.github/locales.json) is enforced by `tests/ci/locale-registry-parity.spec.ts`. Required per-locale file paths are listed in `module-layout.constants.ts` and checked by `tests/app/locales/locale-module-layout.spec.ts`.

### Language Detector Service

Statistical language detection (`services/language-detector/language-detector.service.ts`) using Compact Language Detector (CLD).

**Detection Flow:**

1. Check content length (skip if below minimum)
2. Run CLD detection
3. Verify reliability and confidence (> 80%)
4. Calculate translation ratio: `targetScore / (targetScore + sourceScore)`
5. Mark as translated if `ratio > 0.5`

This ratio-based approach handles mixed-language content (code examples, technical terms) better than binary detection.

### Cache Service

In-memory caching (`services/cache/`) for runtime-scoped data.

- **CacheService**: Generic TTL cache with O(1) lookups, batch operations, composite key support (`filename:contentHash`)

## Error handling

**ApplicationError** covers domain workflow failures (empty file, blocking post-translation guards, circuit breaker, and similar). It carries `ErrorCode`, an operation name, and optional metadata. Inner code rethrows `ApplicationError` unchanged; Octokit and OpenAI errors usually bubble to the boundary.

**Top-level handler** (`main.ts` via `handleTopLevelError`):

- **ApplicationError**: logs code, operation, message, metadata
- **RequestError** (Octokit): logs as GitHub API error with status, request ID
- **APIError** (OpenAI): logs as LLM API error with status, type
- Other errors: logs message and stack

All errors result in `process.exit(1)`.

## Design patterns

- **Runner**: `BaseRunnerService` holds state and workflow-stage helpers; `RunnerService` implements `run()`
- **GitHub**: `GitHubService` composes repository, repository-content, pull request, progress-issue, and branch helpers behind one facade
- **Translator**: `TranslatorService` orchestrates; `TranslationLlmClient` owns transport; guards are pluggable under `validation/guards/`

## Dependency injection

[`composition.ts`](https://github.com/NivaldoFarias/translate-react/blob/main/src/app/composition.ts) wires service singletons. `main.ts` imports `runnerService` from there. Dependencies are passed via typed constructor arguments. Tests inject mocks via constructors:

```typescript
const service = new RunnerService({
	github: createMockGitHubService(),
	translator: createMockTranslatorService(),
});
```

Mock factories live in `tests/mocks/`.

## Performance considerations

**Batch Processing**: Configurable batch size balances throughput, resource usage, and error isolation.

**Parallelization Strategy**:

| Operation             | Strategy                     |
| --------------------- | ---------------------------- |
| File content fetching | Batch of 10 concurrent       |
| Language detection    | Sequential (CPU-bound)       |
| Translation           | Sequential (rate-limited)    |
| PR creation           | Sequential (avoid conflicts) |

**Memory**: Streaming content processing, GC after each batch, lazy translation guidelines loading.

## References

- [Workflow](Workflow) — Call order, stages, forks, releases
- [Configuration](Configuration) — Environment variables and troubleshooting
