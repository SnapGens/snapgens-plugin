# Jobs, polling and delivery

## Job states

`check_job` returns `state` and `billing_state`.

| `state` | Meaning | Tell the user |
|---|---|---|
| `accepted`, `submitting`, `queued`, `running`, `finalizing` | In progress. | It is running; give the `job_id`. |
| `reconciling` | The provider may or may not have received the job (`error.code` is `SUBMISSION_UNKNOWN`). It is not failed and it is not sent again. | It is being checked; credits stay held until there is a result. Do not resubmit. |
| `cancel_requested` | A cancel was asked for. | The final outcome decides whether credits are charged or released. |
| `succeeded` | Done; `asset_ids` lists the outputs. | Deliver the outputs. |
| `failed` | No usable output; see `error`. | Report the error and the `billing_state`. |
| `canceled` | Stopped. | Report the `billing_state`. |

`billing_state`: `held` (credits reserved, not yet charged), `captured` (charged: see `charged_credits`), `released`
(returned), `none`. Report what the tool says; do not work out charges yourself.

## Polling

- Always put the `job_id` in your reply as soon as you have it.
- `retry_after_seconds` is optional and may be missing. When it is present, wait at least that long between
  `check_job` calls and stop after a few checks in one turn.
- When it is missing, check at most once more this turn, then tell the user the job is running and stop. Do not call
  `check_job` in a tight loop. Video can take much longer than images.
- If the user returns later or in a new chat, find the job with `list_jobs` (and the outputs with `search_assets`).
- Disconnecting or closing the chat does not stop a job. Only `cancel_job` asks for that, and only if the user wants
  it.

## Delivery

- A finished `check_job` lists each output in `output_links` (`detail_url` = library page, `download_url` = short
  download link); `load_image` carries only `detail_url`. Always give the user both, whatever tool you call next.
  `get_asset` gives the same links plus the preview URL.
- Preview and download URLs are short-lived. If one has expired, call `get_asset` again for a fresh one. Do not reuse
  old URLs from earlier in the chat.
- Show an image inline only if your host can display it. For video and audio, give a link; do not assume a Markdown
  embed will play.
- Describe an output only from what your host actually showed you. If you cannot see images, or cannot watch video or
  hear audio, say so and describe the request, not the result. Never say you watched a video or listened to audio
  when you could not.
- A change to the result (new prompt, new settings, another take) is a new request and a new quote.
