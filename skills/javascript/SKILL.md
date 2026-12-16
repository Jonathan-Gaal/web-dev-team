---
name: javascript
description: Plain JavaScript runtime gotchas that cause real bugs. Async/await, concurrency, nullish values, this, closures, circular imports, leaks, plus runtime validation at the edges since there's no compiler. Use when writing or reviewing any JavaScript, frontend or backend.
---

# JavaScript

No type checker catches these, so they're worth knowing cold. Based on MDN.

## Validate at the boundary, at runtime

No compiler checks your data shapes. Anything from outside (request bodies, query params, API responses, `localStorage`, env vars) gets checked when it arrives, before the rest of the code trusts it.

- Options: a schema library like zod, or a small hand-written check for a simple shape. Pick per project; don't add a library for one two-field object.
- Validate once at the edge and pass clean data inward. Don't re-check the same value in every function.
- Fail loudly with a clear message. Don't fill in defaults silently.

## Async

- **Wrap `await` in `try/catch`**, and never swallow the error. Handle it or rethrow it.
- **Check `res.ok`.** `fetch` doesn't throw on a 404 or 500.
- **Run independent calls together**: `const [user, posts] = await Promise.all([getUser(id), getPosts(id)])`. Awaiting them one after another is slower for no reason. Use `Promise.allSettled` when one failing shouldn't sink the rest.
- **An `async` function always returns a promise.** A missing `await` gives you a pending promise, not the value, and errors in it go unhandled.

## Values

- **`??` instead of `||`** when `0`, `""` or `false` is a valid value. `options.pageSize ?? 20` keeps a real `0`; `||` replaces it.
- **`===`, never `==`.**
- **Optional chaining (`a?.b?.c`) for values that may truly be missing.** Not as a blanket way to hide bugs where the value should exist.
- **Numbers are floats.** `0.1 + 0.2 !== 0.3`. Store money as integer cents.

## this and closures

- **Arrow functions have no own `this`.** Fine for callbacks, wrong for object methods.
- **`let`/`const` in loops, never `var`.** `var` shares one binding, so every callback sees the last value.

## Modules

- **Circular imports** only work if the imported value is used inside a function called later. Using it at the module's top level gets `undefined` or throws. Fix it by moving the shared piece into a third module.

## Leaks

Common causes: listeners never removed, intervals never cleared, module-level caches that never evict. `AbortController` ties teardown to one call:

```js
const controller = new AbortController();
window.addEventListener('resize', onResize, { signal: controller.signal });
// later: controller.abort();
```

## Reviewing

- Is outside data validated where it enters?
- Every `await` handled? Every `fetch` checks `res.ok`?
- Independent calls run one after another?
- Any `||` where `0`, `""` or `false` is valid? Any `==`?
- Money as floats?
- Arrow function as a method, or `var` in a loop closure?
- Listener or interval added with no teardown?

Sources: MDN ([async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function), [Promise.all](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all), [Nullish coalescing](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing), [Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Closures), [Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules)).
