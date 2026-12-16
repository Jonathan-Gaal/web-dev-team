---
name: testing-bar
description: How much to test and what a good test proves. Test effort goes where a bug would hurt, not to every file touched. Use when deciding which tests a spec needs, writing tests, fixing a bug, or reviewing tests.
---

# Testing bar

Test what would hurt if it broke. Skip what eyeballing the screen would catch.

## How much

| Tier | What | Tests |
|---|---|---|
| Must test | Calculations, validation, money amounts, auth checks, writes that must not corrupt data, shared helpers, bug fixes | Every branch and boundary case |
| Smoke test | Components with states (loading, error, empty, success), forms | One test per state |
| Skip | Presentational components, layout, config, constants, thin wrappers | None |

Classify by what the code does, not by whether it was touched. If a branch or calculation shows up in a "skip" file, it moves up a tier. When unsure about money or auth, tier up.

## Browser tests

A few key user flows, not every screen: sign up or log in, the core action, checkout if there is one. Use a separate test database. See `skills/browser-testing/SKILL.md` if it's installed.

## What a good test proves

A test that stays green when the code is wrong is worse than no test.

1. **Known answers.** Expected values come from the spec or a hand calculation. Never run the code and paste its output into the assertion; that locks in the bug.
2. **Check the value, not that something exists.** `toBeDefined`, `toBeTruthy` or "renders without crashing" is never the only assertion. Check the exact total, text or error.
3. **Prove it can fail.** For each must-test test, break the code once (flip a comparison, return a constant), see it go red, then restore.
4. **Fake only the outside.** Mock the network, clock, database or third-party SDKs. Never mock the code under test.
5. **Names state the claim.** `applies 10% discount before tax`, not `calculateTotal works`.

## Bug fixes

1. Write a test that reproduces the bug and see it fail for the right reason.
2. Fix the code. The same test goes green.
3. Keep the test so the bug can't come back quietly.

No reproducing test means the fix is unverified. This matches the Debugger's "no guess fixes" rule.

## Running tests

- While building, run the tests near the change. Before calling a spec done, run the full suite.
- Use the same command every time. Never swap in an easier one to get a pass.
- Report failures only: the failing test's name and the end of its output.

## At handoff

List what the tests prove and what still needs a human eye: visual polish, copy, real third-party behavior. Manual testing then targets only the gaps.
