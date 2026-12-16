---
name: browser-testing
description: Lean browser end-to-end testing with Playwright. Setup for a repo that lacks it, which few flows to cover, how to write a test that proves something, and the commands to run the suite or one test. Use when the Test engineer adds, runs or debugs a browser test, or a project's key user flow has no test yet.
---

# Browser testing

Cover the flows that would hurt if they broke, not every screen. A full-app build should need a handful of browser tests, not dozens.

## What to cover

| Cover | Skip |
|---|---|
| Signup and login | Static pages |
| The app's core action (the thing it exists to do) | Every form variant |
| Payment or anything that moves money | Pure styling |
| Any flow that writes important user data | Flows already covered by a unit test |

Usually 3 to 6 tests. Add one when a bug escapes to a flow that had none.

## Setup (only if missing)

Check first for `playwright.config.js` and `@playwright/test` in `package.json`.

```bash
npm i -D @playwright/test
npx playwright install chromium
```

Pin the exact version you install. `playwright.config.js`:

```js
import { defineConfig, devices } from '@playwright/test';
const isCI = !!process.env.CI;
const BASE_URL = process.env.E2E_BASE_URL ?? 'http://localhost:5173';

export default defineConfig({
  testDir: './e2e',
  forbidOnly: isCI,
  retries: isCI ? 2 : 0,
  use: { baseURL: BASE_URL, trace: 'on-first-retry', screenshot: 'only-on-failure' },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
  webServer: { command: 'npm run dev', url: BASE_URL, reuseExistingServer: !isCI },
});
```

Set `BASE_URL` and `command` to the project's dev server. Add `"e2e": "playwright test"` to scripts. Add `playwright-report/` and `test-results/` to `.gitignore`.

**Separate test database.** The e2e server points at its own Postgres database (e.g. `DATABASE_URL` from `.env.test`), seeded fresh. Never the real one.

## Writing a test

```js
import { test, expect } from '@playwright/test';

test('user can create a project', async ({ page }) => {
  await page.goto('/projects');
  await page.getByRole('button', { name: 'New project' }).click();
  await page.getByLabel('Name').fill('Launch plan');
  await page.getByRole('button', { name: 'Create' }).click();
  await expect(page.getByRole('heading', { level: 1 })).toHaveText('Launch plan');
});
```

- **Assert the exact value** the user should see (the amount, the count, the error text). `toBeVisible()` alone only proves something rendered.
- **Find elements by role, label or text.** Not CSS classes or `nth-child`.
- **Use `await expect(...)` assertions.** They retry. Never `waitForTimeout`.
- **Each test seeds its own data.** No test depends on another's leftovers.
- **See a new test fail once** (break the code or the expected value) before trusting it.
- **No `test.only` in committed code.**

## Running

```bash
npm run e2e                                   # whole suite
npx playwright test e2e/projects.spec.js      # one file
npx playwright test -g "create a project"     # one test by name
npx playwright test --headed                  # watch it run
npx playwright show-report                    # last report
```

Failures leave a screenshot and trace in `test-results/`. Open a trace with `npx playwright show-trace <path>`.

## Reporting

Give the pass and fail counts and anything skipped. If the browser couldn't launch, say the suite didn't run. Never report that as a pass.
