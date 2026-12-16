---
name: readme-upkeep
description: Keep a project's README current as features ship, so the repo's front page always says what the project is, how to run it, what it needs, and where it stands. Docs writer runs it after a feature lands, when setup or scripts change, and before a project is shown to anyone.
---

# README upkeep

The README is the front page. Someone landing on the repo should know what it is and get it running in a few minutes, without asking.

## When

- A feature lands that changes what the app does.
- Setup changes: a new env var, script, service or migration step.
- Before the project is shown to anyone.

Update the sections that changed. Don't rewrite the whole file each time.

## Rules

- Document only what exists. Planned features go under Status as "next", never in Features.
- Env vars by name and purpose only. Never a value, a real key, or a real connection string.
- Every command is copy-pasteable and has been run once against the current code.
- Keep the user's own wording where it's still true.

## Sections

```markdown
# <Project>

<One or two sentences: what it does and for whom.>

<Live link and a screenshot, once deployed.>

## Features
- <What a user can do today, one line each.>

## Stack
React (JavaScript), <server framework>, PostgreSQL, <anything else that matters>.

## Run it locally
1. <Install command>
2. Copy `.env.example` to `.env` and fill it in.
3. <Database setup / migration command>
4. <Start command> → <URL>

## Environment variables
| Name | What it's for | Required |
|---|---|---|

## Scripts
| Command | What it does |
|---|---|

## Status
<What works, what's next, known gaps.>
```

## Keep `.env.example` in step

Every variable in the README table has a line in `.env.example` with a placeholder, and the other way round. If they differ, fix both in the same change.

## Once it's shown to people

Add these when the project is public or portfolio-facing:
- The problem it solves, and two or three key decisions with their tradeoffs (link `docs/decisions/` where they exist).
- How it was tested.
- A license, if the user wants one.

## Check

- A new env var in the code shows up in the README table and `.env.example`.
- Nothing in Features is unbuilt.
- The run steps work from a fresh clone.
