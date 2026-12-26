<p align="center">
  <img src="assets/banner.webp" alt="ASAI" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-blue" alt="License: CC BY 4.0"></a>
  <a href="asai/SKILL.md"><img src="https://img.shields.io/badge/Agent-Skill-3B82F6" alt="Agent Skill"></a>
</p>

<p align="center">
  <a href="https://code.claude.com/docs/en/skills"><img src="https://img.shields.io/badge/Claude%20Code-D97757?logo=claude&logoColor=white" alt="Claude Code"></a>
  <a href="https://developers.openai.com/codex"><img src="https://img.shields.io/badge/Codex-10A37F?logo=gnometerminal&logoColor=white" alt="Codex"></a>
  <a href="https://opencode.ai"><img src="https://img.shields.io/badge/OpenCode-3B82F6?logo=opencode&logoColor=white" alt="OpenCode"></a>
  <a href="https://antigravity.google"><img src="https://img.shields.io/badge/Antigravity-4285F4?logo=google&logoColor=white" alt="Antigravity"></a>
</p>

<h3 align="center">Write skills that respect the reader.</h3>

<p align="center">
  ASAI is an agent skill for writing <code>SKILL.md</code> files.<br>
  Keep the facts. Cut the fluff. Do not babysit the model.
</p>

<p align="center">
  <img src="assets/before-after.webp" alt="Before and after: bloated notes cut down to a clean skill" width="100%">
</p>

## Use it

Ask your agent to write, review, or trim a skill:

> Turn my deploy notes into a skill.
>
> Review this SKILL.md and cut the fat.

| Before | Cut | After |
| :---: | :---: | :---: |
| <img src="assets/before.webp" alt="A thick stack of printed pages on a dark card" width="268"> | <img src="assets/cut.webp" alt="Scissors cutting through the stack" width="268"> | <img src="assets/after.webp" alt="A clean card with black bars, a blue bar, and a check badge" width="268"> |

| Cut | Keep |
| --- | --- |
| "Prefer 1K assets; use 2K when it will be seen close-up; only take 4K if the user asks." | "Prefer 1K/2K texture versions." |
| "Remember to verify the output before finishing." | "Output lands in `dist/manifest.json`; timestamps are UTC." |

### Bloat → Cut → Tidy → Check

<p align="center">
  <img src="assets/four-cards.webp" alt="Bloat, cut, tidy, check" width="100%">
</p>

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

## License

ASAI © 2026 Witness Visuals. Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

Free to reuse with credit: give appropriate credit to **Witness Visuals / AI_skills_as_intended**, link the license, and indicate if changes were made.

<p align="center">
  <img src="assets/pattern.webp" alt="" width="100%">
</p>
