# Reverse-Engineering a Codebase into OpenSpec with OpenLore

A step-by-step technical guide to the 6-stage extraction pipeline, the CLI commands that drive it, and how to prove the generated specs match the source code.

Applies to: OpenLore `main` branch as of November 2026 (formerly `spec-gen`). Repository: [clay-good/OpenLore](https://github.com/clay-good/OpenLore).

---

## 1. What OpenLore does

OpenLore is the "brownfield on-ramp" for OpenSpec: where `openspec init` creates empty scaffolding for new projects, OpenLore reverse-engineers specifications from code that already exists ([OPENSPEC-INTEGRATION.md](https://github.com/clay-good/OpenLore/blob/main/docs/OPENSPEC-INTEGRATION.md)).

The work is split into two halves on purpose ([ARCHITECTURE.md](https://github.com/clay-good/OpenLore/blob/main/docs/ARCHITECTURE.md)):

| Half | Command | LLM / API key | Output |
|---|---|---|---|
| Static analysis | `openlore analyze` | No | `.openlore/analysis/` (dependency graph, call graph, route/schema/env inventories) |
| Spec generation (the 6 stages) | `openlore generate` | Yes | `openspec/specs/**/spec.md`, `openspec/decisions/*.md` |
| Accuracy check | `openlore verify` | Yes | `.openlore/verification/REPORT.md` |
| Drift / coverage | `openlore drift`, `openlore audit` | No | Terminal / JSON reports |

Static analysis is deterministic and cached, so you can re-run generation without paying to re-analyze. The LLM stages are fed pre-extracted facts (routes, schemas, signatures, call-graph hubs) rather than raw guesses.

```
init ──▶ analyze ──▶ generate (6 stages) ──▶ verify ──▶ drift (ongoing)
         no key      API key                  API key     no key
```

---

## 2. Prerequisites

1. Node.js 22.22 or later. `openlore doctor` checks this, along with the git repo, config, analysis freshness, LLM provider, and disk space ([CLI reference](https://github.com/clay-good/OpenLore/blob/main/docs/cli-reference.md)).
2. A git repository (drift detection relies on git diffs).
3. An LLM provider for `generate` and `verify`. Anthropic is the default; eleven provider IDs are supported ([providers.md](https://github.com/clay-good/OpenLore/blob/main/docs/providers.md)):

| Provider | `provider` value | Env var |
|---|---|---|
| Anthropic (default) | `anthropic` | `ANTHROPIC_API_KEY` |
| OpenAI | `openai` | `OPENAI_API_KEY` |
| OpenAI-compatible (Ollama, vLLM, Groq, Mistral, LM Studio…) | `openai-compat` | `OPENAI_COMPAT_API_KEY` + `OPENAI_COMPAT_BASE_URL` |
| Gemini | `gemini` | `GEMINI_API_KEY` |
| Local agent CLIs (no key) | `claude-code`, `codex-cli`, `gemini-cli`, `cursor-agent`, `mistral-vibe`, … | none |

4. Optional, for validation: the OpenSpec CLI (`openspec`).

---

## 3. Setup

```bash
# Install
npm install -g openlore

# Enter the project
cd /path/to/your-project

# Optional: OpenSpec scaffolding (OpenLore creates openspec/ itself if missing)
openspec init

# Create .openlore/config.json (project type detection, openspec path)
openlore init                     # --force to overwrite, --openspec-path <path> to relocate

# Provider credentials (example: Anthropic)
export ANTHROPIC_API_KEY=sk-ant-...

# Sanity check the environment
openlore doctor
```

Select a non-default provider in `.openlore/config.json` ([providers.md](https://github.com/clay-good/OpenLore/blob/main/docs/providers.md)):

```json
{
  "generation": {
    "provider": "openai-compat",
    "model": "llama3.2",
    "openaiCompatBaseUrl": "http://localhost:11434/v1",
    "domains": "auto"
  },
  "analysis": {
    "includePatterns": [],
    "excludePatterns": ["**/vendor/**", "**/*.generated.ts"]
  }
}
```

Security note: repository config can only point `openaiCompatBaseUrl` at loopback endpoints. Remote gateways must be set through `OPENAI_COMPAT_BASE_URL` in your shell, so a cloned repo cannot redirect your key and source code ([providers.md](https://github.com/clay-good/OpenLore/blob/main/docs/providers.md)). If your proxy rejects `response_format`, set `"disableResponseFormat": true`.

---

## 4. Step 1: Static analysis (stage 0, free)

```bash
openlore analyze
```

Useful flags ([CLI reference](https://github.com/clay-good/OpenLore/blob/main/docs/cli-reference.md)):

| Flag | Purpose |
|---|---|
| `--max-files <n>` | Cap on analyzed files (default 500). Raise for large repos. |
| `--include <glob>` / `--exclude <glob>` | Adjust the corpus. |
| `--force` | Full re-analysis, ignoring the extraction cache. |
| `--reanalyze` | Re-analyze but keep the extraction cache. |
| `--shard <name>` | Recompute one workspace package (monorepos). |

Internally, a file walker feeds a significance scorer (name 0–30 + path 0–25 + structure 0–25 + connectivity 0–20), then an import parser, dependency graph, and repository mapper that clusters files into candidate domains ([ARCHITECTURE.md](https://github.com/clay-good/OpenLore/blob/main/docs/ARCHITECTURE.md)).

Key artifacts in `.openlore/analysis/` ([output.md](https://github.com/clay-good/OpenLore/blob/main/docs/output.md), [AGENTS.md](https://github.com/clay-good/OpenLore/blob/main/AGENTS.md)):

| File | Used later by |
|---|---|
| `repo-structure.json` | Stage 1 survey, domain clustering |
| `llm-context.json` | All LLM stages (signatures, call graph). Its timestamp also invalidates stale stage caches. |
| `dependency-graph.json`, `call-graph.json` | Stage 5 (hubs, entry points, layer violations) |
| `schema-inventory.json` | Stage 2 (authoritative ORM tables/fields: Prisma, TypeORM, Drizzle, SQLAlchemy) |
| `route-inventory.json` | Stage 4 (method, path, handler, framework) |
| `env-inventory.json`, `middleware-inventory.json` | Stage 1 hints, security model |
| `refactor-priorities.json` | Stage 5 (god functions, cycles) |
| `CODEBASE.md`, `ARCHITECTURE.md`, `SUMMARY.md` | Human review before generating |

Checkpoint: read `CODEBASE.md` before spending tokens. If clusters, entry points, or hub functions look wrong, fix `excludePatterns` and re-run `analyze`. Bad input here propagates through every stage.

---

## 5. Step 2: Plan the generation (free)

```bash
openlore generate --dry-run        # alias: --plan
```

This lists the stages and domains that would run and stops: no provider call, no cost, no writes ([CLI reference](https://github.com/clay-good/OpenLore/blob/main/docs/cli-reference.md)). Use it to confirm the domain list and to scope a first run:

```bash
openlore generate --dry-run --domains auth,billing
```

---

## 6. Step 3: Run the 6-stage extraction

```bash
openlore generate --adr            # all 6 stages
openlore generate                  # stages 1–5 only (no ADRs)
```

The stage list and token budgets below come from [ARCHITECTURE.md](https://github.com/clay-good/OpenLore/blob/main/docs/ARCHITECTURE.md); behavior details come from the pipeline source ([spec-pipeline.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/spec-pipeline.ts) and [stages/](https://github.com/clay-good/OpenLore/tree/main/src/core/generator/stages)).

| # | Stage | Internal name | Typical budget (docs) | Cached result |
|---|---|---|---|---|
| 1 | Project Survey | `survey` | ~200 tokens | `.openlore/generation/stage1-survey.json` |
| 2 | Entity Extraction | `entities` | ~1000 tokens | `stage2-entities.json` |
| 3 | Service Analysis | `services` | ~800 tokens | `stage3-services.json` |
| 4 | API Extraction | `api` | ~800 tokens | `stage4-api.json` |
| 5 | Architecture Synthesis | `architecture` | ~1200 tokens | `stage5-architecture.json` |
| 6 | ADR Enrichment (`--adr`) | `adr` | ~800 tokens | `stage6-adr-enrichment.json` |

The per-call output caps in [constants.ts](https://github.com/clay-good/OpenLore/blob/main/src/constants.ts) are higher (3,000–5,000 tokens per stage call) and file content is chunked at 8,000 characters, so treat the documented budgets as typical rather than hard limits.

### Stage 1: Project Survey

Purpose: classify the project and decide which files the later stages read.

- Input: `repo-structure.json` plus a "pre-extracted structural intelligence" block built from the analysis: detected ORM/data classes per file (with class/function density), files with HTTP routes and their route counts, UI components by framework, and env vars (flagging those required with no default) ([stage1-survey.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/stages/stage1-survey.ts)).
- Output: project category, frameworks, architecture pattern, domain summary, suggested domains, and lists of schema, service, and API files.
- Safeguards: test files are never passed to later stages, whatever the survey suggests. If the survey fails, a default survey derived from static analysis is used. A 401/403 here aborts the run with an explicit "check your API key" error.

Check: `suggestedDomains` and the three file lists in `stage1-survey.json` should match your mental model of the repo.

### Stage 2: Entity Extraction

Purpose: document the core data models.

- Input: schema files grouped by domain, with the project category and frameworks from stage 1. Files are found by semantic search for "data model entity schema type interface database structure", falling back to name heuristics (`entity`, `model`, `interface`, …) ([spec-pipeline.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/spec-pipeline.ts)).
- Grounding: when `schema-inventory.json` has the table, the prompt says "use these field names and types directly", and the deterministic inventory defines the entity's identity over the LLM's version ([stage2-entities.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/stages/stage2-entities.ts)).
- Output: entities with properties, types, and relationships. These become the `## Entities` tables in domain specs.
- Skipped with a warning if no schema files are found.

### Stage 3: Service Analysis

Purpose: extract business logic as operations, which become the `Requirement`/`Scenario` blocks.

- Input: service files (semantic query "service business logic manager handler use case orchestration"), the survey, extracted entities, and function signatures.
- Grounding: every operation must resolve to a real function. When static signatures exist, an operation whose function name cannot be resolved is treated as fabricated evidence and removed. Each service is anchored to the file whose signatures contain its operations ([stage3-services.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/stages/stage3-services.ts)).
- God functions: large hub functions get hierarchical sub-specs generated from their callees.
- Services found in several chunks are merged by `domain::name`.

### Stage 4: API Extraction

Purpose: document HTTP endpoints.

- Input: API/route files (semantic query "API route endpoint REST controller HTTP request response") plus route hints from `route-inventory.json`.
- Grounding: each extracted endpoint is matched against statically detected routes, and method and path are taken from the detected route. Endpoints with no matching route are dropped and reported, e.g. `Stage 4: 3 extracted endpoint(s) for billing matched no detected route and were dropped` ([stage4-api.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/stages/stage4-api.ts)).
- Output: `openspec/specs/api/spec.md` content.

Check: read these warnings closely. Dropped endpoints usually mean either an LLM hallucination (fine to drop) or a routing style the static parser does not recognize (a real coverage gap you should document by hand).

### Stage 5: Architecture Synthesis

Purpose: build the system-level view from everything above.

- Input: the domain summary, architecture pattern, and domains from stage 1; all entities, services, and endpoints; the dependency graph; the top call-graph hub functions (with fan-in/fan-out), entry points, and layer violations; and refactor priorities and call cycles ([stage5-architecture.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/stages/stage5-architecture.ts)).
- Output: system purpose, architecture style, layer map, data flow, security model, external integrations, and a list of `keyDecisions`. These become `overview/spec.md` and `architecture/spec.md`.
- If this stage fails, a default architecture built from the survey is used, so you still get partial output.

### Stage 6: ADR Enrichment (optional, `--adr`)

Purpose: expand each `keyDecision` from stage 5 into a full Architecture Decision Record.

- Input: the architecture context (purpose, style, layers, data flow, security model, integrations) and the numbered decision list ([stage6-adr.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/stages/stage6-adr.ts)).
- Output: `openspec/decisions/index.md` and `adr-NNNN-*.md` ([output.md](https://github.com/clay-good/OpenLore/blob/main/docs/output.md)).
- Skipped with "No key decisions found" if stage 5 produced none.
- To add ADRs to an existing generation without redoing specs: `openlore generate --adr-only`.

### Resume, caching, and re-runs

Every stage writes its result to `.openlore/generation/`. On the next `generate`, a stage with a successful cached result is skipped, so an interrupted run resumes from the last completed stage. A cache older than `.openlore/analysis/llm-context.json` is ignored, so running `analyze` and then `generate` always re-runs the LLM stages. Domain-scoped runs (`--domains`) use separately hashed cache files for stages 2–6 and share the project-wide stage 1 survey ([spec-pipeline.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/generator/spec-pipeline.ts)).

| Goal | Command |
|---|---|
| Resume after interruption | `openlore generate` |
| Re-run all LLM stages | `openlore generate --force` |
| Re-run one domain, keep others | `openlore generate --force --domains auth` |
| Full reset | `openlore analyze --force && openlore generate --force` |
| Preview the diff without touching the tree (paid) | `openlore generate --preview` |
| Different model for one run | `openlore generate --model <name>` |
| One-shot init + analyze + generate | `openlore run --adr` (`--reanalyze`, `--max-files`, `-y`) |

Source: [generate.ts](https://github.com/clay-good/OpenLore/blob/main/src/cli/commands/generate.ts), [CLI reference](https://github.com/clay-good/OpenLore/blob/main/docs/cli-reference.md).

### Existing specs: write strategies

From [OPENSPEC-INTEGRATION.md](https://github.com/clay-good/OpenLore/blob/main/docs/OPENSPEC-INTEGRATION.md):

| Strategy | Command | Behavior |
|---|---|---|
| Replace (default) | `openlore generate` | Backs up to `.openlore/backups/{timestamp}/`, then replaces |
| Merge | `openlore generate --merge` | Keeps existing content and appends `## Generated Analysis`; never removes hand-written requirements |
| Skip | `openlore generate --no-overwrite` | Writes only new domains |

---

## 7. Output layout

```
openspec/
├── config.yaml                 # user content kept; an `openlore:` block is merged in
├── specs/
│   ├── overview/spec.md        # stage 5
│   ├── architecture/spec.md    # stage 5
│   ├── api/spec.md             # stage 4
│   └── {domain}/spec.md        # stages 2 + 3
└── decisions/                  # stage 6 (--adr)
    ├── index.md
    └── adr-0001-*.md
.openlore/
├── analysis/                   # static artifacts + mapping.json
├── generation/                 # stage caches (stage1-survey.json …)
├── backups/  outputs/  verification/  logs/
```

Each domain spec follows this skeleton ([OPENSPEC-FORMAT.md](https://github.com/clay-good/OpenLore/blob/main/docs/OPENSPEC-FORMAT.md)):

```markdown
# User Specification

> Generated by openlore on 2026-11-30
> Source files: src/models/user.ts, src/services/user-service.ts

## Purpose
Manages user accounts, credentials, and profiles.

## Entities
### User
| Property | Type | Description |
|----------|------|-------------|
| id | UUID | Unique identifier |

## Requirements
### Requirement: ValidateEmail
The system SHALL validate email format before creating users.

#### Scenario: InvalidEmailRejected
- **GIVEN** a registration request with a malformed email
- **WHEN** the user creation endpoint is called
- **THEN** the request is rejected with a validation error

## Technical Notes
- **Implementation**: `src/services/user-service.ts`
- **Dependencies**: auth
```

The `Source files` header and `Technical Notes → Implementation` paths are what make the verification steps below possible.

---

## 8. Step 4: Verify correctness against the source code

Run these layers in order, from cheap structural checks to semantic checks.

### Layer 1: OpenSpec structural validation (free)

```bash
openspec validate --all
openspec list --specs
openspec show specs/user
```

This confirms valid markdown, correct heading hierarchy, RFC 2119 keywords in requirements, `####` scenario headings with GIVEN/WHEN/THEN, and no delta markers (ADDED/MODIFIED/REMOVED) in baseline specs ([OPENSPEC-INTEGRATION.md](https://github.com/clay-good/OpenLore/blob/main/docs/OPENSPEC-INTEGRATION.md)). OpenLore also validates before writing.

### Layer 2: Predictive verification (`openlore verify`, needs a key)

```bash
openlore verify                          # 5 sample files, pass threshold 0.7
openlore verify --samples 20 --threshold 0.8 --verbose
openlore verify --domains auth,billing
openlore verify --files src/services/payment.ts
openlore verify --json > verify.json
```

How it works ([ARCHITECTURE.md](https://github.com/clay-good/OpenLore/blob/main/docs/ARCHITECTURE.md), [verification-engine.ts](https://github.com/clay-good/OpenLore/blob/main/src/core/verifier/verification-engine.ts)):

1. It picks files that were not used during generation (held-out samples). Test files, generated files, non-source files, files outside 50–500 lines, and files with no matching spec domain are excluded.
2. Using only the specs, the LLM predicts each file's purpose, imports, exports, and the requirements it implements.
3. The predictions are compared with the real file (imports and exports parsed statically and scored by F1).
4. A weighted score is computed for each file:

\[
\text{score} = 0.50\cdot\text{purpose} + 0.35\cdot\text{requirementCoverage} + 0.10\cdot\text{exports} + 0.05\cdot\text{imports}
\]

5. The recommendation depends on overall confidence:

| Overall confidence | Recommendation | Action |
|---|---|---|
| ≥ threshold (default 0.7) | `ready` | Commit the specs |
| 0.5 – threshold | `needs-review` | Fix the weakest domains named in the report |
| < 0.5 | `regenerate` | Re-check the analysis scope, then `generate --force --domains …` |

A `ready` result drops to `needs-review` if any sampled file could not be verified. Reports are written to `.openlore/verification/REPORT.md` and `report.json`, with per-domain averages, the weakest area for each domain, and suggested improvements. The command exits non-zero on failure, so you can use it as a CI gate.

The idea: if a model can reconstruct what a file it never saw does from the specs alone, the specs describe the code faithfully. Raise `--samples` for a stronger estimate, since the default of 5 is a smoke test.

### Layer 3: Coverage audit (free)

```bash
openlore audit                           # uncovered functions, orphan requirements, hub gaps, stale domains
openlore audit --hub-threshold 3 --max-uncovered 100
openlore audit --json
```

`audit` reports functions that no spec covers, requirements that map to no code, high fan-in "hub" functions without a spec, and stale domains ([CLI reference](https://github.com/clay-good/OpenLore/blob/main/docs/cli-reference.md), [audit.ts](https://github.com/clay-good/OpenLore/blob/main/src/cli/commands/audit.ts)). Priority: any hub gap means a heavily called function, which is usually core business logic, has no specification. `.openlore/analysis/spec-snapshot.json` keeps per-domain coverage % and the list of uncovered hubs ([output.md](https://github.com/clay-good/OpenLore/blob/main/docs/output.md)).

### Layer 4: Requirement-to-code traceability (free)

`generate` writes `.openlore/analysis/mapping.json`, a requirement→function map ([output.md](https://github.com/clay-good/OpenLore/blob/main/docs/output.md)). After hand-editing specs, rebuild it:

```bash
openlore mapping refresh
openlore search "refund" --specs --domain billing   # find a requirement, then open the mapped code
```

Spot-check procedure for each domain:

1. Pick 3–5 requirements, weighted toward MUST/SHALL.
2. Open the function `mapping.json` links to each one and confirm the code enforces the stated behavior, including the THEN outcome and any error path.
3. Compare each `## Entities` table with `schema-inventory.json` or the ORM model: same field names, types, and nullability.
4. Compare `api/spec.md` with `route-inventory.json`: every route present, with the same methods and paths.
5. Confirm every path in `Source files` and `Implementation` exists.

### Layer 5: Executable evidence (free)

```bash
openlore test                            # spec coverage via `// openlore:` tags in tests
openlore test --min-coverage 60          # fail CI under 60%
openlore digest                          # plain-English summary for domain experts
```

Scenarios backed by tagged tests are verified by execution, not just by reading ([spec-tests.md](https://github.com/clay-good/OpenLore/blob/main/docs/spec-tests.md)). Give `openlore digest` output to people who know the system and ask them what is wrong or missing. Reverse-engineered specs describe what the code does, which may not be what it is supposed to do, and only humans can tell the two apart.

### Layer 6: Keep it correct (drift, free)

```bash
openlore drift                           # against main (auto-detected)
openlore drift --base develop --verbose
openlore drift --use-llm                 # LLM filters false positives (key needed)
openlore drift --json --fail-on error    # CI
openlore drift --install-hook            # pre-commit hook
openlore drift --suggest-tests
```

Drift categories are gap (code changed, spec didn't), stale (spec points to deleted or renamed files), uncovered (new file with no domain), orphaned, ADR gap (info severity), and ADR orphaned ([ARCHITECTURE.md](https://github.com/clay-good/OpenLore/blob/main/docs/ARCHITECTURE.md)). Exit codes: `0` no drift above the threshold, `1` drift found, `2` could not check. By default at most 100 changed files are analyzed, so check `filesOmitted` before trusting `hasDrift: false` ([drift-detection.md](https://github.com/clay-good/OpenLore/blob/main/docs/drift-detection.md)).

---

## 9. Reference workflow

```bash
# 0. Setup
npm install -g openlore
cd my-service && openlore init && openlore doctor
export ANTHROPIC_API_KEY=...

# 1. Static analysis, then review CODEBASE.md
openlore analyze --max-files 2000 --exclude "**/migrations/**"

# 2. Free plan
openlore generate --dry-run

# 3. Pilot one domain, verify it, then expand
openlore generate --domains auth -y
openlore verify --domains auth --samples 10 --verbose

# 4. Full extraction, all 6 stages
openlore generate --adr -y

# 5. Verification stack
openspec validate --all
openlore verify --samples 25 --threshold 0.75
openlore audit
openlore test

# 6. Fix weak domains, then re-run only those
openlore generate --force --domains billing --merge
openlore mapping refresh

# 7. Lock in
git add openspec/ .openlore/config.json
openlore drift --install-hook
```

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| "No schema files found, skipping entity extraction" | Models not detected by semantic or name search | Check `schema-inventory.json`; add `includePatterns`; re-analyze |
| Stage 4 drops many endpoints | Routing style the parser does not detect, or hallucinated routes | Compare with `route-inventory.json`; document undetected routes by hand |
| Generate reuses old results | Stage cache still fresh | `--force` (or re-run `analyze`, which invalidates the cache) |
| `verify` returns `regenerate` | Poor domain clustering or too few files analyzed | Review `CODEBASE.md`, raise `--max-files`, regenerate the domain |
| "No key decisions found" | Stage 5 found no decisions | Expected for simple repos; record decisions with `openlore decisions` |
| Proxy error "error parsing the body" | Endpoint rejects `response_format` | `"disableResponseFormat": true` ([providers.md](https://github.com/clay-good/OpenLore/blob/main/docs/providers.md)) |
| TLS errors on an internal gateway | Self-signed certificate | `--insecure` with `OPENAI_COMPAT_BASE_URL` set in the environment |
| Anything else | | `openlore doctor`; see [TROUBLESHOOTING.md](https://github.com/clay-good/OpenLore/blob/main/docs/TROUBLESHOOTING.md) |

Only `generate`, `verify`, and `drift --use-llm` need an API key. `analyze`, `drift`, `audit`, `init`, and `mapping refresh` work offline ([TROUBLESHOOTING.md](https://github.com/clay-good/OpenLore/blob/main/docs/TROUBLESHOOTING.md)).

---

## Sources

- OpenLore repository: https://github.com/clay-good/OpenLore
- Architecture and pipeline stages: https://github.com/clay-good/OpenLore/blob/main/docs/ARCHITECTURE.md
- CLI reference: https://github.com/clay-good/OpenLore/blob/main/docs/cli-reference.md
- Pipeline source: https://github.com/clay-good/OpenLore/blob/main/src/core/generator/spec-pipeline.ts
- Stage implementations: https://github.com/clay-good/OpenLore/tree/main/src/core/generator/stages
- Verification engine: https://github.com/clay-good/OpenLore/blob/main/src/core/verifier/verification-engine.ts
- OpenSpec integration: https://github.com/clay-good/OpenLore/blob/main/docs/OPENSPEC-INTEGRATION.md
- OpenSpec format: https://github.com/clay-good/OpenLore/blob/main/docs/OPENSPEC-FORMAT.md
- Output artifacts: https://github.com/clay-good/OpenLore/blob/main/docs/output.md
- Providers: https://github.com/clay-good/OpenLore/blob/main/docs/providers.md
- Drift detection: https://github.com/clay-good/OpenLore/blob/main/docs/drift-detection.md
- Spec tests: https://github.com/clay-good/OpenLore/blob/main/docs/spec-tests.md
- Troubleshooting: https://github.com/clay-good/OpenLore/blob/main/docs/TROUBLESHOOTING.md
