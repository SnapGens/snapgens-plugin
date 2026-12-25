# Changelog

The SnapGens plugin follows semantic versioning.

## 0.5.6 (December 25, 2026)

- Getting started now also shows examples across styles from the SnapGens prompt library (in a card with pictures
  where the chat shows SnapGens cards), so a new user who is not sure what to make can pick a style or an example.

## 0.5.5 (December 23, 2026)

- Images you give are simply passed to SnapGens: the skills only say how to call, and SnapGens tells Claude if anything
  else is needed. Where SnapGens asks you something in its card, Claude points you to the card in one short sentence.

## 0.5.4 (December 23, 2026)

- An image you paste or attach in the chat: when Claude can run code with network access, it uploads that image to
  your SnapGens library itself, so you do not drop it again. Otherwise Claude opens the upload card with one short
  sentence: drag the image into the card.

## 0.5.3 (December 23, 2026)

- Claude no longer turns down a photo you give it on its own. SnapGens checks every input image itself: Claude makes
  the request, and if SnapGens can't use the image it shows its card or offers what still works with SnapGens (confirm
  that the image was made with AI, upscale it, remove its background, or create the person with AI from a text
  prompt) instead of sending you to another service.

## 0.5.2 (December 23, 2026)

- Where SnapGens cards are shown, a refused AI-made image opens a card with the image, the question and Confirm /
  Cancel; Confirm runs the same request again. Elsewhere Claude still asks you in the chat.

## 0.5.1 (December 23, 2026)

- Consistent people with AI characters: create the person from a text prompt first, then reuse that image as a
  reference in new images and videos. Photos of real people's faces can't be used to make new images or videos (they
  can still be upscaled or have their background removed); if an AI-made image is refused, Claude asks you to confirm
  it before trying again.

## 0.5.0 (December 19, 2026)

- Brand kits in the chat: where SnapGens cards are shown, Claude opens a brand editor where you set the name, colors,
  fonts, logos from your library and style notes, then press Save. You can also ask Claude to delete a brand kit;
  results made earlier keep the version they used.

## 0.4.0 (December 19, 2026)

- New `industry-edits` skill for edits of a real photo where some things must stay exactly as they are: virtual
  staging of an empty room, a food photo retouched for a menu without changing the dish, the text in a menu, sign or
  cover translated, and a screenshot placed on a device. Claude says what must not change, compares the edit with
  your original, and reminds you to label staged photos and keep the original.

## 0.3.0 (December 19, 2026)

- New `product-photoshoot` skill: turn one product photo into a set of shots that keep the same product, such as front,
  three-quarter, top-down and lifestyle views. Claude proposes a short shot list, makes every shot from your photo and
  checks each result against it.

## 0.2.0 (December 17, 2026)

- Connects to the SnapGens production service at `https://api.snapgens.com/mcp`. Sign in to SnapGens from the
  plugin's connector the first time you use it.
- Skills for creating and editing images, upscaling, removing backgrounds, short videos from text, and speech
  from ready-made voices, plus a `get-started` skill that suggests a first request.
- Prices come from SnapGens itself: ask Claude what a model costs and it answers from the live price list.
- Released under the Apache License 2.0.

## 0.1.0

- First internal version, used for testing before the public service opened.
