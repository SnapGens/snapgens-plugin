# Example: create an image with a priced quote first (web approval)

> Illustrative transcript (made up for this guide, not a real session). Values in angle brackets come from live tool output at run time;
> nothing here is a real price, ID or URL.
>
> By default the agent creates an image with one `generate_image` call. This transcript shows the quote-first path,
> used when the user asks to see and approve the price before anything runs.

**User:** Make me a square paper-cut illustration of a mountain landscape at sunrise.

**Assistant** (calls `list_capabilities`, then `list_models` with `capability: "image.generate"`, then
`get_model_params` for the chosen model):

> I'll use `<model display_name>` for this, a square format, one image.

**Assistant** calls `prepare_generation`:

```text
{
  "model_id": "<model_id from list_models>",
  "capability": "image.generate",
  "prompt": "A paper-cut mountain landscape at sunrise, layered paper, soft warm light",
  "parameters": { "<aspect ratio parameter from get_model_params>": "<square value from the schema>" },
  "references": [],
  "output_count": 1
}
```

Result (`structuredContent`, shortened): `quote_id: <quote_id>`, `max_credits: <max_credits>`,
`expires_at: <expires_at>`, `approval_url: <approval_url>`, `auto_approval: "not_eligible"`.

**Assistant:**

> Here is the quote before anything is charged:
> - Model: `<model display_name>`, square, 1 image
> - Up to **<max_credits> credits** (from the quote)
> - Valid until <expires_at>
>
> Please review and approve it here: <approval_url>
> Tell me when you have approved it and I will start the job.

**User:** Approved.

**Assistant** calls `submit_generation` once:

```text
{ "quote_id": "<quote_id>", "idempotency_key": "<one key chosen for this quote>", "max_credits": <max_credits of the quote, unchanged> }
```

Result: `job_id: <job_id>`, `state: "queued"`, `billing_state: "held"`, `retry_after_seconds: <n>` (optional; may be missing).

**Assistant:**

> Started. Job ID: `<job_id>`. I'll check on it.

**Assistant** waits at least `retry_after_seconds` if present (if it is missing, it checks at most once more this turn), then calls `check_job` with `job_id: <job_id>`.

Result: `state: "succeeded"`, `billing_state: "captured"`, `charged_credits: <charged_credits>`,
`asset_ids: [<asset_id>]`.

**Assistant** calls `get_asset` with `asset_id: <asset_id>`.

**Assistant:**

> Done (job `<job_id>`, charged <charged_credits> credits). Your image: <detail_url>
> If you want changes, I can edit this image; that will be a new quote.

Notes:
- If the host cannot display images, the assistant gives the link and does not describe what the image shows.
- If `auto_approval` had been `eligible` and the user had asked to create the image now (not just for a price), the
  assistant would still show the price first, and could then submit without waiting. If that submit returned `QUOTE_NOT_APPROVED`, it would give the `approval_url` and wait.
