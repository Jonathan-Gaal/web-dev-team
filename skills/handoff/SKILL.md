---
name: handoff
description: Keep a project's docs/<project>-handoff.md current so any later session, after a restart or context reset, can pick the project up without re-explaining. Use after each spec, when a build goes green or gets blocked, before a risky step, before switching projects, and whenever the user says they're stopping.
---

# Handoff

Owner: Coordinator. One file per project: `docs/<project>-handoff.md`. Write it for a reader with zero context.

## When

- A spec is done, or blocked.
- Before a long or risky step.
- Before switching to another project.
- The user says they're stopping.

No need to ask first. Reply with one line: "handoff updated: <file>".

## How

1. Get facts from the work plus `git status`, `git log --oneline -5` and the current branch. Don't rely on memory.
2. Rewrite the file in place. Replace stale lines; don't append "update" sections. Git keeps the old versions.
3. Keep it under about 50 lines. Link to files instead of copying them.

## Shape

```markdown
---
project: <name>
updated: <YYYY-MM-DD>
next: <the very next concrete action, one line>
---
# <Project> handoff

**Where:** <repo path> · branch `<branch>` · last commit `<hash>`
**Live:** <URLs> (omit if none)

## Status
- <done and verified, with where to see it: test, commit, URL>
- <in progress: exactly what's half-done>

## Open items
- <unfinished work, things not yet verified>

## Needs the user
- <decisions only the user can make; omit if none>

## Gotchas
- <traps the next session would hit>
```

## Rules

- **Facts only.** Every "done" item was verified, or it's listed as in progress.
- **No secret values.** Name variables (`DATABASE_URL`), never their contents.
- **Don't fix things while writing it.** Put problems under Gotchas or Open items.
- A lesson that applies beyond this project goes in `docs/<project>-notes.md`, and from there to `~/edward` only with the user's approval.

## Starting a session

Read `docs/<project>-handoff.md` and `docs/<project>-brief.md` first. If `updated` is more than a week old, check its claims against git before acting.
