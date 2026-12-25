---
name: asai
description: Write or tighten agent skills (SKILL.md): what to keep, what to cut, how to phrase it.
---

# ASAI

The reader is a smart agent that already knows how to use tools. Every line must carry something it couldn't know or would get wrong: real commands, paths, names and values, gates, quirks, house conventions, dated counts. Leave out what it does anyway: basic tool use, obvious verification, choices it can make from context.

One line of flow or a short map shows the way; the steps don't need choreography. State a constraint once, as a fact. When a skill covers several situations, give the deciding rule, not a branch for every case.

Rule of thumb: if a sentence would make a smart reader roll their eyes ("don't try to bypass it"), cut it. If it would make them ask "how?" or "where exactly?", keep it.

| Cut | Keep |
|---|---|
| "The rule for every request: search → look at the preview → download only what fits." | "The flow is: REST search (previews come embedded) → look at the preview image → fetch the item page for its download link." |
| "Prefer 1K assets; use 2K when it will be seen close-up; only take 4K if the user asks." | "Prefer 1K/2K texture versions." |
| "Pages also link to Patreon … Don't try to bypass them." | "Patreon-only: `.sbs`/`.sbsar` sources, 4K/8K skyboxes, `smart_material` and `asset_pack`." |
| "Remember to verify the output before finishing." | "Output lands in `dist/manifest.json`; timestamps are UTC." |

Prefer tables, real names and paths, and commands to prose; one concrete value beats a placeholder. Long reference material (schemas, catalogs, policies, templates) goes to `references/` with a one-line pointer from SKILL.md; helper code to `scripts/`. SKILL.md stays complete for the common path.

Before shipping: verify every command, path and fact once; delete or fix what you can't verify. Date-stamp counts or drop them.
