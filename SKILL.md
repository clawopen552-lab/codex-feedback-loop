---
name: codex-feedback-loop
description: Run a timed Codex improvement loop with automatic re-review and re-dispatch. Use when the user wants "1 hour of feedback loop", "keep iterating with Codex", "review every 5 minutes", or any Codex workflow where duration, review cadence, and evaluation criteria should be variables. Best for product polish, code quality passes, UX iteration, and repeated critique/rework cycles.
---

# Codex Feedback Loop

Run a bounded iteration loop where Codex works, the agent reviews the result, and Codex gets another round of feedback until the time window ends or the work is judged strong enough.

## What this skill depends on

Use this together with `codex-dispatch-monitor`.

That skill handles:
- Codex CLI installation/readiness
- background job launch
- job status checking

This skill adds:
- timed loop orchestration
- configurable review cadence
- configurable criteria
- automatic feedback re-dispatch
- final summary

## Inputs to decide up front

Before starting the loop, resolve these variables:

- `repo_path`
- `duration_minutes` (for example: 60, 120)
- `review_interval_minutes` (for example: 5)
- `criteria` (short list, high-signal)
- `initial_prompt_path` or initial prompt text
- whether screenshots / Playwright are expected
- whether Codex should use sub-agents if available
- target channel id for announcements when needed

Read `references/templates.md` and substitute placeholders consistently.

## Workflow

1. Launch the initial Codex job with `codex-dispatch-monitor`.
2. Write a campaign JSON file under the repo, for example:
   - `<repo>/.codex-dispatch/campaign-<name>.json`
3. Add a recurring cron job that runs every `review_interval_minutes`.
4. Add a one-shot final-summary cron job for `duration_minutes` after start.
5. On each review tick:
   - if Codex is still running, do nothing
   - if Codex finished and more work is needed, create a new concrete feedback prompt and launch the next Codex job
   - update the campaign JSON with the new job root and increment `iteration`
   - report the feedback themes and reasoning to the user
   - if the output is already good enough, announce that explicitly and stop re-dispatching
6. On final-summary tick:
   - stop the recurring review cron
   - summarize the state of the loop

## Review criteria design

Keep criteria compact. Good examples:
- YC product quality
- design
- ux
- onboarding clarity
- performance
- responsive mobile design
- spatial interaction usefulness

Avoid giant checklists. The loop works best when the review axis is obvious.

## Feedback-writing rule

When creating the next Codex prompt:
- state the biggest remaining weaknesses first
- explain why they matter
- keep the requested changes bounded and high-leverage
- remind Codex to validate with build/typecheck/screenshots when appropriate
- explicitly request sub-agents if the user wants that behavior

## Recommended files

- prompts:
  - `<repo>/.codex-dispatch/prompts/<timestamp>-<label>.txt`
- campaign state:
  - `<repo>/.codex-dispatch/campaign-<name>.json`

## Cron pattern

Use isolated `agentTurn` jobs with announce delivery to the current channel.

- recurring review job:
  - schedule kind `every`
  - interval = `review_interval_minutes * 60_000`
- final summary job:
  - schedule kind `at`
  - run at now + `duration_minutes`

Use the templates in `references/templates.md` rather than improvising the cron prompts each time.

## Reporting style

When reporting a new feedback round to the user, include:
- that you reviewed the latest output
- the exact feedback themes sent to Codex
- why those issues still matter
- whether screenshots were actually produced

When reporting the final summary, include:
- total iterations
- latest job status
- repo path
- strongest improvements
- remaining gaps

## Guardrails

- If a loop is no longer wanted, disable both cron jobs immediately.
- Do not claim screenshots exist unless files were actually created.
- Do not keep re-dispatching once the output is good enough or the time window ended.
- Prefer `danger-full-access` only when the user approved real-environment execution; otherwise lower the sandbox level.
