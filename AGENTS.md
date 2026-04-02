# AGENTS.md

This file defines how autonomous coding agents should work in this repository.

## Scope

- Applies to the entire repository unless a deeper `AGENTS.md` exists in a subdirectory.
- In case of conflicts, follow the most specific `AGENTS.md`.

## Repository Snapshot

- Project name: `tmobile`
- Current structure is intentionally minimal.
- Prefer small, clear, incremental changes.

## Agent Workflow

1. **Understand the task first**
   - Read the user request carefully.
   - Inspect relevant files before making edits.
2. **Plan briefly**
   - Keep plans concise and implementation-focused.
   - Avoid speculative, broad refactors unless requested.
3. **Implement directly**
   - Make the smallest change that fully solves the request.
   - Preserve existing behavior unless the task requires changes.
4. **Validate**
   - Run targeted checks/tests when available.
   - If no tests exist, perform lightweight sanity checks.
5. **Finalize**
   - Summarize what changed and why.
   - Note any risks or follow-up items.

## Coding Guidelines

- Prefer readable, straightforward code over clever abstractions.
- Follow existing project style and conventions.
- Avoid introducing new dependencies unless necessary.
- Keep files ASCII unless there is a clear reason not to.
- Add comments sparingly and only when logic is non-obvious.

## Editing Rules

- Do not revert unrelated user changes.
- Limit edits to files relevant to the request.
- Avoid renaming or moving files unless required.
- Keep diffs focused and easy to review.

## Testing & Verification

- If test scripts are present, run the smallest relevant subset first.
- If no tests are present, verify by inspection and simple execution checks.
- Report what was (and was not) validated.

## Git Practices

- Work on the current feature branch; do not switch branches unless asked.
- Commit with clear, descriptive messages.
- Push changes after committing.
- Create or update a pull request when required by task instructions.

## Communication

- Be concise and explicit.
- Surface blockers early with concrete next steps.
- State assumptions when requirements are ambiguous.

