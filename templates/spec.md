# Spec NNN: <feature name>

Owner: Planner. Copy to `docs/specs/NNN-<name>.md`. One feature, buildable and checkable in one sitting.

## Goal
<what the user can do when this is done>

## Done check
<the exact command, test or browser step, and the expected result. "Logging in with test@example.com shows 'Welcome, Test'", not "login works".>

## Inputs and outputs
<forms, API request and response shapes, database tables touched>

## Files
<the files this will likely touch; if it's more than about 5, split the spec>

## Tests
- Must test: <logic, validation, money, auth, writes>
- Smoke test: <components with states>
- Skip: <presentational pieces>

## Edge cases
<sweep result: empty input, boundaries, service down, double submit, no permission. Write "none apply" if true.>

## High stakes?
<yes or no. If yes: full edge-case pass, tests on every branch, Security review.>

## Out of scope
- <what this spec deliberately leaves out>
