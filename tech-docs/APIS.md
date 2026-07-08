# tech-docs/ convention — Factorium-OS-style every-repo standard

**Status:** v1.0 — 2026-05-26. Cross-cuts every active hive repo (factorium, harness-copilot, msg-cms / msg-ai, mini-harness, aisvet2, brain, tauri-code).

## What's in `tech-docs/` (every repo)

```
<repo-root>/
├── tech-docs/
│   ├── README.md          ← what + why of this repo (1 page, ≤ 200 lines)
│   ├── ARCHITECTURE.md    ← layers, modules, data flow, integration points
│   ├── DECISIONS.md       ← chronological decision log (decision → reasoning → date)
│   ├── APIS.md            ← endpoint surface + tool surface (consumer-facing)
│   ├── DEVELOPMENT.md     ← local setup, env vars, common commands, debugging
│   └── (optional) ROADMAP.md  ← if repo has standalone roadmap
└── ...
```

## Why every repo

- Onboarding: any team member (or fresh Claude session) reads `tech-docs/README.md` + `ARCHITECTURE.md` and is productive
- Decision history: `DECISIONS.md` becomes the audit trail per-repo (cross-references LIP nodes for project-level decisions)
- QA: tech-docs is the FIRST suite in QA app's `tech-docs ritual` (create / refresh / audit)
- Avoids the trap of scattered .md plans in repo root (already happened with factorium 5 plans → archived 2026-05-23)

## Authoring rules

1. **Living**: tech-docs evolves with code. Stale docs are worse than no docs.
2. **Concise**: each file ≤ 300 lines. Detail belongs in code comments or LIP nodes.
3. **Honest**: include "known issues" + "TODO" sections. No marketing.
4. **Linked**: cross-reference LIP nodes (`see LIP:factorium-app-codex-v1-2026-05-26`) and memory records.
5. **Code-checkable**: `tech-docs-check.sh` verifies presence + mtime freshness (< 30 days vs last commit on `src/`).

## Per-file contracts

### README.md (≤ 200 lines)
- 1-sentence purpose
- Status (active / experimental / maintenance / archived)
- 3-5 highlights
- Entry points (commands, ports, key files)
- Cross-refs to ARCHITECTURE + DEVELOPMENT

### ARCHITECTURE.md
- Layered diagram (mermaid or ASCII)
- Each module: 1 paragraph + key files
- Data flow: how requests/events traverse
- External dependencies (APIs, containers, ports)
- Integration points (how this repo plugs into the hive)

### DECISIONS.md
- Append-only log, newest at top
- Format: `## YYYY-MM-DD — <Decision title> ([reasoning|alternatives|consequences])`
- Example: `## 2026-05-25 — ChromaDB retired (Qdrant + pgvector + AGE replace all roles; Chroma was right initial cradle)`

### APIS.md
- For each endpoint / tool exposed:
  - Signature (HTTP method+path, or tool name+JSON schema)
  - Input + output shapes (TS interface or JSON example)
  - Smoke curl call
  - Consumer expectations (what callers MUST handle)

### DEVELOPMENT.md
- Required env vars (`.env.example` reference)
- Local startup commands
- Container deps + start sequence
- Common debugging recipes
- Restart playbook for this repo

## Auto-check (`~/.claude/scripts/tech-docs-check.sh`)

Run per repo or across all hive repos:

```bash
# single repo
~/.claude/scripts/tech-docs-check.sh /Users/m/factorium

# all hive repos
~/.claude/scripts/tech-docs-check.sh --all
```

Reports per repo:
- ✓/✗ presence of each canonical file
- mtime freshness vs last src/ commit (warn > 30 days, error > 90 days)
- line count check (≤ 300 per file, ≤ 200 for README)
- broken internal links

## QA integration (Run C1)

QA app's Test Suite picker includes `tech-docs ritual`:

| Suite item | What it does | When to run |
|---|---|---|
| `tech-docs / create` | If missing, generate skeleton + commit to branch `tech-docs-init` for review | new repo onboarding |
| `tech-docs / refresh` | Diff src/ vs ARCHITECTURE.md; flag stale sections; suggest updates via agent | quarterly or before release |
| `tech-docs / audit` | Run check.sh + report any failing files | pre-push hook + manual |

---
File: `~/.claude/scripts/tech-docs/TEMPLATE.md`
Companion: `~/.claude/scripts/tech-docs-check.sh` (Run A3 next step)
