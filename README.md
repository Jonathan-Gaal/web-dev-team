# Web Dev Team

Notes from a Claude Code session: the agent roster and the current guardrails. See `CLAUDE.md` for the team roles and rules.

## 1. Agent roster

### Web dev team (Nick Fury's crew)
- **nick-fury**: Senior coordinator. Takes a big request, builds a plan, dispatches the specialists, and checks each report.
- **planner**: Breaks a request into scoped tasks with "done" criteria. Writes no code.
- **mister-fantastic**: Plans architecture, stack, and tradeoffs before building.
- **research-engineer**: Researches official docs, advisories, and release notes before dependency or upgrade decisions.
- **ui-designer**: Decides how things look: layout, type, color, spacing.
- **ux-engineer**: Decides how things behave: flows, accessibility, and loading/error/empty states.
- **frontend-engineer**: Builds the UI (components, styling, client logic).
- **backend-engineer**: Builds server code: APIs, databases, auth, jobs.
- **vision**: Owns the AI parts: prompts, agent loops, tools, evals, model choice, cost.
- **devops-engineer**: Handles build config, CI/CD, deploys, env vars, and hosting.
- **docs-writer**: Writes READMEs, API docs, and changelogs.
- **batman**: Read-only code reviewer for bugs, security, and complexity.
- **black-widow**: Read-only security reviewer (prompt injection, OWASP, secrets).
- **batgirl**: Writes and runs tests, and fixes tests it owns.
- **the-question**: Finds the root cause of bugs and errors.

### Leads
- **jest**: Main "boss" agent. Uses the second-brain wiki, dispatches specialists, and requires a full-report preview before any wiki write.
- **wong**: The only writer of the wiki. Drafts in preview mode and saves only in write mode after approval.

### Axel (Pursuit coaching crew)
- **oracle**: Lead. Reads the coach page, routes work, and checks in at set gates.
- **oracle-test**: Test version of Oracle, using `/axel-test` and the test hooks.
- **watcher** (Uatu): Writes lesson notes in lesson order, ending with a Terminology section.
- **robin**: Drafts coach-question answers in KJ style. Saves drafts only and never sends.
- **professor-x**: Explains concepts, errors, or code in plain language with an everyday analogy.

### Other
- **morning-brief-agent**: Read-only morning briefing from Gmail, Calendar, and Slack.
- **claude**, **general-purpose**, **Explore**, **Plan**: Built-in catch-all, search, and planning agents.
- **claude-code-guide**: Answers questions about Claude Code, the Agent SDK, and the API.
- **statusline-setup**: Configures the status line.

### Plugin agents
- **brand-voice:** content-generation, conversation-analysis, discover-brand, document-analysis, quality-assurance.
- **cockroachdb:** dba, developer, operator.
- **honeycomb:** investigator, instrumentation-advisor.
- **nimble:** analyst, researcher.
- **searchfit-seo:** competitor-analyzer, content-strategist, seo-auditor.
- **product-tracking-skills:tracking-watchdog**: Checks that the tracking plan covers code changes.
- **zapier:Zapier MCP Specialist**: Runs Zapier actions safely.

## 2. Current guardrails

Defined in `~/.claude/settings.json`, `~/.claude/settings.local.json`, and the memory rules.

### Blocked outright (deny rules)
- **Personal notes vault:** no reading, editing, or writing anything under the user's personal notes vault (path withheld).
- **Force pushes:** `git push --force`, `-f`, and `+refspec`, including the `git -C ... push` forms.
- **Hook bypass:** `git push --no-verify` and `git commit --no-verify`.
- **Repo deletion:** `gh repo delete`.

### Hooks (scripts that run before a tool call)
- **Agent/Task calls:** run `web-dev-team/hooks/pretooluse-gate.sh` and `edward/tools/guard-librarian-write.sh` (guards wiki writes).
- **Bash, file, and MCP tools:** run `edward/tools/guard-vault.sh`, which backs up the notes-vault deny rule.
- **Browser clicks and batches:** run `axel/hooks/guard-coach-send-test.sh`, the send-guard on coach messages.
- **Session start:** runs `axel/hooks/session-start-handoff-test.sh`.

### Allowed without asking
- Two read-only `ssh` commands to a sandbox host.
- In `settings.local.json`: `git rm`, `git commit -m`, `git push *`, `npm install *`, a few version checks, and `mkdir -p ~/Projects`.
- `/tmp` and `/private/tmp` as extra working directories.

### Sandbox
- Enabled. Commands run in macOS Seatbelt with writes limited to the working directory and temp folders.
- Hidden from commands: `~/.ssh`, `~/.aws`, gcloud, Azure, Okta, Vault, Terraform, GnuPG, and Claude sign-in tokens.

### Auto mode
- Sensitive remote targets are anything named `prod` or `production`.
- `.env` files in sibling projects are treated as sensitive and out of scope.
- Public paste or gist services are treated as outside the trust boundary.

### Standing rules (memory)
- Ask before every step, and explain in plain language.
- Never push to a repo that isn't the user's own for a given project.
- Never use the Figma MCP. Only hand-exported files.
- Nothing is written to the wiki until the full report is previewed and approved.

### Gaps
- `git push *` is allowed, so only force-style pushes are denied. A normal push to any remote won't prompt.
- The sandbox hides credential files, but no rule covers `.env` files in projects. Only the auto-mode text treats them as sensitive.
- Two hooks point at `-test` scripts (`guard-coach-send-test.sh` and `session-start-handoff-test.sh`), which may be test versions rather than the final guards.
