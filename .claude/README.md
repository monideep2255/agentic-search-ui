# The .claude folder

The indexes that used to sit in `CLAUDE.md`:

- Every sub-agent and skill.
- The rules loading map.
- The reference documents under `docs/`.
- The build order.
- How to run this project with a different agent.

They moved here on 2026-10-04 (`DECISIONS.md`, 2026-10-04) because `CLAUDE.md` loads into every turn and these tables are needed only when looking something up. The LLM CLI tooling already lists each skill and sub-agent by its own description, so nothing is lost at session start. `docs-sync` keeps this file current.

Last updated: 2026-10-17.

## Table of contents

- [Sub-agents](#sub-agents)
- [Skills](#skills)
- [Rules](#rules)
- [Reference docs (in docs/)](#reference-docs-in-docs)
- [Build order (System 3)](#build-order-system-3)
- [Running this project with a different agent](#running-this-project-with-a-different-agent)

## Sub-agents

| Agent | Magic words | Purpose |
|-------|-------------|---------|
| first-principles | `what is`, `explain`, `how does X work` | Explain technical concepts |
| socratic | `should I`, `help me decide`, `I'm stuck` | Clarifying questions before advice |
| objective-review | `review this`, `is this good`, `am I missing` | Critical feedback |
| action-planner | `plan`, `action items`, `todos` | Break work into tasks |
| git-sync | `sync`, `push`, `pull` | GitHub operations |
| docs-sync | `update docs`, `sync docs` | Update documentation |
| doc-auditor | dispatched by doc-readability, never by phrase | Grade a restructured or authored document for lost facts and style, from fresh context |
| phase-reviewer | dispatched by name at cadence stage 6, never by phrase | Judge, adversary or re-review round for a build phase. Runs probes, files findings to one report, closes nothing. Has Read, Grep, Glob and Bash, and deliberately NO Write or Edit: a round with full access once deleted a tracked file outside its brief |
| product-reviewer | dispatched by name at cadence stage 10, never by phrase | Pre-screen of the deployed develop app before the product owner retests: every changed screen at 1280 and 390 beside the design prototype, the golden consistency run, and a five-line answer rubric. Files what to look at first, closes nothing. Read, Grep, Glob and Bash only |

## Skills

User-invocable skills (slash commands):

The invocation is always the skill's exact name. A shortened alias does not resolve.

| Skill | Purpose | Invocation |
|-------|---------|-----------|
| bossman-mode | Autonomous execution in one cadence with a risk dial, since 2026-09-25: a copy or layout fix gets builder, clerk and product review; runnable behaviour adds the judge and the adversary; auth, the graph credential, the event schema or `.claude/` adds a branch and a pull request. A numbered phase keeps its branch and pull request at every position. A file-fenced team works through the eleven stages inside 8 hours and 8 dispatches, and every change ends on a product review of develop | `/bossman-mode` |
| overnight-development | Run the board unattended while the product owner sleeps, around `bossman-mode`'s dial and review rounds: check for an older lead, clear old worktrees after counting iCloud-evicted files, ask every decision and every merge approval before sleep, work the To do column top down with the security layer, migrations, production and the graph queued for the morning, verify each merge with its test-query entries on deployed develop, log every decision as it is taken, then `/phase-checkpoint`, `/ship-gated` and branches back to develop and production | `/overnight-development` |
| task-tracker | The in-repo build record: the phase ledgers under `tracker/` (tickets, acceptance criteria, status, evidence, append-only history) beside the board of cards, `testing/UI_fix_plan.md`. `tracker/BOARD.md` is frozen at build phase 6.2 | `/task-tracker` |
| learnings | Capture what broke and what fixed it in LEARNINGS.md, and recall it before a phase | `/learnings` |
| dev-standards | Production readiness review (6 lenses) | `/dev-standards` |
| objective-review | Critical feedback, not agreement | `/objective-review` |
| repo-dive | First-principles analysis of a reference repository | `/repo-dive <path>` |
| skill-adapt-verify | Verify adapted skill for stale paths and style violations | `/skill-adapt-verify <path>` |
| ship-gated | Run the CI gates locally (ruff over the whole repository, isort, the unit suite when Python changed, `npm run build` when the frontend changed, and the doc structure check), scan every commit the push would publish for leaks of secrets and private names (`.claude/skills/ship-gated/scripts/check_public_leaks.py`: a secret blocks the push, and the push stops unless the owner's local private-name check runs), sync the canonical docs, commit with a Conventional Commit subject, push (develop for a card alone at dial position one or two, a branch with a pull request for a numbered phase or position three), prove the remote advanced, confirm the deploy, and clear leftover agent worktrees. A push needs no checkpoint first; at a session end, `HANDOFF.md` is rewritten before the push, and no other document needs today's date | `/ship-gated` |
| first-principles | Explain concepts from fundamentals | `/first-principles` |
| socratic-questioning | Clarifying questions before advice | `/socratic-questioning` |
| release-workflow | End-to-end release verification and ship | `/release-workflow` |
| eval-harness | The offline evaluation gate, operationalizing the evaluation playbook: 8-point rubric, hard-fails, coverage metric, must-pass set. Invoked on demand since 2026-09-25, when it left the phase-end chain: its grader is parked, and the golden consistency run is the instrument in use | `/eval-harness` |
| precommit | Pre-commit checks on the code: Python compile, tests, lint, import order, git status, the frontend suites and the doc structure check. It never runs the product. Named `verify` until 2026-09-26 | `/precommit` |
| verify | Run the product and prove a change the way a person sees it: the local stack before the merge or deployed develop after it, confirmed through `/health`; a script captures every changed screen at 1280 and 390 pixels (screenshot, horizontal overflow, console errors, an accessibility scan), and the model judges each screenshot beside the design prototype, one pass or fail line per check with its file. At most two fix rounds. A pass at both widths starts the seven-day close for a wording or layout card; an answer-path change also needs the golden consistency run | `/verify` |
| agent-mods | Hook plugins under `.claude/skills/mod-*` that load on their own: guards, status lines, screen and citation checks. Guide: `docs/Agent_mods.md` | `/mods` lists them |
| standup | Where the build stands right now, in seven plain lines: phase, what landed, what is in motion this moment, what is next, how long until done, what decisions are waiting on the product owner, and what is blocked. Reports committed AND uncommitted work, including running agents and commands. Reads the tracker and git, never the conversation, so it is correct in a fresh session. Reports only, never edits | `/standup` |
| phase-checkpoint | Sync the planning and build documents at a boundary, in one of three modes: planning phase, build phase, or the UI fix loop. Its first step is a decision guard that reads the new DECISIONS.md rows and updates `tracker/Living_documents.md`, the registry of every living document and its shape, so no instruction overrules a decision. Every mode appends decisions and learnings, rewrites `HANDOFF.md` in place, and refreshes Plan.md's revision history and PROGRESS.md; it writes no count and moves no date on its own. The UI fix loop mode also refreshes the board, the done file's cutoff and its session table. Runs before `/ship-gated` at a session end, never touches git | `/phase-checkpoint` |
| doc-readability | Make one named document readable in house style: break prose walls, add the table of contents, add Mermaid, add first-principles explanation. Gated by a bundled no-loss script plus a fresh-context auditor, so no fact is lost. Refuses the two locked requirements documents | `/doc-readability` |

Auto-read skills (loaded by other skills or before specific tasks): best-practices, release-workflow, dev-standards.

## Rules

Rules live in `.claude/rules/`. Since 2026-09-26 each loads where it is needed (the product owner's item-by-item approval of 2026-09-25, DECISIONS.md), and since 2026-10-04 most are a short summary whose full text, every clause kept, is in `.claude/rules-reference/<name>.md`, read on demand. Their content is not duplicated here or in CLAUDE.md.

- Always loaded, into every session and every agent: communication-style, anti-rationalization, writing-style, git-workflow, file-protection, public-repository-privacy, decide-from-the-users-chair, decision-cadence. All but public-repository-privacy are summaries of their reference texts.
- Loaded when a matching file is read, written or edited, by the globs in each rule's `paths:` frontmatter:
  - production-standards and production-examples: `src/`, `frontend/`, `tests/`, `services/`, `alembic/`; production-examples also `.claude/settings.json` and the delete guard hook.
  - ai-security-standards: every Python, TypeScript and shell file, `alembic/`, `.claude/agents/`, `.claude/skills/`, `.claude/hooks/`, `.claude/settings.json` and `.mcp.json`.
  - supply-chain-security: `requirements*.txt`, `pyproject.toml`, `package.json` and `package-lock.json`. It must also fire before `npm install`, `pip install` or adding an MCP server, which a path cannot catch, so CLAUDE.md carries a one-line pointer.
  - design-consistency: `frontend/`.
  - tool-call-budgets: the tool modules, `harness/call_budget.py`, the graph query service, their tests, the integration gate and `docs/ncbi/Tool_implementation_mechanics.md`.
  - prompt-cache-discipline: `harness/`, the few-shot pool and every module that builds a model prompt.
  - dependency-tracking: `.claude/hooks/`, `.claude/settings.json` and the Python modules under `src/system_03_search_agent/`.
  - The lead's nine orchestration rules, each scoped to the files whose editing it governs. Reading `HANDOFF.md`, `DECISIONS.md` or `LEARNINGS.md` loads none of them:
    - bossman-mode and plan-then-fan-out: the phase ledgers `tracker/phase_*.md` and the bossman-mode skill.
    - goal-contracts: the same, plus `.github/gates/`.
    - self-eval-loop: the same, plus `.claude/agents/` and `testing/Developer/reports/`.
    - decision-logging: the phase ledgers and the phase-checkpoint and learnings skills. CLAUDE.md carries its one-line summary.
    - preserve-your-thinking: `requirements/`, `docs/`, `PROGRESS.md` and `README.md`. CLAUDE.md carries its one-line summary.
    - v1-scope-boundary: product code under `src/`, `frontend/src/` and `services/`, the phase ledgers, `testing/Future.md`, and the two locked requirements documents, `requirements/PRD.md` and `requirements/Technical_specification.md`.
    - system-design-patterns: Python under `src/system_03_search_agent/` and `services/`, and `.claude/agents/`, skill files, rules and hooks.
    - attack-the-constraint: the phase ledgers, `testing/Future.md`, `requirements/Plan.md` and `src/system_03_search_agent/harness/`.
- Read on demand, never loaded: everything in `.claude/rules-reference/`, and `docs/rules/Sandbox_diagnosis.md`. Read the sandbox file when a command is blocked with "operation not permitted", a host is blocked or an SSH push fails, and always before disabling the sandbox.

## Reference docs (in docs/)

| Doc | What it is | Read when |
|-----|-----------|-----------|
| `architecture/System_3_architecture_brainstorming.md` | Architecture design for the search agent: agent loop, tools, multi-model harness, cost model, deployment | Before writing any System 3 code |
| `architecture/Three_layer_data_architecture.md` | Layer 1 (graph), Layer 2 (on-demand API), Layer 3 (enrichment). How System 3 accesses each layer. | Understanding data access patterns |
| `architecture/Model_architecture.md` | Which language model answers each tier on develop, every place the loop calls a model, what checks each call's output, and Jev as the classifier, live on develop | Before changing a model, a tier, a prompt, or any decision point in the loop |
| `architecture/Biolink_repos_explained.md` | BioLink model reference: categories, predicates, CURIEs | Understanding the graph schema when writing Cypher |
| `architecture/Multi_agent_system_design_explained.md` | Converted external reading on how groups of AI agents fail in a shared environment: correlated failure, tacit collusion, trust and dissent errors, turf wars, and the bounded-swarm architecture that contains them | Before designing anything that runs more than one agent against a shared resource: the bossman-mode builder fan-out, tool-call rate-limit pools, or any future multi-agent retrieval path |
| `data-engineering/Knowledge_graph_on_server_reference.md` | A-Z operations reference for the live graph on Hetzner CPX42: SSH access, Cypher query examples, index listing, node/edge counts, cost breakdown | Before writing cypher_query tool or debugging graph access |
| `ncbi/NCBI_databases_and_APIs_reference.md` | All 39 NCBI databases, API endpoints, rate limits, record counts | Before implementing Layer 2 tools (ncbi_efetch, ncbi_dbsnp) |
| `ncbi/NCBI_repos_deep_dive.md` | Analysis of 13 NCBI GitHub repositories: code to reuse, architecture decisions informed, patterns to adopt, what not to build locally | Before implementing any Layer 2 or Layer 3 tool; before making architecture decisions about entity resolution or data access |
| `data-engineering/Project_overview_A_to_Z.md` | Navigation hub with pointers into every doc in the project | First doc to read for project orientation |
| `build/Agent_teams_tmux_quickstart.md` | tmux launch guide so bossman-mode parallel builders show in live panes | Before running `/bossman-mode` with 2 or more builder tasks |
| `Claude_security_plugin_usage.md` | Reference for the on-demand `claude-security` scan plugin: how to run a scan, apply patches, and how it complements the always-on `security-guidance` plugin | Before the release-workflow Step 3 security scan gate, or before opening a pull request |
| `ncbi/Tool_implementation_mechanics.md` | Per-tool API traps taken from tech spec Section 6: edge-label enforcement, ELink target db, the `global_mafs` array, sequential dbSNP calls, snapshot pinning | Before wiring any of the seven tools. Facts, not policy; the policy lives in the rules |
| `build/Build_workflow_cadence.md` | A pointer since 2026-09-25. It keeps the provider mapping table, the one current place the build loop names a model provider (the dated 2026-09-24 flow page keeps a copy as history), and says where each part of the loop now lives. The eleven stages, who acts at each, the model and effort per stage, where every file gets written, and the 8-hour and 8-dispatch budget are in `.claude/skills/bossman-mode/SKILL.md`. The golden consistency run blocks any answer-path change (that skill's `reference/Product_review.md`); premise gates for everything else were retired on 2026-09-24 | Any time the model tiering is in question. Before opening any build phase, read the skill it points to |
| `build/Phase_6_execution_flow.html` | The build loop as it stood on 2026-09-24, before the modes merged into one cadence, as a visual page openable in a browser. Also published as an artifact. A note at its top says it is a record, not the loop that runs today | When explaining how the loop worked before 2026-09-25. For the loop that runs today, read `.claude/skills/bossman-mode/SKILL.md` |
| `build/Golden_dataset_method.md` | The complete method behind the 50-query golden dataset: the three options for what a row pins and why two were rejected, the KISS / KISSES / discovery taxonomy and why each is graded differently, why verification runs on a path independent of the agent's own tool layer, the eleven build steps, and the proof that the verifier can actually reject | Before adding, removing or editing any golden row, and before changing the eval harness's expectations |
| `build/Debugging_guide.md` | Which file to open when something is wrong. A symptom index, then one row for every Python file under `src/`, plus the frontend, test, tracker and CI files a debugger opens | When anything is broken and you do not know where to start. ALSO: update it in the same commit that adds, deletes, renames or repurposes a file under `src/`, which `tests/system_03_search_agent/test_debugging_guide_coverage.py` enforces |
| `build/Factory_onboarding.md` | The one-file brief for the Factory agent: who is who, the rules it follows, the checks before a push, the pull request flow, what is done and the cards it owns. Registered in `tracker/Living_documents.md` and kept current daily; `tracker/check_doc_sync.py` compares it with the board | Before assigning or reviewing Factory work, and when Factory reports a gap |
| `build/Feedback_review_ritual.md` | The weekly human-gated review of captured interactions (Section 16 stage 3): the cadence, the exact commands, what the reviewer is looking for, and Section 16's own warning that most of what turns up is noise rather than a real gap | Before running the weekly review, and before promoting any competency question into the few-shot pool |
| `build/design/NCBI_design_system_migration_assessment.md` | Assessment, not a decision: what this app's design system is today, what the NCBI design system is (`@ncbi-design-system/base` 5.12.0 and `@ncbi-design-system/react` 5.12.0-b0, both NCBI-internal), which of its 25 React components could replace an app surface, and that the public NCBI Storybook is reachable off-network while the packages are not | Before scoping or deciding on a migration to the NCBI design system |
| `build/Search_and_conversation_behaviour.md` | The five situations a question puts the search agent in, stated for the product owner and testers: known item search, continuing the discussion (a pronoun binds to the most recently mentioned entity), changing the subject, a reference with nothing behind it (the answer asks which), and a subject with no identifier behind it, plus the firewall that memory guides retrieval and never assertion, each with the code that decides it and a develop check | Before testing follow-ups on develop, and before changing anything in `core/session_memory.py`, `_antecedent_curie`, `_is_memory_bound_follow_up` or `_needs_clarification` |
| `../visualizations/Architecture_diagram.md` (repository root, not `docs/`) | System 3's architecture as six Mermaid diagrams with short explanations: the five delivery surfaces over one FastAPI app, the five-step loop with the harness tier and the deterministic control at each step, the three data layers with each tool's per-call budget and rate-limit pool, the request lifecycle as a sequence of typed events, auth and identity including refresh rotation, and the two deployments plus the read-only graph query service and the three observability records | When orienting someone on how the system fits together, or before changing a surface, a loop step, a tool budget or the deployment topology |
| `../visualizations/Schema_visualization.md` (repository root, not `docs/`) | Every schema System 3 owns or reads: the Layer 1 graph slice (11 vertex labels including `NamedThing`, 14 edge labels, sample CURIEs, and which provenance properties sit on a node versus an edge), the full `v1` event contract with each payload's fields and bounds, the citation and provenance type with its trust fields, the nine-table user-data schema as an ER diagram, and one row per tool for its input and output bounds | Before changing the event contract, a citation field, a database table or a tool schema, and when checking what a payload is actually allowed to carry |
| `../visualizations/System_3_deep_dive.md` (repository root, not `docs/`) | System 3 as it runs on develop, dated to a develop commit, in Mermaid diagrams with short explanations and a file pointer for every claim: the five-step loop, the three data layers and where an answer's trust comes from; every model call site with its tier, why, what checks its output and what happens when it fails, including Jev's four decisions and its fallback to the guard tier; the product harness (cost caps and the call ceiling, step budgets, retries, the prompt-cache prefix and the event stream) with one real golden question traced from submit to done; the build harness (the dial, the team, ledgers, rules, skills, hooks, the golden run and the CI gates); and two sections marked in progress, phase 8.6's re-land and card 42's verify loop | When showing someone how the system, its models and its two harnesses fit together, and before changing a model, a decision point, a budget or a stage of the build loop |

## Build order (System 3)

The authoritative build order is `requirements/Technical_specification.md` Section 25: the numbered build phases from 1.0 to 7.1, each with:

- Its branch name
- What it delivers
- What it depends on
- A dependency graph

Read that section, not a summary. The four-week table that used to live here is superseded. The order of the open board cards (waves, root causes, dependencies) is `testing/Board_plan.md`, written 2026-10-05.

Shape of the sequence:

| Group | Delivers | Maps to Plan.md |
|-------|----------|-----------------|
| 1.0 to 1.2 | FastAPI skeleton with the typed event contract, auth and the user-data schema, React shell with SSE | Step 6.1, the prototype |
| 2.0 to 2.2 | LangGraph loop and the three-tier harness, `cypher_query` over Layer 1, deterministic cite-or-refuse | Step 6.1, the prototype |
| 3.0 to 3.5 | Full guardrail, the six remaining tools, provenance and the two-tier trust gate | Step 6.3, v1 |
| 4.0 to 4.10 | The six delivery surfaces, personalization and memory, feedback capture, competency-question routing, then the web UI's visual design, answer-screen fidelity and the guest allowance (4.8 to 4.10, added to Section 25 after they were built) | Step 6.3, v1 |
| 5.0 to 5.1 | LangSmith tracing, PostHog, the 50-query golden dataset and eval harness | Step 6.3, v1 |
| 6.0 to 6.1 | Rate limiting and concurrency, the full `dev-standards` pass and release hardening | Step 6.3, v1 |
| 7.0 to 7.1 | model-bench per tier, the A/B routing mechanism | Step 6.3, v1 |

Step 6.2, the one reconciliation pause, sits between the prototype and v1.

## Running this project with a different agent

The harness was audited for portability on 2026-07-26. The model layer is swappable; the enforcement layer is not, yet. Read this before handing execution to an agent other than the LLM CLI tooling.

Portable as is, no changes needed:

- The file artifacts: the board `testing/UI_fix_plan.md`, the phase ledgers `tracker/phase_N.M.md`, `LEARNINGS.md`, `DECISIONS.md`, and `tracker/BOARD.md`, frozen on 2026-09-25 as the record of build phases through 6.2. Plain markdown any agent can read and write.
- `tracker/render_board.py`. Stdlib Python, no dependency on the LLM CLI tooling. Verified by running it outside that tooling. It renders the frozen board, by hand only since 2026-09-26, and `tracker/check_doc_drift.py` reuses its parser.
- `tracker/check_doc_drift.py`. Stdlib Python, no dependency on the LLM CLI tooling. `--check` fails on a structural defect in a tracked markdown file (a table of contents out of step with its headings, a broken append-only table, a wrong phase-to-pull-request reference) and compares no count; `--counts` computes the test, decision and learning counts on demand. `phase-checkpoint` and `precommit` both gate on `--check`, and the `learnings` skill runs it after every append.
- `tracker/check_doc_sync.py`. Stdlib Python and git, no dependency on the LLM CLI tooling. Compares the board, the retest list, the test queries, the board plan, the Factory brief, `HANDOFF.md` and the registry with each other, and fails when they disagree about where a card is. `phase-checkpoint` and `ship-gated` both gate on it. Carries `--self-test` and `--mutation-test`.
- `tracker/preflight.py`. Stdlib Python (`http.client`, `socket`, `ssl`), no dependency on the LLM CLI tooling. Probes one endpoint per transport, the product's model provider, the harness's own provider, and the graph, before any expensive agent dispatch. Wired into the bossman-mode skill's stage 4 and Step 1 of its `reference/Phase_execution.md`, whose "Transport preflight" section says how to read a result.
- `.claude/skills/doc-readability/scripts/check_preservation.py` and `check_style.py`. Stdlib Python, no dependency on the LLM CLI tooling. The first proves a restructured document lost no fact, the second checks house style on one file. Both carry `--self-test` and `--mutation-test` harnesses that assert each arm can fail as well as pass. Note that only the script half of the `doc-readability` gate ports: its second half is the `doc-auditor` sub-agent, which is coupled to the LLM CLI tooling like every other agent here.
- Every planning document in `requirements/` and every reference doc in `docs/`.
- The model tiering, which names capability tiers rather than products. See `docs/build/Build_workflow_cadence.md` under "Provider mapping" for the tier-to-model table. Switching providers is a one-table edit.

Portable content, invocation coupled to the LLM CLI tooling:

- Skills under `.claude/skills/`. The bodies are plain markdown instructions any agent can follow. What does not port is the frontmatter routing and slash-command invocation. Another agent invokes a skill by reading its `SKILL.md` at its file path, not by typing its name.
- Sub-agents under `.claude/agents/`. Same split: the prompts port, the dispatch mechanism does not.
- Rules under `.claude/rules/`, their full texts under `.claude/rules-reference/`, and the one under `docs/rules/`. In the LLM CLI tooling a rule with no `paths:` frontmatter loads in every session and agent, a rule with `paths:` loads when a matching file is read, and `.claude/rules-reference/` and `docs/rules/` load only when read. Another agent must be pointed at all three directories explicitly and reads every rule whatever its `paths:`, and `AGENTS.md` should say so.

Does not port, and this is the blocker:

- The four security hooks (`scan-secrets.sh`, `scan-write-secrets.sh`, `block-bash-delete.sh`, `block-sensitive-read.sh`) are wired to the LLM CLI tooling's PreToolUse and PostToolUse contract, and a fifth, `scan-duplicate-copies.sh`, is wired to SessionStart. These five, and the agent mods that block a call (`docs/Agent_mods.md`, "What it blocks"), are the only structural enforcement in this repository; every other control is an instruction a model chooses to obey. `scan-duplicate-copies.sh` is also the one hook that mutates the filesystem unattended (moving verified byte-identical duplicate-copy artifacts to Trash, never `rm`), since a SessionStart hook's internal commands are not gated by `block-bash-delete.sh`, which only fires on Bash calls the model itself issues. Under another harness none of the five run, and nothing reports that they did not.
- `sync-agents-md.sh`, the same way. Its absence is quieter but leaves a stale `AGENTS.md`. It does not sync an agent worktree either, since it resolves its root to the main checkout, so a worktree regenerates `AGENTS.md` by running the hook with `--force` and `CLAUDE_PROJECT_DIR` pointed at itself.
- `sync-board.sh` is no longer wired in any harness: its entry left `.claude/settings.json` on 2026-09-26, when the board it re-rendered was frozen. It runs only by hand, with `--force`.
- Agent teams and the tmux pane display. Parallel execution would need whatever the other agent provides instead.

Before any agent other than the LLM CLI tooling runs a build phase, in this order:

1. Stand up a substitute for the security hooks, most likely a git pre-commit hook, since losing secret scanning silently is the worst failure available here.
2. Replace the `AGENTS.md` sync hook with an explicit step, or accept that `AGENTS.md` must be regenerated by hand at phase close.
3. Document skill and sub-agent invocation by file path in `AGENTS.md`, since slash commands will not resolve.

The rule of thumb the audit confirmed: anything expressed as a file is portable, anything expressed as a mechanism is not. That is why these were built as files:

- The board
- The learnings log
- The renderer

Security hooks in `.claude/hooks/` (wired in `.claude/settings.json`) run on PreToolUse (secret scan on Bash commands, secret scan on config and source writes, deletion block, sensitive-file read block) and SessionStart (context-injection scan, session context, duplicate-copy scan and auto-clear).
