# ASAI

**AI skills as intended. A skill for writing skills.**

ASAI teaches an agent how to write a good `SKILL.md`. Keep the facts. Cut the fluff. Do not babysit the model.

It is short on purpose. The skills it writes are short too.

Works with **Claude Code**, **Codex**, **OpenCode**, and **Antigravity**.

## The idea

- The model is smart. It already knows how to use tools.
- Keep what it cannot know: real commands, paths, names, values, gates, quirks.
- Cut what it does anyway: how to look, how to verify, what to do first.
- Show the way with a line of flow. Skip the choreography.
- State a limit once, as a fact. Not as a rule of conduct.
- If a line would make a smart reader roll their eyes, delete it.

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
