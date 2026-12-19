# SnapGens for Claude

Create images, videos and speech without leaving Claude. Describe what you want in plain words and Claude makes it with
SnapGens: new images from a prompt, edits of your own images, upscaling, background removal, short videos from text and
speech from text with built-in voices. Every result is saved to your SnapGens library.

## What you get

- **The SnapGens connector** (remote MCP server at `https://api.snapgens.com/mcp`). It gives Claude the tools to
  create and edit media, show results in the chat, and check your credits and jobs.
- **Skills** that teach Claude the SnapGens way of working: which model to use by default, how to write a good brief,
  how to report the price of each run, and what to do when credits run low or a job is still processing.

| Skill | What it covers |
|---|---|
| `snapgens` | Shared rules: prices only from the server, consent, jobs, errors, untrusted content |
| `get-started` | First run: a short welcome and three first projects with typical prices from the server |
| `create-image` | New images, edits of an existing image, upscaling, background removal |
| `product-photoshoot` | A set of product photos that keep the same product: several angles, a packshot and lifestyle shots |
| `industry-edits` | Edits of a real photo where things must stay the same: virtual staging, food photos for a menu, translated text in an image, device mockups |
| `create-video` | Short videos from text |
| `create-speech` | Spoken audio from text with built-in voices |
| `brand-assets` | Set up, change or delete a brand kit (logo, colors, fonts, style), with the in-chat brand editor where it is available |

## Get started

1. Add the SnapGens plugin.
2. Sign in to SnapGens when Claude asks (in Claude Code: run `/mcp`, choose `snapgens`, then sign in). You can sign in
   with Google; a SnapGens account is created on first sign-in.
3. Ask for something, for example "Make a square image of a paper-cut mountain at sunrise".

Step-by-step help: https://www.snapgens.com/how-to-connect

## Credits and prices

SnapGens runs on prepaid credits. Prices come from the server at run time, never from the plugin. Images, image edits
and speech run as soon as you ask and Claude tells you the credits used and the credits left. A video waits for you to
press Generate on its review card unless you chose automatic runs in your SnapGens settings. If your balance is too
low, nothing runs and nothing is charged. Claude can never approve a payment, change a price or buy credits for you.

## Data and privacy

The plugin contains no code that runs on your machine: only skills (text) and the address of the SnapGens connector.
When you use it, Claude sends your prompts, the settings of each request and any image you choose to upload to the
SnapGens server at api.snapgens.com, which generates the media with its model providers and stores the results in
your SnapGens library. Nothing is sent anywhere else by the plugin.

- Privacy policy: https://www.snapgens.com/privacy-policy
- Terms of service: https://www.snapgens.com/terms
- Content policy: https://www.snapgens.com/content-policy
- Refund policy: https://www.snapgens.com/refund-policy
- Support: https://www.snapgens.com/contact

## For maintainers

`compatibility.md` records the plugin format this folder follows and the clients it was tested on.
`pnpm --filter @snapgens/plugin test` checks that the skills name only real SnapGens tools and error codes, contain no
prices or foreign links, and that `.mcp.json` points at the production endpoint. The same skills are served by the
SnapGens server to every client as workflows (`find_workflows`, `get_workflow`), generated from this folder.
