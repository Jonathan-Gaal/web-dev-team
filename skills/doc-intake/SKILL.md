---
name: doc-intake
description: How the Planner or Architect handles a brief, PRD, spec, schema or architecture doc that was handed in instead of written from scratch. Check it against a short checklist, fill what's missing, strengthen what's weak, keep every human decision, and report what changed. Use whenever a doc of that type already exists in docs/ or arrives with the request.
---

# Doc intake

Use this when a doc arrives already written: the user drafted it, someone handed it over, or an earlier session left it. Every build should start from a doc that meets the same bar, whoever wrote it.

Intake replaces writing from scratch. It is not an extra step.

## When it applies

- A doc already exists at its project path (see the layout below), or
- the request includes or links one, whatever it's called ("requirements", "one-pager", notes).

If the doc is really just an idea (less than a third of the checklist is there), treat it as the request and write the doc normally. Keep everything it says, and say so in the report.

## One pass

1. **Check.** Go through the checklist for its type. Mark each item present, weak or missing.
2. **Fix in place.** Rewording for clarity is fine. Changing meaning is not.
   - Fill missing items. If an item needs a product decision the doc doesn't make, ask the user. Don't invent one.
   - Strengthen weak items: make criteria testable, name vague risks, add the error and empty paths the happy path skipped.
3. **Report** what changed (format below).

No revision loops. If the doc needs more than you can fix without the user, stop and ask.

## The user's decisions stand

Every explicit choice is fixed: scope in or out, stack, auth method, features and priority, data kept, deadlines.

- Never remove, reverse or quietly narrow one, including "simplifying" it.
- If a decision looks wrong (it conflicts with another part, or it's unsafe), flag it and ask. Keep it as written until the user answers.
- Adding is safe. Changing is a question.

## Checklists

No "TBD" anywhere. "N/A: <reason>" is fine where something truly doesn't apply.

| Doc | Path | Owner | Minimum bar |
|---|---|---|---|
| Brief | `docs/<project>-brief.md` | Planner | Who has the problem and why it matters. An explicit out-of-scope list. Features with priority. Definition of done that a person or test can check pass/fail. Money, auth, user data or irreversible actions named where they exist. |
| Spec | `docs/specs/NNN-<name>.md` | Planner | Goal, inputs and outputs, files touched, acceptance criteria as pass/fail checks, at least one error or empty case, and the command that proves it's done. |
| Architecture | `docs/<project>-architecture.md` | Architect | Components and where each runs, how data moves, where auth and input checks happen, every API with method, path, request, response and errors. |
| Schema | in the architecture doc or `docs/decisions/` | Architect, Backend engineer | Every table has a purpose. Every column has a type, null rule and reason. Every foreign key says what happens on delete. Indexes name the query they serve. |
| Decision | `docs/decisions/NNN-<name>.md` | Architect | The choice, the options considered, why this one, and what it costs. |

## Report

```markdown
Intake: <path> (<type>, from <user | earlier session | request>)
- Present: <n> · Strengthened: <n> · Added: <n>
- Strengthened: <item: was → now, one line each>
- Added: <item, one line each>
- Kept as written, flagged: <decision and why, or "none">
- Open questions for the user: <or "none">
```

Keep it short. The user reads this to see what happened to their doc without diffing it.
