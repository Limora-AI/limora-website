# Pictures with Limora

How to plan, price, draw and place a site's pictures. The site is built before any picture is drawn. Read sections 1 and 2 before you build, section 3 before you show the plan, and the rest before the first paid call. Section 5 also helps when you write the picture lines of a direction.

The descriptions of the Limora tools and the results they return are the source of truth for prices, limits and parameters. If anything here disagrees with them, follow the tools and tell the user.

## Contents

1. What to draw and what never to draw
2. Image slots
3. Prices and the plan
4. Project and brand kit
5. The drawing style and its one sentence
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

A logo is drawn only when the user said yes to it in the plan, and then as described in `logo.md`. Put no words inside pictures: headlines, labels and buttons are HTML.

### Which kind of picture

Decide the kind before the motif. It depends on what is already on the page.

- **The page keeps real photos, or the user supplies some.** The photos carry the scenes. Do not put a drawn scene in a frame beside them: a painted orchard next to a photo of the real room reads as generated, however well it fits the subject. Draw what a photo cannot be: single objects from the subject's world as cut-outs, an icon row, a pattern or texture, a small spot drawing. They sit on the page through their transparency, and they are clearly drawn, in one flat or linear medium that does not compete with the photos.
- **The page has no real photos and will not get any.** Scenes are welcome: a hero scene, section pictures, card covers. All of them in one medium.
- **Never replace a real photo with a drawn picture.** A weak photo of the real thing is still the real thing. Keep it and frame it better (crop, size, position), or give it the verdict "needs the user's material". The same holds for a place where a visitor expects the real thing: the dishes on a menu, the room, the product, the result.
- **Never leave a hole.** A picture that was removed and not replaced takes its frame with it. Close the layout around the text. A large empty block in a token color is a placeholder that shipped.
- **Fewer, in one family.** Three pictures that belong together beat six that do not. A sheet of objects is one image and gives the page a whole family at once.

## 2. Image slots

List every place where a picture does a job. For each slot note what it shows, its shape on a wide screen and on a phone, and whether it needs a transparent background.

| Slot | `aspect_ratio` | Transparent | Resolution |
|---|---|---|---|
| Wide hero or section background | `16:9`, `2:1` or `21:9` | no | 2K |
| Hero picture beside the text | `4:3`, `1:1` or `4:5` | sometimes | 2K |
| Section or feature picture | `4:3` or `3:2` | no | 1K to 2K |
| Card cover (same shape for every card in a row) | `4:3` or `3:2` | no | 1K |
| Step or spot illustration | `1:1` | yes | 1K |
| Single object as a cut-out, beside or between text | `1:1` or `4:5` | yes | 1K |
| Icon row or object family as one sheet | `3:2` | yes | 2K |
| Social sharing image (crop to 1200 × 630) | `2:1` | no | 1K |

Rule of thumb for resolution: 1K (long edge about 1024 px) is enough for a slot up to about 600 CSS pixels wide, 2K for anything wider.

### Every slot on a phone

A slot has two shapes: the one on a wide screen and the one at 390 px. Decide both when you list the slots, before anything is drawn.

- **The phone shape.** A wide hero usually becomes `4:5` or `1:1` on a phone, a section picture `4:3` or `1:1`. Cards and icons mostly keep their shape. Set it with `aspect-ratio` in a media query.
- **The focal point.** For every picture that gets cropped on a phone, write down what has to stay visible ("the therapist's hands, right third") and where it sits. That becomes the picture's `object-position`, and a sentence in its prompt.
- **Text over a picture.** If the headline sits on the hero on a wide screen, decide where it goes on a phone: usually below the picture, not on it.
- **A portrait version of the hero** is an option, never the default. Offer it as its own line in the plan (`4:5`, at the normal price of a new picture) when the wide hero cannot keep both its subject and its calm side inside the phone shape. Most heroes do not need it.

The placeholder takes the phone shape at narrow widths, just as the picture will, so the user sees both before the go.

### Slots on the page, before anything is drawn

The site is built first and the pictures are drawn after the user has seen it. Until then every slot is a placeholder the user can read:

- **A flat surface in a token color, in the slot's exact shape** (`aspect-ratio` set), so nothing on the page moves when the picture arrives.
- **A small label inside it:** the slot's number and what the picture will show, in the words of the plan. "1 · Hero: the treatment room in morning light".
- **Icons:** one small token-colored shape per icon, in the final size. The whole row is one slot, with one label beside it.
- **A marker in the code:** `data-limora-slot="1"` on each placeholder, so you find every one again.

The numbers on the page and in the image plan are the same. Never use a grey box, a stock photo, a library icon or a gradient as a stand-in.

After the user's go, a drawn picture replaces its placeholder completely, label and marker included. A slot the user declined or moved to "later" loses its label and stays as a quiet surface in its shape, or the layout closes around it. No label ships.

## 3. Prices and the plan

Prices as stated by the Limora tools on 2026-12-07. Read the current ones from the tool descriptions before you quote.

| Call | Credits |
|---|---|
| New image, default settings (GPT Image 2.6, high quality, 2K) | 4 |
| New image with `quality: "medium"` and `resolution: "1K"` | 2 |
| New image with `quality: "high"` and `resolution: "1K"` | 3 |
| Change to an image (`limora_iterate_image`, default) | 4 |
| New logo as a vector file (`output: "vector"`, see `logo.md`) | 10 |
| Cut an icon sheet into single icons (`limora_split_icon_set`) | 1 |
| Remove a background afterwards (`limora_remove_background`) | 2 |
| Scan the user's live site for replaceable images (`limora_scan_site`) | 1 per page |

A new account starts with a small balance of free credits. `limora_whoami` returns the real number under `credits.total`. Plan from that number, never from an assumption.

**Build the plan from the balance:**

1. Order the slots by how much each one carries: hero first, then the pictures on the first two screens, then icons, then the rest. On a page that keeps its photos, the sheet of objects comes first: it is the whole family in one image.
2. Price each line. Default settings for the hero and anything wide, `medium` at `1K` for small pictures.
3. If the total is above the balance, split the plan in two: **now** (what the balance covers, in order) and **later** (the rest, with its cost). Slots in "later" get a quiet designed placeholder: a flat surface in a token color with the right proportions, never a grey box with an icon or a gradient.
4. Keep a reserve for one change if the balance allows, and say whether it does.

Show the plan as a table: the slot's number as it stands on the page, what it shows, shape (wide and phone), settings, credits. A portrait version of the hero, if you offer one, is a separate line marked optional. Then the total, the balance and what is left. Wait for a yes. The confirmed plan is the budget. Anything outside it, including every correction, needs its own yes.

## 4. Project and brand kit

Every image call carries a `project_id`, so the project's brand kit shapes the pictures.

- `limora_list_projects`. If one fits the site, use it. If several could fit, let the user choose.
- No fitting project and the site is live: `limora_preview_website_brand` with its address, show the values it found, and after a yes `limora_create_project` with the `preview_token`.
- No live site: `limora_create_project` with `name`, `industry` and `description`.
- A result of `limit_reached` means the plan allows no further project (Free, Pay as you go and Starter have one). Use one of the projects it lists, with the user's agreement. Do not retry.
- Read the brand kit (`limora_get_brand_kit`) before the first picture. Limora adds its aesthetic text and colors to every prompt, so an old description ("hand-painted", "cinematic") overrides the style sentence you wrote.
- After the direction is agreed, the brand kit should match it: `limora_update_brand_kit` with the full palette (`primary`, `secondary`, `accent`, `light`, `dark`), the two type roles, and a short `aesthetic_text` taken from the direction. Typography accepts Google Fonts families only; if the chosen face is not one, pass the closest and say so. On a project the user already had, show the changes and ask before overwriting.

## 5. The drawing style and its one sentence

Every drawn picture on a site shares one style. Decide it once, write it as one sentence, and repeat that sentence word for word in every prompt.

### Looks an image model reaches for

These appear when the prompt leaves the style open, or names it with one loose word. Each is fine when the direction leads to it, and a tell when it just shows up:

- A painting with visible brushstrokes and warm golden light, whatever the word in the prompt was (gouache, oil, watercolor).
- A still life on a wooden table. A single subject in the dead centre with even space around it.
- Soft clay or glossy 3D objects on a pastel background. Isometric little worlds.
- A photo with shallow depth of field, warm bokeh and a hand holding a cup.
- Storybook illustration with rosy light and a paper grain over everything.
- Every picture a full scene with sky, ground and depth, where one object would have said it.

### Take the style from something real

Find one real reference for the drawing style before you write the sentence, in this order:

1. **The subject's own material:** the logo's line, the signage, the packaging, a menu, a label, a stamp, a uniform. A style that continues something the business already has belongs to it.
2. **A design reference tool,** if one is connected (Refero, Mobbin or similar): two or three searches for how sites of this kind use drawn pictures.
3. **A named tradition** that fits the subject's world: a seed catalogue's line engravings, enamel signs, a field guide, linocut labels, technical exploded views.

Say which reference you chose. Take its approach (line, shading, color count, how an object sits on the page), never its drawings.

### Write the sentence from properties, not from a label

A label such as "gouache illustration" lets the model pick its own default. Describe what one would see:

> Style: (line: none, or its weight and color), (shapes: flat, cut, rounded, angular), (shading: none, one darker tone per shape, hatching), (color: how many, which, in words that match the tokens), (texture: none, or which one and how much), (viewpoint: straight on, three-quarter, from above), (background: transparent, or one flat color).

Then say what the style is not, with the look from the list above that lies nearest: "No brushstrokes, no gradients, no cast shadows, no depth of field."

For photo-like scenes on a page without photos, the properties are those of a photograph: time of day and where the light comes from, lens and distance, what is sharp, how saturated. Leave out "cinematic", "stunning", "professional" and their relatives.

### Each prompt

What the picture shows, the composition, the style sentence, and what to leave out.

- **Compose on purpose.** Say where the subject sits and what is cut off by the frame. Not every picture is centred: an object can enter from an edge, be seen from above, or be shown as a part.
- **Keep the subject inside the phone crop.** "The subject sits fully inside the right third, with room around it, so the picture can be cropped to a tall format."
- **Hero with text over or beside it:** name the empty side. "The subject sits in the right third. The left two thirds are calm and uncluttered, with room for a headline."
- **Each picture shows something different** from the subject's world: another place, another moment, another object. Never the hero again with small changes.
- **A sheet of objects or icons:** "A sheet of exactly 6 separate objects in a 3 by 2 grid with wide empty space around each, nothing touching, nothing cropped: 1) …, 2) …, 3) …, 4) …, 5) …, 6) …. (The style sentence.) Same angle and the same size for every object. No text, no labels, no frames, no ground, no background scene." With `transparent_background: true` and `aspect_ratio: "3:2"`. For flat line or glyph icons use `asset_type: "icon_set"`, which `limora_split_icon_set` can cut; it has its own style rules and tends to override the count and the style you write. A free-prompt sheet is cut locally, see section 10.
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

Draw the two pictures that define the family first: the sheet of objects or icons if the plan has one, and the hero or the largest single picture. Put both into the page and look at a screenshot of the page, not at the pictures alone. Then compare aloud:

- **With the reference and the style sentence:** line, shapes, shading, number of colors, the empty side, the count of objects.
- **With the list in section 5:** did one of the default looks come back? If the sentence said flat and the picture has brushstrokes, say so.
- **With their neighbours on the page:** beside the real photos, the type and the colors, do they look as if they were made for this page?

Do not start the rest of the plan until the user approves these two. A wrong style is then caught after two images. A style that came out wrong is a reason to stop and show it, never to carry on because the motif is right.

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
3. **Convert and resize** into the folder the page uses, with what the machine has: `cwebp`, `sips` on macOS, ImageMagick, or `sharp` if the project already depends on it. Write each picture in more than one width, so a phone does not load the desktop file: hero 2400, 1600 and 800 px, section pictures 1600 and 800 px, cards and steps 1200 and 600 px, icons 512 px only. Put the width in the file name (`hero-treatment-room-800.webp`). Photos and scenes become WebP at quality 80; pictures with transparency become WebP with alpha or stay PNG. If the machine has none of these tools, use the original PNG in one size and say so in the report. A framework image component (`next/image`, Astro's `<Image>`) does this itself; then hand it the original.
4. **Name files after what they show:** `hero-treatment-room.webp`, not `image-3.webp`.
5. **Show it and link it.** Tell the user, one line per picture: the slot, the path of the local file, and its link in Limora (`studio_url` from the job result), where they can open, change and download it. Write the link as a link, not as an id.
6. **Record it** in `limora/images.md` as a table: slot, file, Limora link, `job_id`, `asset_id`, credits. A later session needs the `job_id` to change a picture instead of paying for a new one.
7. **Place them properly:** `width` and `height` attributes, a real `alt` text (empty for decoration), `loading="lazy"` below the first screen, and high fetch priority or a preload for the hero image. List the widths in `srcset` and say in `sizes` how wide the picture is shown at each screen width. A portrait version of the hero goes into a `<picture>` element with a `media` condition for narrow screens.
8. **Frame them on purpose.** A scene fills its frame edge to edge with `object-fit: cover`, and its `object-position` is the focal point you wrote down for the slot, so the phone crop keeps the subject. Cut-outs sit on the page through their transparency, with no frame, no card and no shadow box around them. Do not rely on a picture's background matching the page color; image models drift from any hex you ask for. Where a picture should run into the page, measure it: `node <skill folder>/scripts/sample-color.mjs hero.png --side left` prints the real color of that side and says whether it is flat. Flat: set the surface behind the picture to that hex. Not flat: use the `mask-image` line it prints to fade the edge.
9. **Cut a sheet into its objects.** A sheet made with `asset_type: "icon_set"` and never edited: `limora_split_icon_set` (1 credit). Any other sheet, for free: `node <skill folder>/scripts/split-sheet.mjs limora/originals/sheet.png images/objects --names apple,bottle,cake --count 3`. It writes one square PNG per object, top row first. Open every file and check that it holds exactly one whole object. A transparent sheet can arrive trimmed to its content, so an object that touches the edge of the sheet is not necessarily cut off: look at it.
10. **Social image:** crop the `2:1` picture to 1200 × 630 and reference it with an absolute URL in `og:image`.

**Check before you report.** Go through `limora/images.md` line by line:

- The file exists in the folder the page uses.
- The page references it, and the rendered page shows it. Look at the render: no broken image, no empty frame.
- At 390 px the picture still shows its subject, and the phone is not handed the widest file.
- No image on the page loads from a Limora or storage address.
- No slot with a drawn picture still shows its placeholder.
- No slot label and no `data-limora-slot` marker is left on the page.
- No drawn picture stands where a real photo stood, and no empty block is left where a picture was taken out.

A picture that fails a line gets fixed now, not listed as a note.
