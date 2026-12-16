---
name: build-process
description: How a web app gets built, step by step, from brief to commit, with each step sized so a full build stays around 2–3 hours. Use when starting a project or feature, planning specs, deciding what "done" means, or deciding how much checking a change needs.
---

# Build process

The order is fixed. The depth of each step scales with what is at stake.

## Size the work first

| Work | Brief | Architecture | Specs |
|---|---|---|---|
| New app | Yes | Yes | One per feature |
| New feature in an existing app | No, add to the brief | Only if it changes the design | One |
| Bug fix or small tweak | No | No | Optional; a failing test is the spec |

## Steps

1. **Brief (Planner).** Fill `templates/brief.md`. If the user handed one over, check it and fill gaps rather than rewrite it. Keep every decision the user made.
2. **Design (Architect, Research engineer).** Architecture doc: components, data flow, database tables, where secrets live. Research engineer confirms each API and library against official docs before anything gets built on it. Record each lasting choice in `docs/decisions/` from `templates/decision.md`.
3. **Specs (Planner).** Fill `templates/spec.md`. A spec is small enough to build and check in one sitting. The done check is concrete: a command, a test or a browser step with an expected result.
4. **Build (Frontend, Backend, AI engineers).** One spec at a time. Run the edge-case sweep below on any code with branches, user input, state or an outside service. Write the tests `skills/testing-bar/SKILL.md` asks for, alongside the code.
5. **Check.** Run the done check yourself. Done means:
   - the app builds and the test suite is green,
   - the spec's done check passes,
   - UI changes were opened in a browser and match the intent, including the state that changed (hover, open modal, error, mobile width).
   If something can't be checked right now, say so. Never report it as working.
6. **Review (Code reviewer, Security reviewer).** Code reviewer on every spec. Security reviewer on high-stakes specs and anything touching auth, payments, user data or an AI feature.
7. **Commit.** Only when the user asks. Tests green first. One spec per commit keeps history readable.

Update `docs/<project>-handoff.md` after each spec and whenever work stops.

## Edge-case sweep (seconds, every time)

For code with a branch, input, state or a dependency, ask:

- Empty, null or missing input?
- Boundary values: zero, negative, max, just over max?
- The outside service is down or slow?
- Called twice: double submit, retry, two users at once?
- Caller isn't allowed to do this?

If none apply, say so and move on. If one does, think it through properly: combinations, failing halfway, malformed input, what a retry leaves behind. Each real edge case gets a test.

## High-stakes work

Money, auth, real user data with rules that must hold (no double charges, stock never negative), or anything that can't be undone (delete, send, charge). It skips the shortcuts:

- Full edge-case pass from the start.
- Tests on every branch, plus a browser test of the flow.
- Security review before commit.

## Time budget

| Step | Typical cost |
|---|---|
| Brief and architecture | 10–15 min per app |
| Spec | 2–5 min each |
| Edge-case sweep | Under a minute per piece |
| Tests | Mostly on the must-not-break logic |
| Handoff update | About a minute |

If a step keeps running long, the spec is too big. Split it.

## Turning up the dial (opt-in)

Use these when the user asks or the stakes call for it. They are not defaults:

- A second-opinion review from a different model.
- Browser tests for every flow, not just the key ones.
- A performance pass on slow pages or heavy queries.
- A full spec for a bug fix.
