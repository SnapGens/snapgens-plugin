# Example: the quote expired before submit

> Illustrative transcript (made up for this guide, not a real session). Values in angle brackets come from live tool output at run time.

Earlier the assistant called `prepare_generation` and gave the user the quote (`max_credits: <max_credits A>`) and
`approval_url: <approval_url A>`. The user comes back much later.

**User:** OK, go ahead.

**Assistant** calls `submit_generation` with `quote_id: <quote_id A>`, its `idempotency_key` and
`max_credits: <max_credits A>`.

Result (`isError: true`):

```text
code: QUOTE_EXPIRED
message: This quote has expired.
retryable: false
next_action: <next_action from the server>
trace_id: <trace_id>
```

The assistant does **not** submit anything else. It prepares the same request again.

**Assistant** calls `prepare_generation` with the same `model_id`, `capability`, `prompt`, `parameters`, `references`
and `output_count` as before.

Result: `quote_id: <quote_id B>`, `max_credits: <max_credits B>`, `expires_at: <expires_at B>`,
`approval_url: <approval_url B>`, `auto_approval: "not_eligible"`.

**Assistant:**

> The earlier quote expired, so nothing was started or charged. I prepared the same request again:
> - Up to **<max_credits B> credits** (the price can differ from the earlier quote)
> - Valid until <expires_at B>
>
> Please approve the new quote here: <approval_url B>
> I'll start the job once you tell me it is approved.

**User:** Approved.

**Assistant** calls `submit_generation` once with `quote_id: <quote_id B>`, a key chosen for quote B, and
`max_credits: <max_credits B>`, then continues as in [create-image](create-image.md).

What the assistant must not do here:
- submit quote B before the user approved it;
- reuse quote A's price when describing quote B;
- change `max_credits` to make a submit pass.
