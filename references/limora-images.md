# Pictures with Limora

How to plan, price, draw and place a site's pictures. Read this before you write the image plan and again before the first paid call.

The descriptions of the Limora tools and the results they return are the source of truth for prices, limits and parameters. If anything here disagrees with them, follow the tools and tell the user.

## Contents

1. What to draw and what never to draw
2. Image slots
3. Prices and the plan
4. Project and brand kit
5. One style sentence
6. Calls
7. Waiting
8. Approve the look early
9. Changes
10. From Limora into the site

## 1. What to draw and what never to draw

Draw pictures that set a scene or explain an idea:

- Hero scenes and backgrounds, section and feature pictures, step illustrations.
- Icons and spot illustrations, textures and patterns, empty-state pictures.
- Cover images for articles or cards, the social sharing image.

Never draw a picture that a visitor would read as evidence:

- Real people: the team, the founder, customers, testimonial portraits.
- The real product, the real premises, real results, before-and-after proof.
- Screenshots of the software, client logos, certificates, press mentions.

For these, use the user's own material. If it is missing, leave a visibly marked placeholder and list it in the report. A product picture can be drawn only from the user's real product photo passed as a reference, and the user approves it.

Do not draw the brand's logo unless the user asks for a logo. Put no words inside pictures: headlines, labels and buttons are HTML.

## 2. Image slots

List every place where a picture does a job. For each slot note what it shows, its shape and whether it needs a transparent background.

| Slot | `aspect_ratio` | Transparent | Resolution |
|---|---|---|---|
| Wide hero or section background | `16:9`, `2:1` or `21:9` | no | 2K |
| Hero picture beside the text | `4:3`, `1:1` or `4:5` | sometimes | 2K |
| Section or feature picture | `4:3` or `3:2` | no | 1K to 2K |
| Card cover (same shape for every card in a row) | `4:3` or `3:2` | no | 1K |
| Step or spot illustration | `1:1` | yes | 1K |
| Icon row as one sheet | `3:2` | yes | 2K |
| Social sharing image (crop to 1200 × 630) | `2:1` | no | 1K |

Rule of thumb for resolution: 1K (long edge about 1024 px) is enough for a slot up to about 600 CSS pixels wide, 2K for anything wider.

## 3. Prices and the plan

Prices as stated by the Limora tools on 2026-12-07. Read the current ones from the tool descriptions before you quote.

| Call | Credits |
|---|---|
| New image, default settings (GPT Image 2.6, high quality, 2K) | 4 |
| New image with `quality: "medium"` and `resolution: "1K"` | 2 |
| New image with `quality: "high"` and `resolution: "1K"` | 3 |
| Change to an image (`limora_iterate_image`, default) | 4 |
| Cut an icon sheet into single icons (`limora_split_icon_set`) | 1 |
| Remove a background afterwards (`limora_remove_background`) | 2 |
| Scan the user's live site for replaceable images (`limora_scan_site`) | 1 per page |

A new account starts with a small balance of free credits. `limora_whoami` returns the real number under `credits.total`. Plan from that number, never from an assumption.

**Build the plan from the balance:**

1. Order the slots by how much each one carries: hero first, then the pictures on the first two screens, then icons, then the rest.
2. Price each line. Default settings for the hero and anything wide, `medium` at `1K` for small pictures.
3. If the total is above the balance, split the plan in two: **now** (what the balance covers, in order) and **later** (the rest, with its cost). Slots in "later" get a quiet designed placeholder: a flat surface in a token color with the right proportions, never a grey box with an icon or a gradient.
4. Keep a reserve for one change if the balance allows, and say whether it does.

Show the plan as a table: slot, what it shows, shape, settings, credits. Then the total, the balance and what is left. Wait for a yes. The confirmed plan is the budget. Anything outside it, including every correction, needs its own yes.

## 4. Project and brand kit

Every image call carries a `project_id`, so the project's brand kit shapes the pictures.

- `limora_list_projects`. If one fits the site, use it. If several could fit, let the user choose.
- No fitting project and the site is live: `limora_preview_website_brand` with its address, show the values it found, and after a yes `limora_create_project` with the `preview_token`.
- No live site: `limora_create_project` with `name`, `industry` and `description`.
- A result of `limit_reached` means the plan allows no further project (Free, Pay as you go and Starter have one). Use one of the projects it lists, with the user's agreement. Do not retry.
- After the direction is agreed, the brand kit should match it: `limora_update_brand_kit` with the full palette (`primary`, `secondary`, `accent`, `light`, `dark`), the two type roles, and a short `aesthetic_text` taken from the direction. Typography accepts Google Fonts families only; if the chosen face is not one, pass the closest and say so. On a project the user already had, show the changes and ask before overwriting.

## 5. One style sentence

Write one sentence that fixes the look of every picture, and repeat it word for word in every prompt:

> Style: (medium, e.g. flat gouache illustration / natural-light documentary photo / soft matte 3D), (light and its direction), (palette in words that match the tokens), (line and texture), (camera or viewpoint).

Then each prompt is: what the picture shows, the composition, the style sentence, and what to leave out.

- **Hero with text over or beside it:** name the empty side. "The subject sits in the right third. The left two thirds are calm and uncluttered, with room for a headline."
- **Each picture shows something different** from the subject's world: another place, another moment, another object. Never the hero again with small changes.
- **Icon sheet:** "A sheet of exactly 6 separate objects in a 3 by 2 grid with wide empty space around each, nothing touching, nothing cropped: 1) …, 2) …, 3) …, 4) …, 5) …, 6) …. Same light, same angle and the same size for every object. No text, no labels, no frames, no ground." For flat line or glyph icons use `asset_type: "icon_set"`, which `limora_split_icon_set` can cut. A free-prompt sheet has to be cut locally.
- End with what to leave out: "No text, no logos, no watermarks, no user interface."

## 6. Calls

For every `limora_generate_image` call:

- `project_id`: always.
- `prompt`: as above.
- `aspect_ratio`: always, from the slot. Check the size that comes back. A model that cannot render the ratio returns the nearest one.
- `placement_context`: one line on where the picture sits ("hero of a landing page for a physiotherapy practice, headline on the left").
- `new_image: true` on every picture after the first. Without it, a second new image in the same project within 30 minutes is refused and you are pointed to an edit.
- `transparent_background: true` for icons, spot illustrations and cut-outs. Leave it out for scenes. Only the default models render it.
- `quality` and `resolution`: only when the plan says so. Left out, the image runs at high quality in 2K.
- `reference: { asset_id }` with the approved hero or icon sheet helps small objects stay in the family. For further scenes pass no reference, or the model repeats the hero; hold the family with the style sentence.
- `model`: leave unset unless the user names one.

Keep a list while you work: slot, `job_id`, `asset_id`, credits spent. You need the `job_id` for every later change and the list for the report.

## 7. Waiting

A call returns the finished image or a job that is still running. For a running job call `limora_get_job` with its `job_id` and `wait_seconds: 25`, and repeat until it is done. Do not write a sleep loop.

How many images render at once depends on the plan: Free one, Pay as you go and Starter four, Pro eight. On Free, start the next image when the previous one has finished, because a waiting image expires after 20 minutes (at no charge). On the other plans start a group together, then collect.

If a generating call ends in a network or gateway error, the job may still have started and been charged. Check `limora_list_jobs` before you repeat it.

## 8. Approve the look early

Draw the hero and one more picture first (the icon sheet if there is one). Show both and compare them aloud with the direction: medium, light, palette, the empty side, the count of objects. Do not start the rest of the plan until the user approves these two. A wrong style is then caught after two images.

## 9. Changes

A change to a picture that exists goes through `limora_iterate_image` with its `job_id` and a prompt that names only the change. Never call `limora_generate_image` again for the same picture: that pays for a separate image and loses the thread.

- The job result reports what an edit costs (`iterate_cost`). Quote it and wait for a yes.
- Suggest at most one fix per picture. Change only what the user asked for.
- If a picture drifted from the plan, show it, say what is off and let the user decide. In an unattended run, list drifted pictures in the report without fixing them.
- If the `job_id` is lost, find it with `limora_list_jobs`.

## 10. From Limora into the site

A picture is done when three things are true: the file is in the project folder, the rendered page shows it, and the user has its link. Do steps 1 to 6 for each picture as soon as its job finishes. Do not collect them for the end, and do not build a page around pictures that exist only in Limora.

**Where files go.** Everything the skill keeps for itself lives in one folder, `limora/`, in the project root. It is not part of the site.

```
limora/originals/    the full-size files from Limora
limora/images.md     the record: one line per picture
images/              the web-sized files the page uses (in an existing project: wherever it keeps its images)
```

1. **Download at once.** A finished job carries `image.download_url` and a ready `image.download_command`. Run that command with the target set to `limora/originals/`. Files arrive as large PNGs of several megabytes. Check that the file is there and is not empty. If `can_download` is false or the result has no link, say so and point the user to the picture's page in Limora; do not screenshot a preview as a substitute. If you cannot write files at all, say so and give the user the links.
2. **Never hotlink.** The page uses local files only. The download address is storage, not a host for a live site, and it must not appear in any `src`, `srcset` or CSS `url()`.
3. **Convert and resize** into the folder the page uses, with what the machine has: `cwebp`, `sips` on macOS, ImageMagick, or `sharp` if the project already depends on it. Target widths: hero 2400 px, section pictures 1600 px, cards and steps 1200 px, icons 512 px. Photos and scenes become WebP at quality 80; pictures with transparency become WebP with alpha or stay PNG. If the machine has none of these tools, use the original PNG and say so in the report. A framework image component (`next/image`, Astro's `<Image>`) does this itself; then hand it the original.
4. **Name files after what they show:** `hero-treatment-room.webp`, not `image-3.webp`.
5. **Show it and link it.** Tell the user, one line per picture: the slot, the path of the local file, and its link in Limora (`studio_url` from the job result), where they can open, change and download it. Write the link as a link, not as an id.
6. **Record it** in `limora/images.md` as a table: slot, file, Limora link, `job_id`, `asset_id`, credits. A later session needs the `job_id` to change a picture instead of paying for a new one.
7. **Place them properly:** `width` and `height` attributes, a real `alt` text (empty for decoration), `loading="lazy"` below the first screen, and high fetch priority or a preload for the hero image.
8. **Frame them on purpose.** A scene fills its frame edge to edge with `object-fit: cover`. Do not rely on a picture's background matching the page color; image models drift from any hex you ask for. Cut-outs sit on the page through their transparency.
9. **Social image:** crop the `2:1` picture to 1200 × 630 and reference it with an absolute URL in `og:image`.

**Check before you report.** Go through `limora/images.md` line by line:

- The file exists in the folder the page uses.
- The page references it, and the rendered page shows it. Look at the render: no broken image, no empty frame.
- No image on the page loads from a Limora or storage address.
- No slot with a drawn picture still shows its placeholder.

A picture that fails a line gets fixed now, not listed as a note.
