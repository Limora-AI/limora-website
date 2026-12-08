# A logo with Limora

How to offer, brief, draw and place a logo. Read this when the site has no logo, when the user asks for one, or when the user wants the existing one redesigned.

The descriptions of the Limora tools and the results they return are the source of truth for prices and parameters. If anything here disagrees with them, follow the tools and tell the user.

## Contents

1. When a logo is on the table
2. The four answers
3. Price and place in the plan
4. The call
5. Check the result
6. Changes and second tries
7. From Limora into the site

## 1. When a logo is on the table

A logo is always optional and never drawn without a yes.

- **The user has a logo:** it stays. Use it as it is. Offer a redesign only if the user asks, or if it fails on the page in a way you can show: it is a blurry raster file, it is unreadable at header size, or it only exists inside a screenshot.
- **The user has no logo:** offer one as a line in the image plan. If they decline, set the name in the site's display face as text. That costs nothing and is a real answer for many sites.
- **The user asks for a logo or a logo redesign:** it is part of the job.

A redesign of an existing logo is a new logo that keeps something on purpose. Ask what must survive: the color, an initial, the idea of the shape, or nothing. Describe what survives in words in the prompt. The old logo stays in use until the user accepts the new one.

Say once, plainly: this gives them a logo to start with. Whether it is too close to someone else's mark is for them to check before they register or print it.

## 2. The four answers

A logo needs four answers. Fill in every one you can from the brief, the site and the agreed direction. Then show all four in one block and ask only about what you could not fill in or are unsure of, with the question tool if you have one. Never ask for something the user already told you.

| Answer | Where it comes from | Ask when |
|---|---|---|
| **Name**, spelled exactly | The brief, the page title, the old logo | Capitals, spaces or an ampersand are unclear. Always show the spelling you will use. |
| **What it does**, in one line | The offer you fixed for the site | Never, unless the offer itself is unclear |
| **Kind:** symbol only, wordmark only, or both | Your recommendation with one reason | Always confirm, it changes the result most |
| **Symbol idea** (not for a wordmark) | Two ideas from you, of different kinds | Always let the user pick or bring their own |

**Recommending the kind.** For a website, a symbol with the name set next to it in the site's display face as real text is the safe default: the name cannot come out misspelled, the symbol doubles as the favicon, and the header stays sharp at any size. Recommend a drawn wordmark only for a short name that is the whole idea. Recommend "both" as one drawn lockup when the user wants a single file to use elsewhere.

**A good symbol idea** is one shape, described by what one sees, taken from what the business does or from its name: "two overlapping circles that leave a leaf-shaped gap", not "a logo that expresses growth". Offer one idea from the name (an initial, a letter that looks like the product) and one from the subject's world (a tool, a gesture, an object reduced to its silhouette). Avoid the worn-out pictures of the category unless the user asks for one: lightbulb, globe, gear, leaf, tooth, roof, handshake, swoosh.

If the user said "just do it", take your recommendation for each answer and list the four in the report.

## 3. Price and place in the plan

A logo is drawn as a vector file. As stated by the Limora tools on 2026-12-08, a new vector image on the default vector model costs 10 credits. Read the current price from the description of `limora_generate_image` before you quote.

That is as much as two or three pictures, and it can be the whole balance of a new account. So:

- The logo is its own line in the image plan, with its price, and the user says yes or no to that line.
- When the balance does not cover everything, say what the logo would push into "later" and let the user choose. Without an answer, the hero and the first-screen pictures come first.
- A second try is a second line. Quote it before you draw.

## 4. The call

Draw the logo after the user's go on the built site, with the brand kit set to the direction, so the colors match. Until then the header carries the name as text in the display face.

`limora_generate_image` with:

- `project_id`: always.
- `output: "vector"`: the result is an SVG. Leave `model` unset.
- `aspect_ratio: "1:1"`.
- `new_image: true` if the project already has a picture.
- No `transparent_background`: vector output has no background.
- `prompt`: built from the four answers, in this order.

> Professional logo design for "(name, spelled exactly)", (what it does). Flat vector artwork.
>
> (One of the three:)
> Logo type: symbol only. A single pictorial or abstract mark. No letters, no words, no business name anywhere in the artwork.
> Logo type: wordmark only. The business name quoted above set in distinctive custom typography, spelled exactly as quoted, every letter once. At most one typographic twist. No symbol, no icon.
> Logo type: combination mark. A simple symbol on the left and the business name quoted above to its right in one horizontal lockup, spelled exactly as quoted. Symbol and letters share the same stroke weight and corner geometry.
>
> Symbol: (the chosen idea, as a shape one can see). (For a redesign: what survives from the old logo.)
>
> Concept: one single clear idea, never several stacked. Simple construction from few shapes, deliberate negative space, a strong silhouette that stays recognizable at 16 px and works in a single color.
>
> Color: at most two flat colors, (the direction's main color, with hex) as the main color and (its dark color, with hex) as ink. Solid fills only.
>
> Composition: one logo, centered, generous clear space on all sides, plain white background.
>
> Do not include: gradients, shadows, 3D effects, textures, mockups, several logo options on one sheet, a tagline, captions, frames or decorative backgrounds.

One logo per call. Never ask for a sheet of options: the result is unusable as a file.

A vector job can take a few minutes. Wait with `limora_get_job` and `wait_seconds: 25`, as for pictures.

## 5. Check the result

Before you show it:

- **Spelling.** For a wordmark or a lockup, read the name letter by letter against the spelling the user confirmed. A wrong, missing or doubled letter means the file cannot be used. Say so plainly.
- **Small size.** Look at it at 32 px. A mark that turns into a blot there is not a logo yet.
- **One idea.** If it stacks several, say which one you would keep.

Show the logo to the user with its link in Limora and wait for a yes before it goes into the site. If the name came out wrong, offer the safe way instead of a second try: the symbol alone, with the name as text in the site's display face.

## 6. Changes and second tries

The job result says whether the file can be edited and what that costs. If it offers an edit, a change goes through `limora_iterate_image` with the `job_id`. If it offers none, a change is a new image at the full price. Either way: quote the cost and wait for a yes.

Small things you can fix in the file yourself, at no cost: a color value, a background shape to remove, the clear space around the mark. Tell the user what you changed.

## 7. From Limora into the site

1. **Download** the SVG with the link in the job result into `limora/originals/`, then copy it to the folder the page uses as `logo.svg` (a symbol alone: `logo-mark.svg`).
2. **Clean it.** Open the file. If it holds a shape that covers the whole canvas in white, remove it, so the logo sits on any background. Make sure it has a `viewBox`.
3. **Place it** in the header as a link to the homepage, with `width` and `height` and the business name as `alt` text. With a symbol alone, set the name beside it as text in the display face. Use it again in the footer.
4. **On a dark surface** make a copy with the fills set to the light token color (`logo-light.svg`). That is a file edit and costs nothing.
5. **Favicon:** reference the symbol as `<link rel="icon" type="image/svg+xml" href="…">`. If the machine has a conversion tool, also write a 180 px PNG for `apple-touch-icon`. A long wordmark is not a favicon; use its first letter in the display face on a token color instead.
6. **Brand kit:** once the user has accepted the logo, store it with `limora_upload_brand_logo` (`variant: "mark"` for a symbol alone, `"primary"` for a symbol with the name), so later pictures in the project know it. If the project already holds a logo, ask before you replace it.
7. **Record and report** it like every picture: a line in `limora/images.md` with file, Limora link, `job_id` and credits, and a line in the report with the four answers.

In a redesign, the old logo file stays in the project until the user says it can go.
