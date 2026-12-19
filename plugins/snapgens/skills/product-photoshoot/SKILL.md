---
name: product-photoshoot
description: Use when the user wants a set of product photos that keep the same product in every shot, for example several angles of one product, a packshot plus lifestyle scenes, or an ecommerce or launch set made from one product photo. Plans a short shot list, makes every shot from the same product photo so the product stays the same, and checks each image against the original.
---

# Product photoshoot

Follow the money and consent rules and the one-call workflow in the `snapgens` skill. The `create-image` skill covers
references, uploads and delivery; this skill adds what is specific to a set of product shots.

A set is several runs that all start from the same product photo, not unrelated prompts. The product's shape,
proportions, label and logo, colors and materials are the locked anchors: every shot must keep them.

## 1. Prepare (ask only what is missing)

1. **The product photo.** It must be an asset in the user's library: find it with `search_assets`. If the user has it
   only on their device, call `upload_media` where it is listed (an upload card in the chat), otherwise
   `create_upload_link` (or `get_upload_url` for a file you can read yourself). Never guess IDs. If the user has no
   photo yet, first make one clean packshot with `generate_image` (plain background, the whole product visible, any
   label text quoted exactly), show it, and use it as the product photo once they are happy with it.
2. **The shot list.** Use the shots the user named. When they ask for "a set" or "several angles" without saying
   which, propose a short list in one message and ask them to confirm it, because every shot is a separate run with its
   own price. A common four-shot set: front, three-quarter (about forty-five degrees), top-down, and one lifestyle scene.
3. **The shared look.** One background and one lighting description for the whole set (for example a light grey
   seamless studio background with soft daylight from the left), and **one aspect ratio for every shot**: the one the
   user asks for, otherwise the product photo's own shape. A set with mixed shapes looks wrong in a shop grid, and the
   editing model may pick a different shape per shot when it is left to choose. If the user has a brand kit, read it
   with `get_brand` and pass its `brand_id`.
4. **Exact text.** Copy any text printed on the product word for word into every prompt, in quotes.

## 2. Make the shots

- **One `generate_image` call per shot**, each with the product photo as the reference with role `edit_target`.
  Do not make a shot without the product photo: a shot from text alone invents a different product.
- **The same prompt frame for every shot:** the locked product description (what it is, color, material, label text in
  quotes), then the shot (camera angle, distance, scene), then the shared background and lighting. Change only the
  shot part between calls. Add "keep the product exactly as in the reference: same shape, proportions, label, logo
  and colors".
- Use the default editing model unless the user named one. For the shared aspect ratio, find that model once with
  `list_models` (capability `image.edit`; the default is listed first) and read its `get_model_params`; when its
  `parameter_schema` has an aspect ratio, pass the same `model_id` and the same aspect ratio in every shot's
  `parameters` (a value it lists, closest to the product photo's shape when the user named none). Leave resolution and quality out unless the user asked for them. One output per shot; use `output_count` only
  when the user wants options for a shot.
- You may start the shots one after another without waiting for each to finish. Images run at once when the user's
  settings cover them; otherwise each one waits for the user's Generate, as the `snapgens` skill says.
- **Hero first only when asked.** If the user wants to approve one hero shot before the rest, make that shot first and
  wait. Then make the other shots with the product photo as `edit_target` and the approved hero as `style`, so the
  set shares its light and color.

## 3. Check every image

Compare each result with the product photo: silhouette and proportions, cap or handle, label and logo, label text,
colors, materials and reflections; also shadows, contact with the surface and whether the product is cut off. Only
judge what you can actually see (`load_image` where it is listed); otherwise ask the user to look. When a shot changed
the product, say which shot and what changed, and offer to make that shot again (a new run, so ask first; pass `take`
with a new value). Generation keeps the product close, not pixel-exact: say so when exact label text or exact colors
matter, and suggest fixing text in a design tool.

## 4. Deliver the set

- Tell the user the total credits used for the set (add up the results) and the credits left.
- Where `show_media` is listed, call it once so the set appears together in a gallery card; otherwise give each
  shot's library and download links as the `create-image` skill says.
- Offer to tag the shots with `update_asset` (the product name, the campaign, the shot type such as "front" or
  "top-down") so they are easy to find later. Tagging is free; do it when the user agrees.
- For a video of the product afterwards, the front shot or the clean packshot is usually the best first frame (load
  the `create-video` skill).
