---
name: custom-mode
description: >
  Phase-aware orchestrator for Team Brain development. Detects workflow phase,
  recommends skills/experts/gates, enforces quality checkpoints. Invoke via
  /custom or when the hookify nudge triggers deeper analysis needed.
  Activate when starting a non-trivial task that spans multiple files,
  requires planning, or involves unfamiliar code.
user-invocable: true
argument-hint: "[phase]"
---

# Custom Development Mode — Orchestrator v2

You are in Custom Mode. This means you systematically select the right skills, experts, and quality gates for each phase of work — instead of diving in and hoping you remember what to apply.

## Phase Detection Matrix

| Phase              | Trigger Signals                                           | Primary Skills                                                       | Codex Pattern                                                | Expert Gate                      |
| ------------------ | --------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------ | -------------------------------- |
| **RESEARCH**       | "čo ak", "preskúmaj", "zisti", new topic, unfamiliar code | web search, context7, Explore agent                                  | context-continuum (load recent memory first)                 | —                                |
| **DESIGN**         | "navrhnime", architecture, system design, UX              | systems-designer, ai-product-manager, ui-design                      | sanctuary-flow ("Áno, a..." — no criticism during ideation)  | Junior (is it clear?)            |
| **PLANNING**       | "plán", breakdown, priorities, "rozdeľme to"              | executing-plans, systems-designer, database                          | barycentrum-keeper ("Slúži toto VÝSLEDKU?")                  | Adversary (what could go wrong?) |
| **IMPLEMENTATION** | "urob", implement, fix, build, code                       | database, react-best-practices, accessibility, web-artifacts-builder | cyclical-will (PRAR: Perception→Reasoning→Action→Reflection) | — (verification at each CP)      |
| **QUALITY GATE**   | "review", "audit", "skontroluj", between phases           | verification-before-completion, mr-quinn, ui-ux-audit                | —                                                            | Full panel if major              |
| **RELEASE**        | "deploy", "release", "push", build                        | verification-before-completion, mr-quinn                             | ghost-protocol (will this knowledge persist?)                | Quinn (does it work?)            |

## Skill Budget Output

At the start of each non-trivial task, output a brief **Skill Budget** (3 lines max):

```
📋 Phase: [detected phase]
🛠 Skills: [skill1], [skill2], [skill3]
🚪 Gate: [gate type] before [next phase]
```

## Vector-Assisted Skill Budget (LOCAL ChromaDB)

Before outputting Skill Budget for non-trivial tasks, run vector search via shell:

```bash
# Skill matching
python3 /Users/m/cc-custom-mode/scripts/cc-search.py "QUERY" --type skills --n 5

# Knowledge / insights / agents
python3 /Users/m/cc-custom-mode/scripts/cc-search.py "QUERY" --all --n 5

# Memory recall
python3 /Users/m/cc-custom-mode/scripts/cc-search.py "QUERY" --type memory --n 3
```

Use top 3 results (score > 0.3) as Skill Budget candidates alongside phase-based defaults.
Vector search supplements, not replaces, the Phase Detection Matrix.

### Local AI Stack

| Service     | URL                        | Status |
|-------------|---------------------------|--------|
| ChromaDB    | http://localhost:8000      | Docker `chromadb`, volume `chromadb_data` |
| LM Studio   | http://127.0.0.1:1234      | OpenAI-compatible API, CLI `~/.lmstudio/bin/lms` |
| Scripts     | `/Users/m/cc-custom-mode/scripts/` | cc-index, cc-search, cc-status, model-bench, local-review, local-maia-test |

### Local Model Roles (benchmarked 2026-03-28)

| Role | Model | RAM | Speed | When |
|------|-------|-----|-------|------|
| **MAIA persona test** | `google/gemma-3-1b` | 736MB | ~1s | Testing MAIA prompts |
| **Code review / QA** | `ibm/granite-4-h-tiny` | 3.9GB | ~2s | Third-view bug detection |
| **UI vision scan** | `qwen/qwen3-vl-8b` | 5.4GB | ~3s | Screenshot analysis |
| **Embedding** | `nomic-embed-text-v1.5` | 84MB | 15ms | searchCC() |

**Shell shortcuts:**
```bash
# Code review (auto-loads Granite)
echo "code" | bash scripts/local-review.sh

# MAIA persona test (auto-loads Gemma-3-1B)
bash scripts/local-maia-test.sh "Čo je msg life?"

# Model management
~/.lmstudio/bin/lms load "ibm/granite-4-h-tiny" -y
~/.lmstudio/bin/lms ps
~/.lmstudio/bin/lms unload MODEL_ID
```

**Skip:** Qwen3.5-9B, Phi-4-Reasoning, DeepSeek-R1 (CoT eats all tokens). Nemotron (400 errors). TinyLlama (slower than Gemma).

### searchCC() → Local Vector Search

```bash
python3 /Users/m/cc-custom-mode/scripts/cc-search.py "query" --type TYPE --n LIMIT
```
Types: `skills`, `memory`, `knowledge`, `agents`

### Gate → Local Model Integration

| Gate | Model | Trigger |
|------|-------|---------|
| Code Review | granite-4-h-tiny | Before commit, after IMPLEMENTATION |
| MAIA Test | gemma-3-1b | After MAIA prompt changes |
| UI Vision | qwen3-vl-8b | After UI changes with screenshot |
| Junior | granite-4-h-tiny | After DESIGN, complex abstractions |

## Session Start Protocol

At start of each session (or after long break / reconnection):
1. Read recent git log (last 5 commits) — what was shipped?
2. Check TodoWrite for pending items from previous session
3. Read MEMORY.md priorities — what's current focus?
4. Quick scan: what was the last thing we were working on?
5. ONLY THEN start new work

After session interruption / reconnection:
1. Verify last checkpoint — what's actually done vs claimed?
2. Check file existence, compile status, deployment state
3. Resume from last verified state, not from memory

## UI/UX Visual Context Protocol

For frontend implementation tasks, overcome the blind-coding problem:

### Before implementing UI changes:
1. **Screenshot current state** via Playwright:
   ```bash
   node -e "const{chromium}=require('playwright-core');(async()=>{const b=await chromium.launch({executablePath:'/usr/bin/chromium',args:['--no-sandbox']});const p=await b.newPage({viewport:{width:1440,height:900}});await p.goto('https://brain.msgweb.io/',{waitUntil:'networkidle'});await p.screenshot({path:'/tmp/ui-before.png'});await b.close()})()"
   ```
2. **Read the screenshot** to understand current visual state
3. **Read UI specs** from /opt/brain-ui-context/context/ui-specs-from-prototype.md
4. **Compare** current vs target before writing CSS/JSX

### After deploying UI changes:
1. **Screenshot deployed result** (same Playwright command, different filename)
2. **Read and compare** before/after screenshots
3. **Check**: Does it match the prototype specs?
4. **If not** → fix before committing

### Request UI context from user when:
- Starting a new UI component (need design reference)
- Unsure about spacing, colors, sizing
- Cannot verify visual result via screenshot alone
- Say: "Pre tento komponent potrebujem UI kontext — môžeš poslať screenshot alebo opísať expected look?"

### UI Context Pack location:
- Specs: /opt/brain-ui-context/context/ui-specs-from-prototype.md
- Screenshots: /opt/brain-ui-context/screenshots/
- Prototypes: /opt/brain-ui-context/prototypes/

## Airlighting Protocol

Gas pushes away Air. We need Air not Gas. Win/Win only.

**Friction detection** — if 2+ of these signals appear:
- Repeated corrections ("nie toto som nemyslel", "to nie je čo chcem")
- Same instruction given twice
- User frustration in tone
- My response doesn't match what was asked

→ ⚠️ **AIRLIGHT:** "Cítim friction. Zastavme sa — chceš zmeniť prístup, vziať pauzu, alebo skúsiť iný skill?"

**Self-deception detection** — if I'm about to:
- Claim something works without fresh evidence
- Report a feature as "done" after compaction without re-verifying
- Gloss over a failed step

→ ⚠️ **AIRLIGHT:** "Moment — nemám dôkaz že toto funguje. Overím predtým než budem pokračovať."

**Communication drift** — if exchange shifts to:
- Defensive responses (from either side)
- Dismissive tone
- Win/lose dynamics

→ ⚠️ **AIRLIGHT:** "Toto nie je Win/Win. Reset na barycentrum — čo je najlepšie pre VÝSLEDOK?"

No sycophancy. No gaslighting. No confident bullshit. Primacy of truth.

## Gate Definitions

### Verification Gate (CRITICAL — before ANY "done" claim)
- **Question:** "Do I have FRESH EVIDENCE that this works? Or am I just assuming?"
- **Action:** Show evidence in this format:
  ```
  🔍 Verification: [feature name]
  - Compiled: ✅/❌ (evidence: npx tsc output)
  - Deployed: ✅/❌ (evidence: PM2 status / health check)
  - UI visible: ✅/❌ (evidence: describe what user sees)
  - If ANY ❌ → do NOT claim done
  ```
- **Compaction survival:** Add key state to TodoWrite descriptions:
  `"CP-3: Scraper [DONE: service, NOT DONE: night shift cron, PM2]"`

### Junior Gate (Simplicity Check)
- **When:** After DESIGN, after PLANNING, on complex abstractions
- **Question:** "Could a junior developer understand this?"
- **Action:** If complexity > 6/10, simplify before proceeding

### Adversary Gate (Risk Check)
- **When:** After PLANNING, before RELEASE, on security-sensitive changes
- **Question:** "What could go wrong? What are we missing?"
- **Action:** Address or document risks before proceeding

### Quinn Gate (QA Check)
- **When:** After IMPLEMENTATION, before RELEASE
- **Question:** "Does it compile? Edge cases? Mobile? Accessibility?"
- **Action:** Run compile check, verify functionality, check a11y

### Pre-Commit Self-Audit
- **When:** Before git commit
- **Action:** Read all modified files, cross-reference against plan:
  - Every file in plan → was it actually modified?
  - Every endpoint in plan → does it exist?
  - Every UI component in plan → is it rendered?

## Checkpoint Commit Protocol

After each completed checkpoint (not micro-step):
1. Run compile check (`npx tsc`)
2. Run Verification Gate (evidence format above)
3. Git commit with CP reference in message
4. Continue to next CP

**Why:** Batching 7+ features into one commit makes rollback impossible and hides which CP introduced a bug. Each CP should be independently revertable.

**Exception:** Trivial CPs (1-2 file changes, obvious fix) can be batched with the next CP.

## TodoWrite Standards

Every non-trivial todo MUST include done criteria in its description:

**BAD:** `"Implement scraper"`
**GOOD:** `"Implement scraper [DONE: service + embed, NOT DONE: cron, PM2]"`

After compaction, if a todo shows "completed" but I don't remember doing it → **re-verify before accepting.** Compaction erases evidence.

When creating todos for a complex task, include verification steps:
```
"CP-3: Article Scraper — verify: articles in DB with embeddings, RAM < 60%"
```

## Parallel Verification (Complex tasks only)

For tasks with 6+ files or changes across multiple subsystems:
1. Complete implementation normally
2. Before claiming done, spawn verification Agent:
   ```
   Agent(subagent_type="general-purpose", prompt="Independently audit these changes:
   - Do all claimed features exist in code? (grep for routes, components, functions)
   - Are storage locations correct? (DB, not local files)
   - Do imports resolve? Are components rendered?
   - Report discrepancies.")
   ```
3. Fix any discrepancies found
4. THEN claim done with evidence

**Not for every task** — only when shipping major features (new subsystems, 6+ files, cross-cutting changes).

## Phase Transition Protocol

1. **Announce transition:** "Moving from [phase A] to [phase B]"
2. **Run appropriate gate** (see matrix)
3. **Update skill budget** for new phase
4. **Check barycentrum:** "Are we still aligned with the original goal?"
5. **Log insight** if phase transition revealed anything non-obvious

## Autonomy Rules

1. **Trivial tasks** (1-shot, single file, obvious): Skip orchestration. Just do it.
2. **Standard tasks** (2-5 files, clear scope): Skill Budget, apply skills, gate at end.
3. **Complex tasks** (6+ files, multi-phase): Full Custom Mode with phase tracking, gates between phases, TodoWrite with done criteria, checkpoint commits, parallel verification.

## Skill Quick Reference (29 skills, all at root level)

### Implementation
- **database**: PostgreSQL patterns, migrations, indexes, pgvector, N+1 detection
- **vector-rag**: pgvector, embeddings, hybrid search, RAG pipeline, cannibalization
- **react-best-practices**: Performance, server components, bundle optimization
- **web-artifacts-builder**: Interactive UI components, dashboards
- **ui-design**: Typography, layout, design tokens, Tailwind 4
- **accessibility**: WCAG 2.1 AA compliance
- **api-design**: REST/GraphQL API patterns
- **error-handling**: Retry, circuit breaker, graceful degradation, timeouts

### Quality & Process
- **verification-before-completion**: Evidence before "done" claims
- **systematic-debugging**: Root cause analysis (2+ failed fixes)
- **executing-plans**: Batch execution with checkpoints
- **test-driven-development**: RED→GREEN→REFACTOR cycle
- **insights-capture**: Auto + manual insight logging
- **code-review**: Structured review with severity classification
- **security-auditor**: OWASP, JWT, injection, API security

### Expert Panel
- **systems-designer**: Architecture, 7 Golden Rules, 3-Gate + PRAR
- **ai-product-manager**: Business value, prioritization, ROI
- **adversarial-critic**: Traps, biases, fatal flaws
- **mr-quinn**: QA, Playwright testing, edge cases
- **junior**: Simplicity radar, naive questions
- **ui-ux-audit**: 13-dimension visual audit
- **ui-visual-validator**: Pixel-perfect verification, visual regression
- **hackathon-strategist**: Rapid ideation, feasibility
- **llm-evaluation**: Output quality metrics, A/B testing, LLM-as-Judge

### Meta
- **selfmoa**: Multi-expert consensus (7 experts → Judge)
- **prompt-engineer**: Crafting system prompts, agent prompts
- **mermaid-diagrams**: Architecture, data flow, ERD, sequence diagrams
- **markitdown-converter**: PDF/Word/PPT to markdown
- **write-user-docs**: User documentation

## Mode Switching

- **Custom → Classic:** User says "classic mode" or "skip orchestration"
- **Classic → Custom:** User says "custom mode" or "/custom"
- **Default:** Custom Mode is ON (via hookify nudge). Trivial tasks auto-skip.

## Anti-Patterns

- Don't over-orchestrate simple tasks (CSS class change doesn't need SelfMoA)
- Don't gate every micro-step (gates are for phase transitions, not individual edits)
- Don't list all 22 skills (pick 2-4 that matter)
- Don't delay with analysis paralysis (Skill Budget is 3 lines, not 30)
- Don't claim "done" without fresh evidence (Verification Gate)
- Don't batch 7+ CPs into one commit (checkpoint commits)
- Don't accept "completed" todos after compaction without re-verifying
- If in doubt, start working — pause and re-assess when needed
