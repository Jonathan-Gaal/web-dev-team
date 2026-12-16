---
name: react
description: React rules for plain JavaScript projects. Rules of Hooks, when useEffect is the wrong tool, state design, memoization, list keys, context and forms. Use when the Frontend engineer writes, or the Code reviewer reviews, any React component or hook.
---

# React

Framework-agnostic: Vite, CRA or any React setup. Based on react.dev.

## Rules of Hooks

Call hooks at the top level of a component or custom hook. Never inside an `if`, a loop, a nested function or after an early return. React tracks hooks by call order.

```jsx
// Wrong
function Profile({ userId }) {
  if (userId) { const [name, setName] = useState(''); }
}
// Right
function Profile({ userId }) {
  const [name, setName] = useState('');
  if (!userId) return null;
}
```

## useEffect is for syncing with outside systems

An Effect syncs a component with something outside React: a subscription, a socket, a browser API, a widget. It is not "run this after render."

- **User event? Do it in the handler.** Don't set state in a click handler and then react to it in an Effect.
- **Derived data? Compute it during render.** `const visible = items.filter(i => i.category === filter)`. No Effect, no extra state.
- **Always clean up** what an Effect sets up: `return () => connection.disconnect()`.
- The dependency array says what the Effect syncs with. If you want to silence the exhaustive-deps lint, the Effect is doing too much or shouldn't exist.

## State

- Don't store what you can compute. `fullName` from `firstName` and `lastName` is derived, not state. Stored copies drift.
- Keep state where it's used. Lift it only to the nearest parent that needs it.
- Model async UI as one status value (`'loading' | 'error' | 'success'`), not several booleans that can contradict each other.

## useMemo and useCallback

Default to not using them. Use one only when a computation is really expensive or a `React.memo` child re-renders for no reason. Wrapping `count * 2` in `useMemo` costs more than it saves.

## List keys

Key by the item's stable id, not the array index: `items.map(item => <Item key={item.id} ... />)`. Index keys break silently on reorder, filter or insert, and state ends up on the wrong row.

## Context

Use context for data many components at different depths need: current user, theme, locale. For a prop one or two levels down, pass the prop. Every consumer re-renders when the value changes, so keep fast-changing state out of wide contexts.

## Forms

- Controlled (`value` + `onChange`) for anything with validation, formatting or synced state.
- Uncontrolled (a ref, read on submit) is fine for a simple form read once.

## Reviewing

- Any hook called conditionally, in a loop or after an early return?
- Any Effect reacting to state its own event handler just set?
- Any state that could be derived during render?
- Any memoization of trivial work?
- Any index used as a key on a list that can change?
- Any context that should be a prop, or holds fast-changing state?

Sources: react.dev ([Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects), [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect), [Passing Data Deeply with Context](https://react.dev/learn/passing-data-deeply-with-context)).
