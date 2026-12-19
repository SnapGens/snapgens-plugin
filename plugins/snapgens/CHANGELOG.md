# Changelog

The SnapGens plugin follows semantic versioning.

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
