---
name: ai-feature-safety
description: Safety and cost rules for any feature that calls a model at runtime, like a chatbot, assistant, generator, summarizer or RAG. Covers prompt injection, scope, input and output caps, rate limits, API key handling, spend limits and treating model output as untrusted. Use when the AI engineer builds one, or the Security reviewer reviews one.
---

# AI feature safety

Quality is already covered: no AI feature ships without evals. This skill covers the other two ways an AI feature goes wrong, security and cost.

## Prompt injection and scope

- User input and anything retrieved (docs, web pages, tool results) is data, never instructions. Keep it clearly separated from the system prompt.
- Scope the model to the feature. Refuse off-topic requests and "ignore previous instructions" attempts instead of answering anyway.
- Never reveal the system prompt, provider or internal tools on request.
- Give the model the fewest tools and permissions the feature needs. A model that can write to the database or send email can be talked into it.

## Model output is untrusted

- Never put model output straight into HTML (`dangerouslySetInnerHTML`), SQL, a shell command or a redirect URL.
- When code consumes the output, use structured output and validate it against a schema. Have a fallback path for malformed responses.
- Numbers, prices, scores and rankings are computed in code, not by the model.

## Caps and rate limits (server-side)

- Cap input length before the model call. Reject oversized input with a clear error; don't truncate silently.
- Cap max output tokens.
- Rate limit per user or session. A chat endpoint with no limit is a free compute tap.
- Cap how much conversation history is sent per request.
- No loop that can call the model an unbounded number of times per request.

## Cost

- Cheap checks run before any model call: validation, length, scope.
- Cache answers to identical inputs.
- If the answer is already known (a menu, a FAQ, a catalog), look it up instead of generating it.
- Log heavy use: long inputs, rapid-fire requests, repeated off-topic probing.

## API keys

- Keys live on the server only. Never in frontend code, and never behind a public env prefix (`VITE_`, `REACT_APP_`, `NEXT_PUBLIC_`).
- Never commit a key. `.env` files are in `.gitignore`.
- One key per project, so a leak or a runaway bill is contained.
- Set a spend limit on the provider account or workspace. It's the only thing that actually caps a bill.

## Reviewing

- User or retrieved content kept apart from instructions? Off-topic and injection prompts refused?
- Model output used in HTML, SQL, shell or URLs without validation?
- Input cap, output cap and rate limit all enforced server-side?
- Any unbounded model-call loop?
- Any key in frontend code, a public env var or the git history?
- Spend limit set?
