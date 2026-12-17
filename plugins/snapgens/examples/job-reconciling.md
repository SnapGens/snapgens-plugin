# Example: the job is reconciling

> Illustrative transcript (made up for this guide, not a real session). Values in angle brackets come from live tool output at run time.

The user approved a video quote on the web. The assistant submitted it once.

**Assistant** calls `submit_generation` with `quote_id: <quote_id>`, `idempotency_key: <key for this quote>`,
`max_credits: <max_credits>`.

Result (a normal result, not an error):

```text
job_id: <job_id>
state: reconciling
billing_state: held
held_credits: <held_credits>
error.code: SUBMISSION_UNKNOWN
error.next_action: Check this job later with check_job. Do not submit the same request again.
retry_after_seconds: <n>   (optional; may be missing)
```

**Assistant:**

> The job was sent, but SnapGens could not yet confirm that the video provider received it. It is **not** failed and
> it will **not** be sent twice. Your credits stay held until there is a result.
> Job ID: `<job_id>`. I'll check it again in a moment; you can also ask me about this job later, even in a new chat.

**Assistant** waits at least `retry_after_seconds` if present (if it is missing, it checks at most once more this turn), then calls `check_job` with `job_id: <job_id>`.

Result: `state: running`, `billing_state: held`.

**Assistant:**

> It is running now. Video can take a while. I'll stop checking for now; ask me any time and I'll look it up.

Later, in a new chat:

**User:** Is my video done?

**Assistant** calls `list_jobs`, finds `<job_id>`, calls `check_job`: `state: succeeded`, `billing_state: captured`,
`charged_credits: <charged_credits>`, `asset_ids: [<asset_id>]`. Then `get_asset`.

**Assistant:**

> It's done (job `<job_id>`, charged <charged_credits> credits). Watch it here: <detail_url>
> I can't watch the video myself, so please check that it looks right.

If instead the job ends `failed`, the assistant reports `error` and `billing_state` from `check_job` and asks before
preparing a new quote.

What the assistant must not do here:
- call `submit_generation` again, whether with the same `idempotency_key` or another one;
- prepare the same request again "to be safe";
- tell the user the job failed, or that they were charged, before `check_job` says so.
