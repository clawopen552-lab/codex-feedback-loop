# Templates

Use these placeholders when creating a loop:

- `{{REPO_PATH}}`
- `{{DURATION_MINUTES}}`
- `{{REVIEW_INTERVAL_MINUTES}}`
- `{{CAMPAIGN_FILE}}`
- `{{CURRENT_JOB_ROOT}}`
- `{{CRITERIA_BULLETS}}`
- `{{INITIAL_PROMPT_PATH}}`
- `{{LABEL_PREFIX}}`
- `{{CHANNEL_ID}}`

## Campaign JSON shape

```json
{
  "repo_path": "{{REPO_PATH}}",
  "campaign_name": "{{LABEL_PREFIX}}",
  "started_at": "<ISO-8601 UTC>",
  "end_at": "<ISO-8601 UTC>",
  "current_job_root": "{{CURRENT_JOB_ROOT}}",
  "iteration": 1,
  "criteria": ["..."],
  "report_every_feedback": true,
  "request_screenshot_if_possible": true,
  "codex_subagents_required": true,
  "playwright_expected": true
}
```

## Review-loop cron message template

```text
Run the active Codex feedback loop.

Campaign state file:
{{CAMPAIGN_FILE}}

Process:
1. Read the campaign state JSON.
2. Check the current job with:
python3 /Users/openclaw/.openclaw/workspace/skills/codex-dispatch-monitor/scripts/check_codex_job.py '<current_job_root>'
3. If current time is after campaign end, reply exactly: NO_UPDATE.
4. If the job is still running, reply exactly: NO_UPDATE.
5. If the job completed:
   - inspect the Codex summary and current repo state
   - judge the result against:
{{CRITERIA_BULLETS}}
   - if more work is needed:
     a. write a new prompt file under .codex-dispatch/prompts with concrete feedback and reasons
     b. explicitly instruct Codex to use sub-agents if available
     c. explicitly instruct Codex to validate with build/typecheck/screenshots when appropriate
     d. launch the new job with /Users/openclaw/.openclaw/workspace/skills/codex-dispatch-monitor/scripts/start_codex_job.sh using danger-full-access unless the user requested otherwise
     e. update the campaign JSON with the new current_job_root and increment iteration
     f. announce in Japanese what feedback you sent and why
   - if no more work is needed:
     announce in Japanese that the loop currently judges the product strong enough and summarize why
6. If the current job failed, announce a concise Japanese failure report with likely blocker.

If screenshots were produced, mention that in the report. Do not claim screenshots unless they exist.
```

## Final-summary cron message template

```text
End the active Codex feedback loop.

Campaign state file:
{{CAMPAIGN_FILE}}
Review loop cron job id:
{{REVIEW_CRON_JOB_ID}}

Tasks:
1. Read the campaign state file.
2. Check the current Codex job with the checker script.
3. Disable or remove cron job {{REVIEW_CRON_JOB_ID}}.
4. Announce a concise Japanese summary including:
   - iteration count
   - whether the latest job completed, failed, or is still running
   - repo path
   - what improved most
   - whether screenshots were produced
   - whether the product seems stronger now
   - remaining gaps
Do not reply NO_UPDATE.
```
