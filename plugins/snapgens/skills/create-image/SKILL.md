---
name: create-image
description: Use when the user asks SnapGens to create a new image, edit or restyle an existing image, upscale an image or remove its background. Turns the request into a brief, picks capability, model and reference roles from the server, and follows the SnapGens quote and web approval workflow.
---

# Create or edit an image

Follow the money and consent rules and the canonical workflow in the `snapgens` skill. This skill adds what is
specific to images. Brief checklist and examples: [image brief](references/image-brief.md).

## 1. Choose the capability

Confirm with `list_capabilities`; B1 image capabilities are:

| User intent | Capability | Required reference |
|---|---|---|
| A new image from a description | `image.generate` | none (optional role-tagged references) |
| Change an existing image but keep it recognisable | `image.edit` | one `edit_target` |
| Make an existing image larger or sharper | `image.upscale` | one `edit_target`, no prompt |
| Cut out the subject | `image.remove_background` | one `edit_target`, no prompt |

**Edit first.** When the user wants to keep an asset they already have (their product photo, a character, an earlier
output) and change something about it, use `image.edit` with that asset as `edit_target`, not a fresh
`image.generate`. Use `identity_source`, `style` or `mask` only if the capability and the model accept them.

**Combine images.** To put things from several of the user's images into one new image (the bottle from one photo
next to the glass from another), call `generate_image` without `edit_target` and pass each image as `subject`,
`product`, `location`, `prop` or `style`; the server picks a model that takes them, and it runs like a single edit.
`character` and `identity_source` keep the same character's look across results and always wait for the user's
approval.

**Images the user gives.** Pass the user's images as references; SnapGens handles input checks and will tell you if
anything else is needed. When a result names a next step, do just that step.

**The same made-up character in several images.** When the user wants a consistent character and has no image of it
yet, create it first with `generate_image` from a text prompt, then pass that result as a `subject` reference (or as
`edit_target`) for the next images and for `generate_video`.

## 2. Write the brief

Ask only what changes the result or the cost: subject, style, composition and framing, aspect ratio, any text that
must appear in the image, and how many images. Default to one output (`output_count` = 1) unless the user asks for
more; more outputs cost more. Do not add variations the user did not ask for.

## 3. References

- Each reference is `{asset_id, role}`. Roles for `image.generate`: `subject`, `character`, `product`, `style`,
  `location`, `prop`. The capability and the model decide which roles and how many are accepted; check
  `list_capabilities` and `get_model_params` limits.
- Find assets with `search_assets`; confirm the right one with the user if more than one could match.
- If the user attached or pasted the image in the chat and you can run code with network access, upload it yourself:
  `get_upload_url` (exact `size_bytes`), PUT the file bytes to `put_url` with its header, then `confirm_upload`.
- Otherwise, or if that PUT fails (no network), call `upload_media` where it is listed (an upload card right in the chat;
  it reports the new `asset_id`) and say only one sentence, such as "Drag the image into this card." — no longer
  explanation. Where `upload_media` is not listed, use `create_upload_link` and ask the user to open the link and
  choose the file.
  Without an `asset_id`: when the user says it is done, find it with `search_assets` (newest, kind
  image), confirm it with the user, and continue only when `get_asset` shows state `ready`. Never guess IDs.

## 4. Model and parameters

Only when the user names a model, a quality or a resolution (or for the quote-first path): call `list_models` with the
capability. Use the model marked `default` (listed first) unless the user names a model, a
quality or a resolution; then pick the model that matches what they asked for. Do not upgrade on your own: no pricier
model and no higher resolution than the default unless the user asks. Then call `get_model_params`. Build `parameters` only from its `parameter_schema` (for example aspect ratio or size values
it lists). Leave resolution, quality and size out unless the user asked for them, so the model's defaults apply. Do not
invent parameter names or values. If the user has a brand kit, you may pass `brand_id` (and
`brand_version`); see the `brand-assets` skill for what a brand can and cannot guarantee.

## 5. Create, or quote first

New images and edits: call `generate_image` with the `prompt` and the `references` (the image to edit as
`edit_target`, first). Leave `model_id` and `parameters` out unless the user asked for them (sections 4 and 2 then
apply). It starts the run when the user's settings allow it and returns the job, or returns the quote to approve;
follow the one-call workflow in the `snapgens` skill. Put the `job_id` in your reply.

Upscaling or background removal: call `upscale_image` or `remove_background` with the image's `asset_id` (no prompt);
they run like `generate_image`. A user who only asks the price: call `estimate_generation` (no quote, no card). A user
who wants a priced quote to approve first: call `prepare_generation`, present `max_credits`,
model, settings and the `approval_url`, then follow the approval and job steps in the `snapgens` skill exactly.

## 6. Delivery

Use `get_asset` for each output. Show the image inline only if your host can display it; otherwise give the link.
Describe the result only if you can actually see it. A follow-up change is a new request: prefer `image.edit` on the
output the user liked, and quote it again.
