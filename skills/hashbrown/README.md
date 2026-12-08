<p align="center">
  <img src="hashbrown.png" alt="hashbrown sticker" width="180" />
</p>

<h1 align="center">hashbrown</h1>

<p align="center">
  <strong>Shred big tasks into isolated parallel strips. Crisp each one clean with zero slop. Plate one tidy, verified result.</strong>
</p>

---

An all-in-one engineering workflow skill for AI coding agents that combines **Poteto Mode** engineering discipline with **parallel multi-agent execution** (agent swarms, Claude Ultracode-style fan-out, and proof-only review).

What happens when you take a potato (`poteto`), shred it into parallel strips, crisp each one clean with zero slop, and plate it into one tidy, verified result? **Hashbrowns.**

## Credits and inspiration

`hashbrown` builds directly on the ideas popularized by **[@poteto](https://github.com/poteto)** in **[Poteto Mode](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md)** ([`pstack`](https://github.com/cursor/plugins/tree/main/pstack)): front-door playbook routing, explicit checklists with `skip: <reason>` accountability, the **Laziness Protocol**, **Root Cause First**, **Prove It Works**, and anti-slop verification discipline.

We paired that foundation with parallel orchestration patterns from **agent swarms** and **Claude Code's Ultracode / Ultrareview** (effort gating, Coordinator-Worker fan-out across isolated git worktrees, and proof-only multi-angle review).

## How it differs from Poteto Mode

| Aspect | Poteto Mode (`pstack`) | `hashbrown` |
| --- | --- | --- |
| **Execution model** | Playbook-driven single-agent workflow with deliberate subagent calls | Explicit Coordinator-Worker **parallel fleet** with disjoint file ownership and isolated git worktrees |
| **Effort gating** | Runs the matched playbook directly | Auto-gates `--solo` vs `--fleet` based on task size so small fixes do not burn quota on a swarm |
| **Final review** | Verification-first checks before claiming done | Adds a parallel **proof-only multi-angle review** (Correctness, Concurrency, Security, Simplicity) that drops speculative nitpicks |
| **Packaging** | Full plugin suite with 20+ modular playbooks and principle files | Single self-contained `SKILL.md` (6 core playbooks + worker brief templates) that drops into any subagent-capable harness |

## How it works

1. **Route & Gate** - Matches your goal to a playbook (`bugfix`, `feature`, `refactor`, `audit`, `migration`, or `investigation`) and decides `--solo` vs `--fleet`.
2. **Shred** - In fleet mode, maps the repo with read-only scouts, splits work into non-overlapping file strips, and fans out parallel workers in isolated worktrees with self-contained briefs.
3. **Crisp** - Enforces four rules across every worker: **Laziness Protocol**, **Root Cause First**, **Prove It Works**, and **Tidy / Anti-Slop**.
4. **Merge & Review** - Integrates strips, runs real build/test checks, and runs parallel read-only reviewers that only report issues backed by an exact code path or reproduction.
5. **Plate** - Cleans up worktrees/temp files and delivers a tight summary with exact verification proof.

## Install

Drop [SKILL.md](SKILL.md) into your agent's skills directory:

- **Claude Code:** `~/.claude/skills/hashbrown/SKILL.md`
- **Codex:** `~/.codex/skills/hashbrown/SKILL.md`
- **Antigravity:** `~/.gemini/config/skills/hashbrown/SKILL.md`
- **Cursor / other harnesses:** Copy `SKILL.md` into your local skills directory

Or install via the Skills CLI:

```bash
npx skills add SkootrAI/skills --skill hashbrown
```

## Usage

```text
/hashbrown fix the auth token refresh race condition
/hashbrown --solo simplify the CSV parser in utils/csv.ts
/hashbrown --fleet migrate all API routes in src/routes/ from v1 to v2
```

*Note: Built for harnesses that support parallel subagents. On single-agent runtimes, use `--solo` mode.*
