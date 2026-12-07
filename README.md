# Limora Website

Ask an AI for a website and you get the same one every time: a centered headline, a gradient, three cards, and copy that could sell anything.

Limora Website is a free Claude skill that designs and builds a new website from a short brief. It works out what the page has to say and to whom, agrees a direction with you, draws every picture with [Limora](https://limora.ai/?utm_source=limora-website&utm_medium=github), and builds the site section by section with real copy.

## What it does

1. **Takes the brief:** the offer, the audience, the one action, and the real material you have. It asks for what is missing in one go and never invents proof, prices or testimonials.
2. **Decides what the site says:** the kind of site, the sections in order, and the copy of the first screen.
3. **Stops and asks.** You confirm the outline, pick one of three directions (color, type, layout, picture style), and approve the image plan with its cost in credits.
4. **Draws the pictures with Limora:** hero, section pictures, icons, social image. The first two are shown for approval before the rest.
5. **Builds the site** section by section, responsive and accessible, with states, meta tags and a 404 page.
6. **Hands you a design board:** the site, its palette, its type and its pictures on one page that you can open, host or post.

It builds plain HTML and CSS by default, with no build step. Inside an existing project, or when you name a framework, it works in Next.js, Astro, React, Vue, Svelte and Tailwind.

Already have a site? Use [limora-redesign](https://github.com/<org>/limora-redesign). Giving an app screen its own illustrations? Use [limora-unslop](https://github.com/Logiaweb/limora-unslop).

## Install

Paste this repo's link into Claude Code and ask Claude to install the skill. Or run:

```bash
git clone https://github.com/<org>/limora-website ~/.claude/skills/limora-website
```

Then **start a new session**. Skills load when a session starts.

To update: `cd ~/.claude/skills/limora-website && git pull`

Then connect Limora for the pictures:

1. Create a free account at [limora.ai](https://limora.ai/?utm_source=limora-website&utm_medium=github). The skill is free. The pictures use Limora credits, and a new account starts with free credits.
2. Run `claude mcp add --transport http limora https://limora.ai/mcp`

## Use it

> /limora-website for my physiotherapy practice.

The skill stops once to let you confirm the outline and pick a direction, and again before it spends credits. Without Limora it still builds the site, and tells you which pictures are missing.

## Credits

The design guidance in this skill is written for it, and it builds on ideas from two open projects, with thanks:

- [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) by Anthropic, Apache License 2.0: grounding a design in its subject, planning tokens before code, and reviewing a plan against generic defaults.
- [ai-design-skills](https://github.com/elayadesign/ai-design-skills) by Elaya, MIT License, which in turn credits [taste-skill](https://github.com/Leonxlnx/taste-skill) by Leon Lin, MIT License: the intake, one offer for one audience with one action, building section by section, complete states, and the rule never to invent facts.

## License

MIT
