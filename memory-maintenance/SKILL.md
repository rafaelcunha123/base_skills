# Memory Maintenance Skill

## Purpose

Keep assistant memory compact, current, and useful for future planning.

## When to Use

Use this skill when:
- ending or closing out a session
- pruning `70_NEXT.md`
- updating project state, decisions, business context, or project knowledge
- adopting or migrating assistant memory versions

Do not use this skill for normal code exploration unless memory files are being changed.

## Inputs Needed

- Work completed in the session.
- Files changed.
- Validation run.
- User-facing/API/DB behavior changes.
- Remaining active work.

## Workflow

1. Before final closeout work, ask whether to use `improve` with `/improve branch` to review current branch/session changes.
   - If yes, read `../skills/improve/SKILL.md`, run the advisory Improve branch review, let the user iterate on accepted improvements, then resume closeout.
   - If no, continue closeout normally.
2. Update `20_BUSINESS_CONTEXT.md` only if business context changed; keep under 100 lines.
3. Rewrite `50_CURRENT_STATE.md` as current state, not session history.
4. Rewrite `60_DECISIONS.md` only for durable decisions that affect future work.
5. Prune `70_NEXT.md`:
   - delete fully completed blocks
   - keep completed subtasks only inside unfinished active blocks
   - do not use it as a changelog
6. If a completed block was implemented from a plan file under `assistants/dev_assistant/plans`, delete only that exact completed plan file after pruning the corresponding `70_NEXT.md` entry; keep incomplete, blocked, deferred, unrelated plans, and the folder itself.
7. Update `80_PROJECT_KNOWLEDGE.md` with reusable insights, patterns, pitfalls, or commands.
8. Update docs/contracts when behavior changed:
   - OpenAPI for API changes
   - DB schema and Mermaid for DB changes
   - public and embedded docs for user-facing changes

## Outputs

- Compact memory files.
- Active next actions only.
- Completed plan files removed from `assistants/dev_assistant/plans`.
- Clear validation status.

## Validation

- Memory files stay within their intended size.
- No dated session-log accumulation remains.
- Changed memory files pass the mojibake scan.
