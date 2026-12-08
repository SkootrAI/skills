# Skootr Skills

A curated collection of agent skills pulled straight from the Skootr toolbox - battle-tested workflows we actually use day-to-day across Claude Code, Codex, Antigravity, and other agent harnesses.

## Skills

| Skill | Description | Harness support |
| --- | --- | --- |
| [**hashbrown**](skills/hashbrown/) | All-in-one engineering workflow skill combining Poteto Mode discipline with parallel multi-agent execution and proof-only review. | Claude Code, Codex, Antigravity, Cursor (subagent harnesses; `--solo` elsewhere) |

## Quick install

Using the Skills CLI:

```bash
npx skills add SkootrAI/skills
```

Or install manually by copying any `skills/<name>/SKILL.md` into your harness's skills directory:

- **Claude Code:** `~/.claude/skills/<name>/SKILL.md`
- **Codex:** `~/.codex/skills/<name>/SKILL.md`
- **Antigravity:** `~/.gemini/config/skills/<name>/SKILL.md`

## License

MIT
