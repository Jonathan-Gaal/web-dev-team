---
name: project-guide
description: Write or refresh docs/<project>-guide.md, one short doc that lets the user understand how a project works and test it by hand. Holds a plain-words overview, one Mermaid diagram of the parts and data flow, how to run it, and a try-it-yourself checklist. Docs writer runs it when a project's first build works and after big changes, or when the user asks how something works.
---

# Project guide

One reader: the user, who directs the build but didn't write the code. After reading it they can explain how the product works, find where each part lives, and test it themselves. Plain words, short sentences, real file paths.

## When

- The first build works end to end.
- After a change that adds or moves a part, a route, a table or a user flow.
- When the user asks how something works.

Refresh in place. Don't append. Git keeps the history.

## Ground rules

- Document only what exists. Read the code, not the plan. Planned work goes under "Not built yet".
- Every part names the file or folder it lives in.
- A part has the same name in the diagram, the text and the checklist.
- Record the commit the guide was checked against.
- Committing it or keeping it local (add `docs/<project>-guide.md` to `.git/info/exclude`) is the user's call.

## Outline

```markdown
# <Project> guide

<One sentence: what it does and for whom.>

Reflects: `<short hash>`, <YYYY-MM-DD>

## How it works
<One paragraph. Then walk the main user action from click to database and back, naming each file it passes through.>

## Parts
<Mermaid flowchart LR: browser screens, API routes, services, database tables, outside APIs.
Group with subgraphs by where they run (Browser, Server, Database, External).
Label nodes with paths. Arrows say what's sent. About 25 nodes max; split by area if bigger.>

## Run it
<Exact commands to start it locally, the URL, and the env vars it needs (names only, never values).>

## Try it yourself
- [ ] **<What you're checking>.** <Steps.> → Expect: <exact visible result>.

## Not built yet
<Honest gaps.>
```

## The checklist

Each item has steps and an exact expected result, so pass or fail is clear. Cover, in order:

1. **Main flows:** one item per feature in the brief's definition of done.
2. **Edge cases:** empty state, bad input, double submit, going back mid-flow.
3. **Access:** signed-out access, another user's data, no secrets in the browser or logs (where there's auth or user data).
4. **What tests don't cover:** anything the Test engineer flagged as manual only.

Take items from the brief and specs, not from imagination.

## Keep it light

This is one doc, not a folder. If it passes about 200 lines, cut detail before adding files. If the user asks for more (a glossary, a deploy runbook), add `docs/<project>-<name>.md` and link it from the guide.
