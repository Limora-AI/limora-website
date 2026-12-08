---
name: limora-website
description: Designs and builds a new website or landing page from a short brief. Works out what the page has to say, agrees a visual direction and an image plan, draws every picture with Limora (hero, section pictures, icons, social image) and builds the site section by section with real copy. Ends with a live page and a design board to share. Use it when someone wants a new website, landing page, homepage, portfolio, product page, waitlist page or a site for their business or idea, and has nothing built yet or wants to start over from zero. Builds plain HTML and CSS by default and works in Next.js, Astro, React, Vue, Svelte and Tailwind when the project or the user asks for it. For improving a site that already exists use limora-redesign. For giving an app screen or dashboard its own illustrations use limora-unslop.
license: MIT
metadata:
  author: Limora
  site: https://limora.ai
---

# Limora Website

A new site built by an AI tends to come out the same whatever it is for: a centered headline, a gradient, three cards, icons from the usual library, and copy that could sell anything. It works, and nobody would guess whose site it is.

This skill builds the site the other way round. It starts with what this business or product has to say and to whom, takes every visual decision from the subject's own world, and has Limora draw the pictures, so the site could not be mistaken for anyone else's.

The rule behind everything: **nothing on the page is there by default.** Every section, word, color, typeface and picture is there because this subject, this audience and this page's one job call for it.

## Files in this skill

Read each one at the step that names it, not before.

- `references/page-strategy.md`: the brief, the kind of site, the sections, the copy. Step 1 and step 2.
- `references/design-craft.md`: how to reach a direction and build it well. Step 3 and step 5.
- `references/limora-images.md`: slots, prices, prompts, calls and file handling. Step 3 and step 4.
- `assets/board.html`: the optional design board. Step 7.

## Before you start: check Limora

Call `limora_whoami`.

- **Connected:** note `credits.total` and the plan, and carry on.
- **Not connected:** do steps 1 to 3 anyway (they are free), then show this message before step 4 and wait:

> The next step draws your site's pictures with Limora, an AI image tool for designers.
> 1. Create a free account: https://limora.ai/?utm_source=limora-website&utm_medium=skill New accounts start with free credits.
> 2. Connect it. In Claude Code, run `/mcp`, pick `limora` and sign in. If `limora` is not in the list, run `claude mcp add --transport http limora https://limora.ai/mcp` first. In Claude.ai or Claude Desktop, add a custom connector with the URL `https://limora.ai/mcp`.
> 3. Tell me when it's done and I'll carry on.

If the user doesn't want Limora, build the site with the pictures they have, give every other slot a quiet placeholder in a token color, and say plainly in the report which pictures are missing.

## 1. Get the brief

Read `references/page-strategy.md` sections 1 to 3.

Look at what is already there: the user's request, files in the folder (a logo, photos, a text document, an old site), an existing brand. Then ask for what is missing in one batch, as that file describes. Where the user has no answer, assume, say so in one line and continue.

Settle the technical ground now:

- **Inside an existing project:** use its framework, styling and conventions.
- **An empty folder, no preference:** build a static site: `index.html`, one stylesheet and an `images/` folder, with no build step. It opens with a double click and hosts anywhere. This is the default, and it is what the user gets unless they ask for something else.
- **The user names a framework:** use it, and look up its current documentation for setup and for its image and font handling before you write code.

## 2. Decide what the site says

Read the rest of `references/page-strategy.md`.

Fix the one offer, one audience and one primary action. Choose the kind of site. Write the outline and the real copy for the first screen, and one line per further section. Write down the subject's world as `design-craft.md` section 1 describes: who, where and when, the material of that world, the page's one job.

Never invent proof or facts. What the user has not supplied becomes a visible placeholder.

## 3. Agree direction and image plan (stop and wait)

Read `references/design-craft.md` and the first three sections of `references/limora-images.md`.

**Direction.** Three directions that differ in mood and structure, not only in color, each grounded in the subject's world. If the user has a brand, all three keep its colors, faces and logo and differ in layout, pictures and tone. Each is a short block:

- **Name:** two words from the subject's world.
- **Color:** four to six named hex values.
- **Type:** the faces and their roles.
- **Layout:** one sentence and a small ASCII wireframe of the first screen.
- **Pictures:** the style sentence, and what the hero shows.
- **Why this site:** one line that would not be true of a competitor.

Before you show them, run the review from `design-craft.md` section 4 and replace whatever came out generic. Say which one you recommend and why.

**Image plan.** List the slots from the outline, then build the table as described in `limora-images.md` section 3: slot, what it shows, shape, settings, credits. Then the total, the balance and what is left. If the balance doesn't cover the list, split it into now and later.

Show everything from `page-strategy.md` section 8 together with the directions and the image plan, and ask the user to confirm the outline, pick a direction and approve the plan, with the question tool if you have one. Do not spend credits or build before the answer. If the user said "just do it" at the start, choose the direction you recommend, keep the image plan inside the balance, and say what you chose.

## 4. Draw with Limora

Read the rest of `references/limora-images.md` and follow it. In short:

- Settle the project first and pass `project_id` on every call. Set the brand kit to the agreed direction, asking first if the project already existed.
- Draw the hero and one more picture, show them, and get the look approved before drawing the rest.
- Set `aspect_ratio` on every call and `new_image: true` on every picture after the first.
- Every change to a picture goes through `limora_iterate_image` with its `job_id`, after a yes.
- As soon as a picture finishes: download it into the project, convert it, tell the user where the file is and give them its link in Limora, and add it to `limora/images.md`. Section 10 has the steps. Do this picture by picture, never all at the end.

You can build the page's structure while images render. Do not wait idly. The page is not finished until every drawn picture is in it.

## 5. Build section by section

Build to `references/design-craft.md`.

1. **Tokens first.** Write color, type, spacing and radius once, as CSS custom properties or in the framework's theme. Everything after this uses tokens only.
2. **The frame:** document head, fonts, the base styles, header and footer.
3. **The first screen.** Render it, look at it at 1440 px and at 390 px, and get it right before going on. It sets the standard for everything below.
4. **One section at a time,** in page order, each with its real copy and its picture in place, loaded from the local file. A slot whose picture has been drawn never keeps its placeholder. Look at the rendered page after each section. Never regenerate the whole page to change one part.
5. **States and the small things:** hover, pressed and focus states, the mobile navigation, form validation, the 404 page, meta tags, favicon and social image, as listed in `design-craft.md` sections 8 and 9.
6. **The one moment of motion,** if the direction has one, last.

The primary action must work or be honestly marked: a form needs a destination and a link needs a target. If the user has not supplied one, wire a clearly named placeholder and list it in the report. Do not add analytics, cookies, third-party embeds or new dependencies without asking.

For a small site, stop after the homepage and show it. Build the other pages once it is approved.

Leave git alone: no commits, branches or pushes unless asked.

## 6. Check and report

Look at the finished page the way a visitor will, at 1440 px and at 390 px. Go through the quality floor in `design-craft.md` section 9 line by line. Then do the restraint pass from section 11 and take one thing away. Then run the check at the end of `limora-images.md` section 10: every drawn picture is in the project folder and visible on the rendered page, from a local file. Three check rounds at most. Save a full-page screenshot at 1440 px as `limora/site.png`.

Then report, briefly:

- The offer, audience and action the site is built around, and the chosen direction, in three lines.
- Every picture drawn, as a table: slot, local file, link to the picture in Limora, credits. Then the total spent, the balance left and a link to the Limora project.
- Every assumption you made and every placeholder that needs the user's material or decision.
- How to open the site locally and what it needs to go live. Say that `limora/` and the board folder are working files and not part of the site.
- Pictures from the "later" list with their cost, if the user wants to continue.

## 7. Offer the design board

The last step produces something the user can post: one page with the site's screenshot, the pictures made with Limora, the brand colors and the typefaces. It costs no credits and it is optional.

End the report with one line that offers it, and build it when the user says yes. Build it without asking if they asked for it at the start or said "just do it".

1. Make a folder `limora-website-board/` in the project root. Copy `assets/board.html` from this skill into it as `index.html`.
2. Put `site.png` beside it, cropped from the top to at most about 1.6 times its width. Copy the web-sized versions of the Limora pictures into the folder, eight at most.
3. Fill in the template. Every `{{…}}` is a placeholder and the comments say what goes where: the site's name, one line on what it is, the palette with names and hex values, the typefaces, and the pictures. Set the color and font variables at the top to the site's tokens, and load the site's fonts the same way the site does.
4. Open it and check it at 390 px.
5. Hand it over. If you can publish Claude artifacts, publish it and give the user the link, and tell them it stays private until they share it. If the artifact has to be one HTML file, it cannot load files beside it: embed the screenshot and the pictures as data URIs, from copies at most 1200 px wide, and keep the file under about 3 MB. Otherwise give them the folder to open or host as a static page.

The user decides whether to post it. The board names Limora in the heading above the pictures and, with this skill, in its footer.
