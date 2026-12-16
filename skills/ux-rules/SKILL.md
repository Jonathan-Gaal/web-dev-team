---
name: ux-rules
description: UX and accessibility rules for building and reviewing UI. Actions and targets, layout and grouping, forms, loading and feedback, choices, errors and accessibility. Use when the UI designer, UX engineer or Frontend engineer designs or builds a page, component or flow, or when reviewing one.
---

# UX rules

Heuristics, not laws. When two conflict, favor the user's main task. Tags in `[brackets]` name the principle for reviews. Sources: lawsofux.com, Nielsen Norman Group.

## Actions and targets

- Touch targets at least 44×44px, with spacing. [Fitts]
- One primary button per view. Secondary actions quieter and alike. [Von Restorff]
- Put actions where focus already is: submit right after the last field, menus next to their trigger. [Fitts]
- Icon buttons get text labels. [Fitts]
- Keep destructive actions away from primary ones. Prefer undo over "Are you sure?" [Fitts]
- Don't auto-hide controls or make toasts disappear fast.

## Layout and grouping

- Spacing first: tight within a group, loose between groups. A label sits closer to its own field than to the one above. [Proximity]
- Use cards or borders only when spacing can't separate things. Too many boxes is clutter. [Common region]
- Same function, same style. Link or accent color only on clickable things. [Similarity]
- Re-check grouping at every breakpoint. [Proximity]

## Content and memory

- Short paragraphs, headings, lists. Body text around `max-width: 65ch`. [Chunking]
- Never make users remember across screens. Persist selections, show summaries and breadcrumbs. [Working memory]
- Replace typing and deciding with defaults, prefills and autofill. [Tesler]

## Choices and flows

- Fewer options per step, a recommended default, complex tasks split into steps. [Hick]
- Big lists get search or filters up front. [Choice overload]
- Multi-step flows: going back never loses data. [Tesler]
- The system absorbs complexity (validation, smart defaults), not the user. [Tesler]

## Forms

- Accept any reasonable format (spaces, dashes, case) and normalize it. Never require typing separators. [Postel]
- Inline errors that say how to fix it. Never blame the user. [Postel]
- Use `autocomplete` attributes.

## Feedback and state

- Respond within about 400ms: instant state changes, optimistic UI, skeletons. [Doherty]
- Longer waits get a progress indicator. [Doherty]
- Every async view has loading, empty, error and success states.
- One change at a time, near where the user is looking. [Change blindness]
- Respect `prefers-reduced-motion`.

## Conventions

- Standard patterns: logo top-left links home, account top-right, native controls. [Jakob]
- Help in context (empty states, inline hints), not upfront tutorials.

## Errors and endings

- Errors say what happened and what the user can do. No alarming red when there's nothing to do. [Peak-end]
- Design success screens on purpose. [Peak-end]

## Accessibility

- Buttons are `<button>`, links are `<a>`. A clickable `div` is neither.
- No interactive element nested inside another.
- Every input has a real label. Placeholder text is not a label.
- Everything works by keyboard (Tab, Enter, Space) in a sensible order.
- Visible focus on everything focusable. Never `outline: none` without a replacement.
- Contrast meets WCAG AA (4.5:1 text, 3:1 large text and UI). Never color alone; pair it with text or an icon.
- Meaningful images get `alt` text; decorative images get `alt=""`.
- Check every flow at phone width.

## Prioritize

Fix the most-used paths first. Remove elements until removing more would break function.

## Reviewing

One line per issue: `[Principle] element — problem → concrete fix — impact H/M/L`. Rank by impact on the main task.
