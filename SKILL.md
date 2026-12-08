---
name: limora-website
description: Designs and builds a new website or landing page from a short brief. Works out what the page has to say, agrees a visual direction and an image plan, draws every picture with Limora (hero, section pictures, icons, social image), can design a logo as a vector file if the business has none, and builds the site section by section with real copy. Builds the site first with every picture slot marked, and draws the pictures after the user has seen it and said go. Ends with a live page and a design board to share. Use it when someone wants a new website, landing page, homepage, portfolio, product page, waitlist page or a site for their business or idea, and has nothing built yet or wants to start over from zero. Builds plain HTML and CSS by default and works in Next.js, Astro, React, Vue, Svelte and Tailwind when the project or the user asks for it. For improving a site that already exists use limora-redesign. For giving an app screen or dashboard its own illustrations use limora-unslop.
license: MIT
metadata:
  author: Limora
  site: https://limora.ai
---

# Limora Website

A new site built by an AI tends to come out the same whatever it is for: a centered headline, a gradient, three cards, icons from the usual library, and copy that could sell anything. It works, and nobody would guess whose site it is.

The order is fixed: the site is built first, with every picture slot marked. The user sees the real page, its colors and its type, and says go. Only then are the pictures drawn.

This skill builds the site the other way round. It starts with what this business or product has to say and to whom, takes every visual decision from the subject's own world, and has Limora draw the pictures, so the site could not be mistaken for anyone else's.

The rule behind everything: **nothing on the page is there by default.** Every section, word, color, typeface and picture is there because this subject, this audience and this page's one job call for it.

## Files in this skill

Read each one at the step that names it, not before.

- `references/page-strategy.md`: the brief, the kind of site, the sections, the copy. Step 1 and step 2.
- `references/design-craft.md`: how to reach a direction and build it well. Step 3 and step 4.
- `references/limora-images.md`: which kind of picture, slots, prices, the drawing style, calls and file handling. Sections 1 and 5 at step 3, the rest at steps 4, 5 and 6.
- `references/logo.md`: offering, briefing, drawing and placing a logo. Only when a logo is on the table: steps 5 and 6.
- `assets/board.html`: the optional design board. Step 8.
- `scripts/`: plain Node helpers with nothing to install. `sample-color.mjs` measures a picture's edge color, `split-sheet.mjs` cuts a sheet of objects into single files. Step 6.

## Before you start: check Limora

Call `limora_whoami`.

- **Connected:** note `credits.total` and the plan, and carry on.
- **Not connected:** do steps 1 to 5 anyway (they are free, and the user ends up with the finished site and its picture slots), then show this message before step 6 and wait:

> The next step draws your site's pictures with Limora, an AI image tool for designers.
> 1. Create a free account: https://limora.ai/?utm_source=limora-website&utm_medium=skill New accounts start with free credits.
> 2. Connect it. In Claude Code, run `/mcp`, pick `limora` and sign in. If `limora` is not in the list, run `claude mcp add --transport http limora https://limora.ai/mcp` first. In Claude.ai or Claude Desktop, add a custom connector with the URL `https://limora.ai/mcp`. In any other agent, add an MCP server with that URL in its settings.
> 3. Tell me when it's done and I'll carry on.

If the user doesn't want Limora, build the site with the pictures they have, give every other slot a quiet placeholder in a token color, and say plainly in the report which pictures are missing.

## 1. Get the brief

Read `references/page-strategy.md` sections 1 to 3.

Look at what is already there: the user's request, files in the folder (a logo, photos, a text document, an old site), an existing brand. Note whether there is a logo. Then ask for what is missing in one batch, as that file describes. Where the user has no answer, assume, say so in one line and continue.

Settle the technical ground now:

- **Inside an existing project:** use its framework, styling and conventions.
- **An empty folder, no preference:** build a static site: `index.html`, one stylesheet and an `images/` folder, with no build step. It opens with a double click and hosts anywhere. This is the default, and it is what the user gets unless they ask for something else.
- **The user names a framework:** use it, and look up its current documentation for setup and for its image and font handling before you write code.

## 2. Decide what the site says

Read the rest of `references/page-strategy.md`.

Fix the one offer, one audience and one primary action. Choose the kind of site. Write the outline and the real copy for the first screen, and one line per further section. Write down the subject's world as `design-craft.md` section 1 describes: who, where and when, the material of that world, the page's one job.

Never invent proof or facts. What the user has not supplied becomes a visible placeholder.

## 3. Agree the direction (stop and wait)

Read `references/design-craft.md`.

Three directions that differ in mood and structure, not only in color, each grounded in the subject's world. If the user has a brand, all three keep its colors, faces and logo and differ in layout, pictures and tone. Each is a short block:

- **Name:** two words from the subject's world.
- **Color:** four to six named hex values.
- **Type:** the faces and their roles.
- **Layout:** one sentence and a small ASCII wireframe of the first screen.
- **Pictures:** which kind (scenes, or objects and icons beside the photos that stay, as `limora-images.md` section 1 decides), and what the largest one shows.
- **Drawing:** line, shapes, shading and number of colors in one line, and the real reference it is taken from (`limora-images.md` section 5).
- **Signature:** one small recurring detail that belongs to this subject alone.
- **Why this site:** one line that would not be true of a competitor.

Before you show them, run the review from `design-craft.md` section 4 and replace whatever came out generic. Say which one you recommend and why.

If a design reference tool is connected (Refero, Mobbin or similar), say so and use it for the directions. If none is, carry on; do not ask the user to install one.

Show everything from `page-strategy.md` section 8 together with the directions, and ask the user to confirm the outline and pick a direction, with the question tool if you have one. This stop costs nothing and nothing is drawn yet. If the user said "just do it" at the start, choose the direction you recommend and say what you chose.

## 4. Build the site, with every picture slot marked

Build to `references/design-craft.md`. Read sections 1 and 2 of `references/limora-images.md` first: they say which slots a site has and how a slot looks before its picture exists.

1. **Tokens first.** Write color, type, spacing and radius once, as CSS custom properties or in the framework's theme. Everything after this uses tokens only.
2. **The frame:** document head, fonts, the base styles, header and footer. A logo the user has goes in now. Without one, the name stands in the display face as text.
3. **The first screen.** Render it, look at it at 1440 px and at 390 px, and get it right before going on. It sets the standard for everything below.
4. **One section at a time,** in page order, each with its real copy. Every place for a picture, a graphic or an icon row is a numbered, labelled placeholder in its final shape and size, on a wide screen and on a phone, as `limora-images.md` section 2 describes. Look at the rendered page after each section. Never regenerate the whole page to change one part.
5. **States and the small things:** hover, pressed and focus states, the mobile navigation, form validation, the 404 page and meta tags, as listed in `design-craft.md` sections 8 and 9.
6. **The one moment of motion,** if the direction has one, last.

The primary action must work or be honestly marked: a form needs a destination and a link needs a target. If the user has not supplied one, wire a clearly named placeholder and list it in the report. Do not add analytics, cookies, third-party embeds or new dependencies without asking.

For a small site, build the homepage only. The other pages follow once it is approved.

Leave git alone: no commits, branches or pushes unless asked.

## 5. Show the site and the image plan (stop and wait)

Read `references/limora-images.md` section 3.

Look at the page yourself first, at 1440 px and at 390 px, and fix what is off. Then hand it over:

- **The site.** Tell the user how to open it and what they are looking at: the finished page with its real copy, colors and type, and a numbered placeholder wherever a picture, a graphic or an icon row will go. If you can show a screenshot, show one.
- **The image plan.** The table from `limora-images.md` section 3, one line per numbered slot on the page: number, what it shows, shape on a wide screen and on a phone, settings, credits. A portrait version of the hero for phones is an optional line, offered only when the wide one cannot survive the crop. Then the total, the balance and what is left. If the balance doesn't cover the list, split it into now and later.
- **The logo,** if the user has none or asked for one: read `references/logo.md` sections 1 to 3. Fill in the four answers from the brief, show them, and add the logo to the plan as its own line with its price. Ask only for what you could not fill in.

Ask for the go, with the question tool if you have one. The user can change the page, the copy, the colors or a slot before anything is paid for; make those changes and show the page again. Do not spend credits before the go. The confirmed plan is the budget.

If the user said "just do it" at the start, keep the plan inside the balance, say what you chose and carry on.

## 6. Draw with Limora and place each picture

Read the rest of `references/limora-images.md` and follow it. In short:

- Settle the project first and pass `project_id` on every call. Set the brand kit to the site's tokens, asking first if the project already existed.
- Draw the two pictures that define the family first (the sheet of objects or icons if there is one, and the hero or largest picture), put them into the page, and check them as section 8 says: against the reference, against the default looks, and beside their neighbours on the page. Get the look approved before drawing the rest.
- Set `aspect_ratio` on every call and `new_image: true` on every picture after the first.
- As soon as a picture finishes: download it into the project, convert it, replace its placeholder on the page, tell the user where the file is and give them its link in Limora, and add it to `limora/images.md`. Section 10 has the steps. Do this picture by picture, never all at the end.
- Every change to a picture goes through `limora_iterate_image` with its `job_id`, after a yes.
- If the plan has a logo: draw it as `references/logo.md` sections 4 to 6 describe, check the spelling, show it for a yes, then place it as section 7 says.
- Finish what depends on the pictures: the favicon and the social image.

A slot that was not drawn loses its label. The page is not finished until every drawn picture is in it and no label is left.

## 7. Check and report

Look at the finished page the way a visitor will, at 1440 px and at 390 px. Go through the quality floor in `design-craft.md` section 9 line by line. Then do the restraint pass from section 11 and take one thing away. Then run the check at the end of `limora-images.md` section 10: every drawn picture is in the project folder and visible on the rendered page, from a local file. Three check rounds at most. Save a full-page screenshot at 1440 px as `limora/site.png`.

Then report, briefly:

- The offer, audience and action the site is built around, and the chosen direction, in three lines.
- Every picture drawn, as a table: slot, local file, link to the picture in Limora, credits. Then the total spent, the balance left and a link to the Limora project.
- Every assumption you made and every placeholder that needs the user's material or decision.
- How to open the site locally and what it needs to go live. Say that `limora/` and the board folder are working files and not part of the site.
- Pictures from the "later" list with their cost, if the user wants to continue.

## 8. Offer the design board

The last step produces something the user can post: one page with the site's screenshot, the pictures made with Limora, the brand colors and the typefaces. It costs no credits and it is optional.

End the report with one line that offers it, and build it when the user says yes. Build it without asking if they asked for it at the start or said "just do it".

1. Make a folder `limora-website-board/` in the project root. Copy `assets/board.html` from this skill into it as `index.html`.
2. Put `site.png` beside it, cropped from the top to at most about 1.6 times its width. Copy the web-sized versions of the Limora pictures into the folder, eight at most.
3. Fill in the template. Every `{{…}}` is a placeholder and the comments say what goes where: the site's name, one line on what it is, the palette with names and hex values, the typefaces, and the pictures. Set the color and font variables at the top to the site's tokens, and load the site's fonts the same way the site does.
4. Open it and check it at 390 px.
5. Hand it over. If you can publish Claude artifacts, publish it and give the user the link, and tell them it stays private until they share it. If the artifact has to be one HTML file, it cannot load files beside it: embed the screenshot and the pictures as data URIs, from copies at most 1200 px wide, and keep the file under about 3 MB. Otherwise give them the folder to open or host as a static page.

The user decides whether to post it. The board names Limora in the heading above the pictures and, with this skill, in its footer.
