# AGENTS.md

This repository is Msasa, a writing skill. Its instructions live in `skills/write/`.

When you are asked to write, edit or review prose a person will read (copy, emails, resumes, posts, reports, scripts), or asked whether text reads as AI-written:

1. Read `skills/write/SKILL.md` and follow its workflow.
2. Load only the files it points to for the job: the relevant `skills/write/layers/<layer>/LAYER.md` and the `skills/write/core/` files.
3. Never invent facts. Mark missing proof as `[NEED: ...]`.

When you change the skill itself, keep paths inside `skills/write/` relative, and add a row to the routing table in `SKILL.md` for any new layer.
