# Deshawn Jeter’s web development team

17 December 2026

> Keep the current roster. The next improvement is to make one feature easy to trace from the initial request through review, testing and a fresh session.

## What’s working in the design

Nick Fury coordinates work while specialists own implementation. Batman and Black Widow review without editing code. Batgirl owns testing, and The Question investigates failures. This separation gives the coordinator a clear place to send failed work without asking reviewers to fix their own findings.

The knowledge workflow is equally useful. Jest previews proposed wiki changes and Wong is the sole writer. Keep routine project notes local so that only reusable lessons need that approval process.

## What to check first

**1. Push approval.** CLAUDE.md requires approval before every push. The README lists a broad local push permission that can skip the tool prompt. Remove that broad permission and verify that an ordinary push to a disposable local remote pauses for approval. Keep force pushes blocked.

**2. Project secrets.** The README describes protection for personal credentials but identifies a gap for project .env files. Define which files agents may access. Use dummy values to verify that file tools and shell commands respect the same boundary.

**3. Session handoffs.** The documented startup hook belongs to Axel. Its filename alone cannot tell us whether it handles web projects. Check what a new session loads before adding another hook. Verify the coaching send guard separately.

## Scope and evidence

At [choji · 7942316](https://github.com/DeshawnJeter/web-dev-team/tree/7942316281994a77e30cd278af019c4211c058b9), the repository contains only [CLAUDE.md](https://github.com/DeshawnJeter/web-dev-team/blob/7942316/CLAUDE.md) and [README.md](https://github.com/DeshawnJeter/web-dev-team/blob/7942316/README.md). The agent definitions, settings, hook scripts and build logs were unavailable. Runtime enforcement and build speed remain unverified.

# One feature, one trial build

> Use the existing test branch for the trial. It already includes PRs 1 and 2. The choji branch adds the roster and guardrail notes to main. PR 3 remains separate in the reviewed snapshot.

## How the three proposals fit

**[PR 1 · Build process and project memory](https://github.com/DeshawnJeter/web-dev-team/pull/1)**

Map Coordinator to Nick Fury and Architect to Mister Fantastic. Add DevOps to the role table so deployment has an explicit owner. Have Nick Fury record the current step, verification results and next action in the project handoff. Route proposed wiki lessons through Jest and Wong.

**[PR 2 · Documentation skills](https://github.com/DeshawnJeter/web-dev-team/pull/2)**

Use intake to clarify acceptance criteria. Have the docs writer update the project guide and README when behavior changes. Preserve the existing agent roster and guardrail notes when updating the team repository.

**[PR 3 · Technical skills](https://github.com/DeshawnJeter/web-dev-team/pull/3)**

Confirm the trial project uses React, plain JavaScript and PostgreSQL before applying stack guidance. Load only the references relevant to the task. Record which ones helped during review.

## Run the trial

**Plan.** Pick a small feature such as filtering a list by status. Define expected results for a match, no matches and a failed request. Record the start time and the tasks each specialist owns.

**Build and review.** Have Batgirl verify all three cases. Record the test command, outcome and reviewer findings. Route any failure to the responsible specialist and capture the result of the retest.

**Resume.** Open a fresh session. Check whether it can identify the last completed step, unresolved issues and next action without a verbal recap. Confirm that the team waits for approval before pushing.

## How to judge the result

Compare elapsed time with the two-to-three-hour target. Record approval wait time separately, along with retries and missed handoff details. Use the first run to identify bottlenecks. Repeat on a similar feature before drawing conclusions about speed.
