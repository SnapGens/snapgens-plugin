# Image brief

## Checklist (ask only what is missing and matters)

- **Subject:** what is in the picture, and what must stay exact (a product label, a logo, a character's look).
- **Style:** photo, illustration, 3D, flat, a named look. A `style` reference image is often clearer than words.
- **Composition:** framing, viewpoint, background, where empty space should be (for text added later).
- **Format:** aspect ratio or size, chosen from the values the model's `parameter_schema` allows.
- **Text in the image:** exact wording, if any. Models can misspell text; say so when it matters.
- **Count:** one image unless the user asks for more.

## Writing the prompt

- One clear sentence for the subject, then style, then composition and light. Concrete words beat adjectives.
- Describe what you want, not what you do not want, unless the model's schema has a negative prompt parameter.
- For `image.edit`, describe the change ("replace the background with a plain studio wall"), and what must stay the
  same.
- Pass the user's own wording through when they gave a detailed prompt; do not rewrite it without telling them.

## Choosing between generate and edit

| Situation | Use |
|---|---|
| Nothing to keep; new picture | `image.generate` |
| "Same photo but ..." / "keep my product, change the scene" | `image.edit` with `edit_target` |
| "Make it bigger / sharper" | `image.upscale` |
| "Transparent background" / "cut it out" | `image.remove_background` |

## Limits to tell the user about

- Exact logos, fonts and small text are not guaranteed by any model.
- Likeness of real people: do not try to depict a real, identifiable private person from a description, and follow the
  model's and SnapGens' terms. If unsure, ask the user.
- Images the user gives: pass them as references; SnapGens handles input checks and will tell you if anything else is
  needed. For a consistent made-up character, create it from text first and reuse that image.
