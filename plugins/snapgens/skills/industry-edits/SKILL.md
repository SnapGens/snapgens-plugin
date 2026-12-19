---
name: industry-edits
description: Use when the user wants a business edit of a real photo where some things must stay exactly as they are - virtual staging of an empty room for a listing, retouching a food photo for a menu without changing the dish, translating the text in an image such as a menu, sign or cover, or placing a screenshot on a device in a mockup. Says what must not change, makes one edit of the user's photo, checks it against the original, and covers labels and keeping the original.
---

# Industry edits

Follow the money and consent rules and the one-call workflow in the `snapgens` skill. The `create-image` skill covers
references, uploads and delivery; this skill adds what is specific to edits of a real photo that will be shown to
buyers, guests or readers.

The user's photo is the source of truth. Each edit changes only what the user asked for; everything else must stay
as it is, and the user must be able to show the original next to the edit.

## 1. Pick the case and read its guide

| The user wants | Guide |
|---|---|
| Furniture in an empty room, or a room cleared of clutter, for a property listing | [real estate](references/real-estate.md) |
| A better-looking photo of a real dish for a menu, delivery app or social post | [food](references/food.md) |
| The words in an image (menu, sign, poster, cover, label) in another language | [text in images](references/text-in-images.md) |
| A screenshot shown on a phone or laptop in a real-looking scene | [mockups](references/mockups.md) |

## 2. Make the edit

1. Find the user's photo with `search_assets`; if it is not in the library, call `upload_media` where it is listed,
   otherwise `create_upload_link`. Never guess IDs.
2. Call `generate_image` once with the photo as the reference with role `edit_target` and a prompt in two parts:
   **change** (only what the user asked for) and **keep** (the guide's list of what must not change, plus anything
   the user named). Leave `model_id` and `parameters` out so the default editing model runs, unless the user asked for
   a model or a size.
3. One edit per request. If the result is not right, say what changed and offer one narrower edit; it is a new paid
   run, so ask first.

## 3. Check against the original

Compare the edit with the original, item by item, using the guide's checklist. Only judge what you can actually see
(`load_image` where it is listed); otherwise ask the user to compare them. Never call an edit faithful when you have
not compared it. Edits keep things close, not pixel-exact: say so when an exact detail matters.

## 4. Deliver with the original

Give the edit's library and download links as the `create-image` skill says, and remind the user to keep the original
(it stays in their library). Tell them the label or platform rule from the guide in one sentence. You do not publish
anything for the user, and you do not give legal advice: rules differ by country and platform, so the user checks
the rules of the place where they publish.
