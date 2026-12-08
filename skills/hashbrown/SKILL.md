---
name: hashbrown
description: All-in-one engineering workflow skill combining Poteto Mode discipline (playbook routing, Laziness Protocol, Prove It Works, anti-slop) with Claude Ultracode parallel execution (effort gating, isolated worktrees, coordinator-worker fan-out, and proof-based multi-angle review). Use for substantive features, refactors, bug hunts, audits, or migrations where you want maximum parallel speed and tidy, verified output.
user_invocable: true
argument-hint: "[--solo|--fleet] <task description>"
---

# hashbrown

Shred big engineering tasks into isolated parallel strips, crisp each strip to the smallest clean diff, verify with real proof, and plate one tidy result.

Core thesis: **code generation is cheap; verification and cleanup are the bottleneck.**

## 1. Route and gate effort (Front Door)

1. Classify the goal into one playbook from the Playbooks section below:
   - `bugfix` - reproduce, find root cause, minimal fix, regression test
   - `feature` - clarify contract, decompose modules, implement, verify end-to-end
   - `refactor` - lock behavior with baseline checks, simplify/delete, prove parity
   - `audit` - parallel read-only scan across lenses, proof-only findings report
   - `migration` - map targets, convert in isolated parallel batches, verify parity
   - `investigation` - hypothesis-driven root-cause discovery, evidence-backed brief
2. Copy the playbook's steps into your active todo list or checklist.
   - Never silently drop a step. If a step does not apply, mark it `skip: <reason>`.
3. Apply the **Effort Gate** (do not burn quota on small tasks):
   - **Solo mode** (`--solo`, or <= 2 files, < 50 LOC, single root cause): Do not spawn a worker fleet. Run the playbook directly in one disciplined pass.
   - **Fleet mode** (`--fleet`, or 3+ independent modules/files, multi-layer changes, or broad audits): Act strictly as the **Coordinator**. Keep your own context clean for planning, delegation, integration, and final verification. Offload heavy reading, editing, and reviewing to subagents.

## 2. Shred (Decompose and isolate)

When running in **Fleet mode**:

1. **Map first.** If the surface area is unfamiliar, send 1-2 read-only scout subagents to map files, interfaces, and test commands before writing code.
2. **Partition into disjoint strips.** Split work so no two concurrent writers touch the same file. If a shared registry, index, or lockfile must change, keep that edit in the Coordinator after workers finish.
3. **Isolate workspaces.**
   - Prefer isolated git worktrees (`git worktree add`) or harness-native isolated workspaces (e.g., Claude `--worktree`, or isolated branch/share workspaces) whenever workers edit concurrently.
   - If worktrees are not available, enforce strict non-overlapping file lists per worker and verify `git status` between waves.
4. **Issue self-contained briefs.** Workers start fresh without chat history. Use the Worker Brief Templates below so every worker gets:
   - exact objective and acceptance criteria
   - explicit owned paths and forbidden paths
   - the 4 Core Principles below
   - required proof commands and concise return format (summaries + paths, never raw log dumps)
5. **Fan out in parallel.** Launch all independent strips in the same turn. Do not serialize independent tasks.

## 3. Crisp (Core engineering principles)

Every worker and the Coordinator follow these four rules. Invoke them by name to course-correct mid-run:

- **Laziness Protocol**: Bias toward deletion and the smallest change that completely solves the problem. Consolidate choices behind a single source of truth. No speculative abstractions, no drive-by refactors, no boilerplate wrappers.
- **Root Cause First**: Never patch a symptom. Reproduce the bug and identify the exact mechanism before editing production code.
- **Prove It Works**: "It compiles", "types pass", or "looks right" is not proof. Verify against the real runtime artifact (failing-then-passing test, live command output, real request/response, or verified diff behavior).
- **Tidy and Anti-Slop**: Match local code style, delete dead code and temporary files, and write short, factual prose without filler or marketing adjectives.

## 4. Merge and review (Proof-only gate)

1. **Integrate cleanly.** Merge worker worktrees/branches (or collect disjoint edits) into the target branch, resolve any shared-file updates in the Coordinator, and remove temporary worktrees.
2. **Run integrated checks.** Execute the project's real build, lint, and test suite on the combined result.
3. **Multi-angle review (Fleet mode or high-risk changes).** Fan out read-only reviewer subagents in parallel on the final diff across relevant lenses (skip unneeded lenses with `skip: <reason>`):
   - **Correctness and Edge Cases**: contracts, boundary inputs, error paths, regressions.
   - **Concurrency and State**: race conditions, ordering, partial failures, idempotency.
   - **Security and Boundaries**: auth, secrets, input validation, injection, privilege checks.
   - **Simplicity and Hygiene (Laziness Audit)**: dead code, unnecessary abstractions, stray files, diff bloat.
4. **Proof-Only Findings Rule**: Reviewers may only flag issues backed by an exact code path, concrete failure scenario, or reproduction. Drop speculative style nitpicks and unverified guesses.
5. **Fix and re-verify.** Apply targeted fixes for confirmed findings and re-run the affected verification checks.

## 5. Plate (Final handoff)

Before declaring done:
1. Check workspace hygiene (`git status` / `git diff --stat`): no stray worktrees, temp files, or debug logs.
2. Deliver a concise final report with:
   - **Mode and Playbook**: `solo` or `fleet (N workers)` + chosen playbook
   - **Checklist**: completed steps and any `skip: <reason>` items
   - **Changes**: concise grouped summary of modified/deleted files
   - **Proof**: exact verification commands run and observed results
   - **Review**: confirmed issues caught and fixed (or "clean"), plus any open risks

## Harness notes

- **Claude Code**: Use subagents (`Task` / Agent tool), `--worktree` for concurrent writers, and parallel tool calls for fan-out.
- **Antigravity**: Use `invoke_subagent` (with `Workspace: "share"` or `"branch"` for concurrent writers) or `run_workflow` for large fan-outs.
- **Codex / Cursor / other harnesses**: Use native parallel subagents or isolated git worktrees per worker.
- **Single-agent harnesses**: If your runtime does not support subagents, stay in `--solo` mode.

---

## Playbooks

Pick the playbook that matches the task, copy its steps into your checklist, and mark any inapplicable step `skip: <reason>`.

### 1. `bugfix`
1. Reproduce the failure with a minimal command or test and capture observed output.
2. Trace the actual root cause (do not guess from stack traces alone).
3. Check whether the same bug pattern exists in sibling files (parallel scout if repo is large).
4. Write or update a regression test that fails before the fix.
5. Apply the smallest fix that resolves the root cause (Laziness Protocol).
6. Run the regression test and full relevant test suite (Prove It Works).
7. Run simplicity/correctness review on the diff and clean up temporary artifacts.

### 2. `feature`
1. Clarify requirements, interfaces, and acceptance criteria before writing code.
2. Map affected modules and define clear module/file boundaries.
3. Partition independent modules into disjoint strips (Fleet mode if 3+ strips).
4. Implement strips in parallel in isolated workspaces/worktrees, following Laziness Protocol.
5. Integrate strips in the Coordinator and wire shared entrypoints/registries.
6. Verify end-to-end behavior against real runtime artifacts and tests (Prove It Works).
7. Fan out proof-only multi-angle review on the combined diff, fix confirmed issues, and re-verify.

### 3. `refactor`
1. Establish a baseline: run existing tests/checks and record exact pass state.
2. Identify the single source of truth or simplification target; prefer deletion over new layers.
3. Partition independent call sites or modules into disjoint strips (Fleet mode if wide).
4. Execute cleanup in parallel while keeping public contracts intact unless explicitly changing them.
5. Integrate and verify diff shrinks or simplifies complexity without behavior drift.
6. Re-run baseline checks plus targeted edge-case verification (Prove It Works).
7. Run Laziness Audit on the final diff to confirm no leftover wrappers or dead code.

### 4. `audit`
1. Define scope (paths, commit range, or system surfaces) and threat/quality lenses.
2. Fan out parallel read-only reviewer subagents, one per orthogonal lens (correctness, concurrency, security, simplicity/perf).
3. Enforce Proof-Only Findings: every finding must cite exact file/line, concrete failure mechanism, and impact.
4. Deduplicate and rank confirmed findings by severity in the Coordinator.
5. Present a crisp, actionable findings table with concrete remediation steps (no code changes unless asked).

### 5. `migration`
1. Inventory all migration targets and group them into independent batches.
2. Pilot 1 representative target first to lock down the exact conversion pattern and edge cases.
3. Fan out parallel workers across isolated worktrees/batches using the proven pattern.
4. Integrate batches, resolve shared manifests/configs in the Coordinator, and delete obsolete compatibility shims.
5. Run full build, lint, test, and runtime smoke checks (Prove It Works).
6. Run proof-only review focused on missed call sites, subtle behavior drift, and leftover legacy code.

### 6. `investigation`
1. State the exact question and list 2-4 concrete hypotheses.
2. Fan out parallel read-only scouts to gather evidence for or against each hypothesis.
3. Verify the leading hypothesis with a direct observation, log, or reproduction.
4. Synthesize findings into a concise brief: root cause, supporting evidence (paths/commands/outputs), ruled-out hypotheses, and recommended next action.

---

## Worker Brief Templates

Every subagent starts with a clean context. Always pass a self-contained brief so workers never guess scope, style, or verification criteria.

### 1. Implementation Worker (Write)

```text
Role: Implementation worker for strip "<strip-name>"

Objective:
<1-3 sentences stating the exact outcome required.>

Workspace / Isolation:
- Working directory: <absolute path or worktree path>
- Owned files (may create/edit/delete): <explicit file/directory list>
- Forbidden files (do NOT touch): <shared registries, other strips, unrelated configs>

Context and Contracts:
- Relevant interfaces/types: <file paths and key signatures>
- Constraints / non-goals: <what NOT to build or change>

Engineering Rules (non-negotiable):
1. Laziness Protocol: smallest possible diff, bias toward deletion, single source of truth, no speculative abstractions.
2. Root Cause First: if fixing a bug, reproduce and understand it before editing.
3. Prove It Works: run real verification commands; do not rely on "it compiles".
4. Tidy: remove debug logs/temp files; match surrounding style.

Required Verification:
- Run: <exact test/build/smoke commands>

Return Format (concise, no raw log dumps):
- Status: done | blocked
- Changed files: <list with 1-line reason each>
- Proof: <exact commands run + key observed output>
- Notes / Risks: <only concrete assumptions or blockers>
```

### 2. Scout / Research Worker (Read-Only)

```text
Role: Read-only scout for "<topic>"

Question:
<Exact question to answer or surface area to map.>

Scope:
- Search in: <paths or modules>
- Do NOT modify any files.

Return Format (concise):
- Direct answer / map (file paths + line ranges + key symbols)
- Interfaces, callers, or test commands discovered
- Unknowns or ambiguities (if any)
```

### 3. Proof-Only Reviewer (Read-Only)

```text
Role: Independent diff reviewer - Lens: <Correctness | Concurrency | Security | Simplicity>

Target:
- Diff / files to review: <git diff command, branch, or file list>
- Context: <1-2 sentences on what the change is supposed to do>

Rules:
1. Do NOT modify any files.
2. Focus strictly on your assigned lens.
3. Proof-Only Rule: Only report an issue if you can cite the exact file/line AND trace a concrete failure mode, bug, security flaw, or unnecessary complexity. Do not report speculative nitpicks or style preferences.

Return Format:
- Verdict: clean | findings
- Findings (for each):
  - Severity: high | medium | low
  - Location: <file:line>
  - Proof: <exact failure path or concrete waste>
  - Minimal fix: <1-2 sentences>
```
