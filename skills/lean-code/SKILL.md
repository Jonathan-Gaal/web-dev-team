---
name: lean-code
description: Keep code and dependencies to the minimum that reads clearly. A short ladder (does it need to exist, is it already here, does the platform do it, is it installed, write the minimum), a check before adding any package, and a clarity floor so "less" never means clever. Use when building a feature, fixing a bug, adding a dependency, or reviewing a diff for bloat.
---

# Lean code

Aim for the least total complexity a reader has to hold, not the fewest characters.

## First, scope the change completely

Read the code the change touches. List every place it has to reach: callers, tests, config, exports. Finish all of it. Extra features aren't scope.

## The ladder

Stop at the first rung that works.

1. **Does it need to exist?** Build what was asked. No option, layer or hook for a caller that doesn't exist yet.
2. **Is it already in the codebase?** Search before writing. Reuse the existing helper or component the way nearby code does. If nothing fits, copy the closest one's markup and adapt it. Shared logic stays in one place.
3. **Does the language or platform do it?** `Intl`, `URLSearchParams`, `structuredClone`, native `<dialog>`, `fetch`. These beat both hand-rolled code and a package.
4. **Is it an installed dependency?** Use what's already in `package.json`.
5. **Write the minimum that reads clearly.** Then stop.

## Before adding a package

Stop at the first yes:

1. **Crypto, auth or sessions, payments or money math, dates and time zones, or parsing untrusted input?** Use a well-tested library. Never hand-roll these.
2. **Does it replace large, genuinely hard logic?** Use the library.
3. **Does something in `package.json` already do it?** Use that. Two libraries for one job is worse than either.
4. **Otherwise, if it's a small, bounded function, write it yourself.** Even if it's a few more lines than an import.

When you do add one: pin the exact version, commit the lockfile, and prefer a release that's at least two weeks old unless it's a security fix.

## Clarity floor

When lean and readable conflict, readable wins. These cuts make code worse:

- Nested ternaries, three-in-one chains, clever regex where a plain `if` reads at a glance.
- Short names (`u`, `d`, `tmp2`).
- Inlining a well-named helper whose name explained why.
- Merging two ideas into one function because they look alike today.

Lean code removes layers, options, files and wrappers. It doesn't compress what's left.

## Never cut

Anything requested, input validation, auth and ownership checks, error handling that surfaces failures, loading/empty/error states, accessibility, and tests on logic that can't break.

## Deliberate shortcuts

If you ship the simple version knowing it'll need more later, mark it where it lives:

```js
// shortcut: in-memory cache, no eviction. Upgrade past one server or ~10k keys.
```

List every shortcut in the final report. `grep -rn "shortcut:"` is the ledger. No shortcuts on money, auth or user-data code.

## Bug fixes

Find every caller of the function first. Fix the root cause once, in the shared code, not a patch per call site.

## Reviewing

One line per finding: what it is, what it costs, the smaller option.

- Built for a caller or option nobody asked for?
- Hand-rolled something the codebase, platform or an installed package already does?
- A wrapper or abstraction with exactly one use?
- A new package that fails the check above?
- Golfed past the clarity floor?
- Something from the never-cut list removed "to keep it simple"?
- Any unmarked shortcut?
