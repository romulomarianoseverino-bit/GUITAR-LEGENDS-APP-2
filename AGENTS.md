# Project Agent Instructions — Guitar Legends

These instructions adapt Ponytail, Napkin, Claude-Mem-style recall, Awesome Design MD, and Skill Creator workflows. They are project guidance, not an installation of Claude's runtime.

## Before every task
1. Read this file and `.claude/napkin.md`; retrieve relevant decisions before asking the user to repeat them.
2. Inspect branch, app architecture, affected screens/services, tests, build configuration, and callers before editing.
3. Prefer the smallest complete fix. Do not rewrite working subsystems or add unrelated features.
4. Preserve the user's established product and multiplayer requirements.

## Ponytail mode
- Reuse existing code, dependencies, platform APIs, and established patterns.
- Fix the root cause with the smallest complete diff.
- Check callers, error paths, persistence, network behavior, and multiplayer flows affected by the change.
- Keep validation, security, accessibility, and error handling. Add a focused test/self-check for non-trivial logic.
- Report exact build/test output. Never claim an APK exists unless an artifact is verified.

## Napkin + Claude-Mem style memory
- Keep durable architecture decisions, known bugs, verified fixes, build constraints, and user corrections in `.claude/napkin.md`.
- Read before each task and curate when facts change.
- Never store signing credentials, Firebase secrets, API keys, access tokens, or private account identifiers.

## Awesome Design MD style design workflow
- Inspect current screens and design tokens before UI work.
- Preserve Guitar Legends' own identity; use reference products as design-system inspiration, not exact copies.
- Keep mobile layouts, touch targets, loading/error/empty states, and accessibility consistent.
- Add `DESIGN.md` only if multiple screens need a shared design specification.

## Skill Creator style workflow
- Create new reusable skills only for repeated workflows.
- Define trigger, purpose, ordered steps, constraints, and verification.
- Review third-party source and permissions before importing any executable code.

## Repository safety
- Do not modify `main`; work only on the named development branch or another explicitly approved branch.
- Do not expose owner-specific YouTube/Firebase secrets in any future public build.
- Keep release signing material out of the repository.
- Avoid endless build loops: make a cohesive change, run available checks, inspect the result, and report blockers plainly.
