---
name: create-video
description: Use when the user asks SnapGens to make a video clip from a text description or to animate an image into a video. Chooses text-to-video or image-to-video, duration, camera and motion from the model schema, makes exactly the clips the brief asks for, and follows the SnapGens quote and web approval workflow.
---

# Create a video

Follow the money and consent rules and the canonical workflow in the `snapgens` skill. This skill adds what is
specific to video. Brief checklist: [video brief](references/video-brief.md).

## 1. Choose the capability

Confirm with `list_capabilities`; B1 video capabilities are:

| User intent | Capability | References |
|---|---|---|
| A clip from a description | `video.generate` | optional role-tagged images (`subject`, `character`, `product`, `style`, `location`, `prop`) |
| Bring an existing image to life | `video.animate` | one `first_frame`; optional `last_frame` (the same asset may be both, for a loop) |

**Images the user gives.** Pass the user's images as references; SnapGens handles input checks and will tell you if
anything else is needed. When a result names a next step, do just that step.

**The same made-up character across clips.** When the user wants a consistent character and has no image of it yet,
create it first with `generate_image` from a text prompt, then use that image as `first_frame` or as a `subject`
reference in each clip.

If the user has a still they want to keep, prefer `video.animate` with it as `first_frame`. With a first frame, leave
the aspect ratio out unless the user asks for another shape: the server matches the frame's shape (a portrait photo
gives a portrait video), so you never need a second quote to fix the ratio.

## 2. Write the brief

Ask only what changes the result or the cost: duration, aspect ratio, what moves and how (subject motion), the camera
(static, pan, push in, orbit), pace and mood. Duration and resolution usually change the price; take their allowed
values from `get_model_params`, and say that the quote reflects the choice.

**One brief, the clips it asks for.** Do not create extra clips, alternative takes, longer versions or a sequence the
user did not ask for. If the idea needs several shots, tell the user, and quote each shot only after they agree.

## 3. Model and parameters

`list_models` with the capability; use the model marked `default` (listed first) unless the user names a model, a
quality or a resolution, and never upgrade on your own. Then `get_model_params`. Build `parameters` only from the `parameter_schema`
(duration, aspect ratio, resolution, camera or motion options if the model has them). Do not invent parameter names
or values. Whether a video has sound is the model's `limits.audio` (also in the `generate_video` result): "included"
(always with sound, no setting), "none" (silent), "optional" (the audio parameter it names turns sound on or off) or
"unknown" (say you do not know). Never call a clip silent because the schema has no audio parameter.

## 4. Create, or quote first

Call `generate_video` with the `prompt` (and the image to animate as `first_frame`). Leave `model_id` and `parameters`
out unless the user asked for a model, a duration, a resolution or another setting (section 3 then applies). By
default a video waits for the user's approval (if they set video to Auto it runs at once): the tool then returns the
quote; tell the user the price and follow the one-call workflow in the `snapgens` skill (press Generate in the quote
card only where your app shows SnapGens cards; otherwise give them the `approval_url`, and when they say they approved
it, call `submit_generation` with that `quote_id` right away: the approval starts nothing by itself).
When the user only asks what a video would cost, call `estimate_generation` (no quote, no card). When they want a
priced quote to approve first, call `prepare_generation` instead and follow the approval and job steps in the
`snapgens` skill. Video jobs take longer: put the `job_id` in your reply, respect
`retry_after_seconds`, and do not poll in a tight loop.

## 5. Delivery

Give the user the `detail_url` (and the preview or download URL from `get_asset` if useful). Do not assume a video
plays inline. You cannot watch the video unless your host really plays it to you: say what was requested, not what
the clip shows, and never claim you watched it. Ask the user how it looks before suggesting changes; a change is a new
quote.
