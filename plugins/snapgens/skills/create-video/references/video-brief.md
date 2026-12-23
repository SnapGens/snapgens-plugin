# Video brief

## Checklist (ask only what is missing and matters)

- **Start point:** text only (`video.generate`) or an image to animate (`video.animate`, `first_frame`; optional
  `last_frame`).
- **Subject and action:** who or what moves, and how. One main action per clip works best.
- **Camera:** static, pan, tilt, push in, pull out, orbit, handheld. Use the model's camera parameter if it has one;
  otherwise describe the camera in the prompt.
- **Duration and format:** only values the model's `parameter_schema` allows. Longer or higher resolution usually
  costs more; the quote shows the real price.
- **Mood, light, pace:** a few concrete words.
- **Sound:** only if the model offers audio; otherwise say the clip is silent.

## Writing the prompt

- Order: subject, action, setting, camera, style, light.
- For `video.animate`, describe the motion from the first frame; do not re-describe everything in the image.
- For a loop, the same asset can be both `first_frame` and `last_frame`, if the model accepts `last_frame`.

## Limits to tell the user about

- Exact text, logos and fine details can drift during motion.
- You cannot review the clip yourself unless the host plays it to you. Ask the user to check it.
