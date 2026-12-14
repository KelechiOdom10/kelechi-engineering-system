# <Product>

<One sentence: what it is and the single most important architectural invariant.> (`package.json` / `Makefile` has `check`, `test`, `dev`.)

- Parse external data at the edge with zod (or Pydantic); trust typed records inside.
- Every query on user data takes `user_id` and filters soft-deleted rows.
- Comments only for a non-obvious why.
- Living docs live in `docs/` (`product.md`, `domain.md`, `design.md`, `adr/`); open only when relevant to the task. Proving behaviour: `.claude/skills/verify/SKILL.md`.
