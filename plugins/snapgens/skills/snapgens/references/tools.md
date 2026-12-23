# SnapGens tools

The server's own tool descriptions and input schemas are authoritative. This page only says when to use each tool.
"Free" means the call itself never spends credits.

## Discover

| Tool | Cost | Use it to |
|---|---|---|
| `list_capabilities` | free | See which capabilities can be requested (for example `image.edit`, `video.animate`), their reference roles, and whether a prompt or a voice is required. |
| `list_models` | free | List enabled models, filtered by capability. The capability's default model comes first with `default` true: use it, at its default parameters, unless the user names a model, a quality or a resolution. A `legacy` model still works; prefer an `active` one unless the user asks. `pricing_mode` `"metered"`: billed by actual usage up to the quoted maximum. |
| `get_model_params` | free | Read one model's `parameter_schema` and `limits` before building a request. |
| `list_voices` | free | List catalog voices for speech, optionally only those usable with a `model_id`. |

## Generate (the money path)

| Tool | Cost | Use it to |
|---|---|---|
| `generate_image` | **paid** when it starts | The default way to create or edit an image in one call: `prompt`, optional `references` (the image to edit as `edit_target`), `model_id`, `parameters`, `output_count`, `take`. Returns the job when the run started, or the quote when it needs the user's approval. |
| `generate_video` | **paid** when it starts | The same for a video (`first_frame` to animate an image). Video waits for the user's Generate unless they chose Auto. |
| `generate_speech` | **paid** when it starts | The same for speech: `text`, optional `voice`. |
| `upscale_image` | **paid** when it starts | One call: upscale one library image (`asset_id`, no prompt) with the default model. Runs at once when the user's settings allow it. |
| `remove_background` | **paid** when it starts | One call: cut out the subject of one library image (`asset_id`, no prompt) on a transparent background. |
| `prepare_generation` | free | Create a quote: returns `quote_id`, `max_credits`, `pricing_mode`, `usd_equivalent`, `expires_at`, `approval_url`, `auto_approval`. Nothing is generated or charged. `pricing_mode` `"metered"`: `max_credits` is a maximum; the user is charged by actual usage. |
| `submit_generation` | **paid** (holds up to `max_credits`) | Start the job for a quote the user approved on the web, or one their own auto-approval policy covers. Input: `quote_id`, `idempotency_key`, `max_credits` (exactly the quote's value). |
| `check_job` | free | Read job `state`, `billing_state`, `held_credits`, `charged_credits`, `asset_ids`, `error`, and `retry_after_seconds` when present (optional). Metered jobs also carry `pricing_mode` and `reserved_credits` (the approved maximum); `charged_credits` is the final cost once captured. To check several jobs at once (for example a batch), pass `job_ids` instead of `job_id`: one entry per job, in order; an id that cannot be read gets `lookup_error`. |
| `cancel_job` | free request | Ask to stop a job, only when the user asks. Best effort: credits are released or charged by the provider's final outcome, not by the request. |
| `list_jobs` | free | Find earlier jobs (for example after the user comes back to a new chat), optionally filtered by state. |

## Library

| Tool | Cost | Use it to |
|---|---|---|
| `search_assets` | free | Find assets by text (name or tags), kind or exact tag (favorites: "favorite"). Use it to get the `asset_id` of a file the user mentions. |
| `show_media` | free | Only in chats that show SnapGens cards. Shows the user's library as a gallery card in the chat: filters (images, videos, audio, favorites), search, full screen, download, favorite, rename and share. Use it whenever the user wants to see their files; do not list links. |
| `get_asset` | free | Asset detail with provenance and short-lived preview and download URLs. Call again when a URL has expired. |
| `update_asset` | free | Rename or retag an asset. `tags` replaces the whole list (keep the current tags); `[]` clears it. Favorites carry the tag "favorite". |
| `delete_asset` | free | Delete one file, only when the user explicitly asks: resolve the exact `asset_id` first (`search_assets`) and name the file back. It cannot be undone; its share and download links stop working. A file still being made, or an input of a running job, can be deleted only after that job finishes. A repeat answers `already_deleted`. |
| `upload_media` | free | Only in chats that show SnapGens cards (Claude on the web and desktop). Shows an upload card in the chat: the user drops or chooses images and each goes straight into their library; the card reports each new `asset_id`. Use it when the user wants to use their own file and you cannot upload it yourself (an image attached or pasted in the chat goes in with `get_upload_url` when you can run code with network access). |
| `create_upload_link` | free | Get a web upload page for one file. The user opens it and picks the file. It returns only `upload_session_id`, `upload_url`, `expires_at`, not the asset ID: afterwards find the new asset with `search_assets` (newest, matching kind), confirm it with the user, and check `get_asset` shows `ready`. |

## Brands

| Tool | Cost | Use it to |
|---|---|---|
| `list_brands` | free | List brand kits. |
| `get_brand` | free | Read one brand kit (latest version). |
| `create_brand` | free | Create a brand kit. |
| `update_brand` | free | Replace a brand kit's data with a new version. Earlier quotes keep the version they used. Deleting a brand is only possible on the web. |

## Account

| Tool | Cost | Use it to |
|---|---|---|
| `manage_account` | free | Only in chats that show SnapGens cards (Claude on the web and desktop). Shows the user's account card: email, balance, held and owed credits, recent runs with their credits, and Buy credits (the user picks a pack in the card and pays in the browser). Prefer it whenever the user asks about their balance, spending or buying credits; pass tab "activity" for spending history. |
| `get_account` | free | Read available, held and owed credits and whether paid submission is enabled. |
| `submit_feedback` | free | Send one report to the SnapGens team when the user asks or agrees: `category` (`bug`, `generation_quality`, `missing_feature`, `confusing`, `praise`, `other`), `source` (`user` or `agent`), `message`, optional `attempted_task` and `tool_name`. No passwords, keys, payment or personal data. Not a refund request; promise no reply. |
| `get_checkout_link` | free | Get a checkout URL for a credit pack the user chose. The user pays in the browser. Pack IDs come from the tool's input schema; do not invent, recommend or price packs (the checkout page shows the price). |

## Not available, on purpose

- There is **no tool to approve or reject a quote.** Approval happens only on the web page at `approval_url`.
- There is no tool to read or change the user's auto-approval policy.
- There is no tool to delete a brand. Deleting is done on the web.
