---
name: get-started
description: Use when the user is new to SnapGens, has just connected it, or asks how to start, what SnapGens can do or what to make first. Gives a short welcome, examples across styles from the SnapGens prompt library, and three concrete first projects (a product photo, a short video, a voiceover) with their typical prices from the server, and runs nothing until the user picks one.
---

# Get started with SnapGens

A short welcome, then the user picks what to make first. This costs nothing: nothing runs and nothing is charged
until the user picks a project and you start it with the matching skill.

## 1. Get the live facts (free)

The typical prices, the user's credits and whether they have made anything yet come from the server. If a
"Live facts" section follows this text, use it. Otherwise call `get_workflow` once with the name get-started
(free, read-only, nothing is created) and use the "Live facts" section of its result. Never state a price, a model
or a balance that is not in those facts or in another tool result.

## 2. Write one short reply

**New user** (the facts say they have not made anything yet), or the user asked what SnapGens can do:

1. **Welcome, in two or three plain sentences.** SnapGens makes images (new ones, or edits of their own photos),
   short videos and voiceovers right here in the chat, and saves every result in their library. You tell them the
   model and the price of each run. If the facts give their credits, say how many they have in the same paragraph.
2. **Ask: "What do you want to make first?"** Add that they can share a reference if they have one (a product photo,
   a logo, a screenshot): optional, but it makes the result look like theirs.
3. **"If you're not sure, pick one of these:"** then the suggestions from the facts, one line each, in their order:
   what it makes, an example request in quotes, and its typical price exactly as the facts word it (with the model
   and "(the default)"). Leave out a suggestion whose price the facts do not give; never fill a gap yourself.
4. **Show styles to pick from (free).** If the `search_examples` tool is listed, call it once with no query (browse
   mode: the most liked examples across styles such as cartoon or anime, photoreal, UGC and product ads). In a chat
   that shows SnapGens cards the examples appear in a card with their pictures; otherwise show two or three of them as
   the tool result describes. Add one sentence: they can also pick a style or an example and you will adapt it to
   their subject. If they then name a style ("something anime", "a product ad"), call `search_examples` again with
   short English keywords for it and narrow down from there.

**Returning user** (they have made something before) who asked how to start: skip the welcome. One line on what
SnapGens makes, then "What do you want to make?", the same suggestions and the styles from the prompt library.

Keep it to one message. No questionnaire, no list of every model, no promises (free credits, discounts, speed) that
are not in the facts.

## 3. Wait for the user's pick

Do not call a generate tool, `prepare_generation` or an upload tool in this step. When the user picks:

| The user picks | Load this skill, then follow it |
|---|---|
| A product photo or another image, or an edit of their own photo | `create-image` |
| A short video, or their image brought to life | `create-video` |
| A voiceover | `create-speech` |
| An example from the prompt library (a "Use example" message, or its title) | `get_example` for its prompt and what to run it with, then the skill for its media |

Use the default model at its default settings unless the user asks otherwise, so the price matches what you showed.
For a product photo of their own product, ask for the photo first (upload it as the `create-image` skill
describes) or a one-line description.

The rules for money and consent of the `snapgens` skill apply to everything after the pick.
