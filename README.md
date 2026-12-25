# ASAI

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-blue" alt="License: CC BY 4.0"></a>
  <a href="https://code.claude.com/docs/en/skills"><img src="https://img.shields.io/badge/Claude-Skill-D97757" alt="Claude Skill"></a>
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen" alt="dependencies: none">
  <img src="https://img.shields.io/badge/status-active-blue" alt="status: active">
</p>

**AI skills as intended. A skill for writing skills.**

ASAI teaches an agent how to write a good `SKILL.md`. Keep the facts. Cut the fluff. Do not babysit the model.

It is short on purpose. The skills it writes are short too.

Works with **Claude Code**, **Codex**, **OpenCode**, and **Antigravity**.

## Install

```bash
git clone https://github.com/WitnessVisuals/AI_skills_as_intended.git
```

Copy the `asai` folder into your agent's skills folder.

| Agent | Global folder | Project folder | Invoke |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` | `/asai` |
| Codex | `~/.agents/skills/` | `.agents/skills/` | `$asai` or `/skills` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` | `@asai` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` | auto |

```bash
# example: global install for Claude Code
cp -R AI_skills_as_intended/asai ~/.claude/skills/
```

```powershell
# Windows
Copy-Item -Recurse -Force .\AI_skills_as_intended\asai "$HOME\.claude\skills\"
```

Codex 0.176+ hides skill descriptions from its skill list by default. Invoke with `$asai` or `/skills`.

## Use it

Ask your agent to write, review, or trim a skill:

> Turn my deploy notes into a skill.
>
> Review this SKILL.md and cut the fat.

## License

ASAI © 2026 Witness Visuals. Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

Free to reuse with credit: give appropriate credit to **Witness Visuals / AI_skills_as_intended**, link the license, and indicate if changes were made.
