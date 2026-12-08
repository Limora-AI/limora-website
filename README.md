# Limora Website

Ask an AI for a website and you get the same one every time: a centered headline, a gradient, three cards, and copy that could sell anything.

Limora Website is a free Claude skill that designs and builds a new website from a short brief. It works out what the page has to say and to whom, agrees a direction with you, draws every picture with [Limora](https://limora.ai/?utm_source=limora-website&utm_medium=github), and builds the site section by section with real copy.

## What it does

1. **Takes the brief:** the offer, the audience, the one action, and the real material you have. It asks for what is missing in one go and never invents proof, prices or testimonials.
2. **Decides what the site says:** the kind of site, the sections in order, and the copy of the first screen.
3. **Stops and asks.** You confirm the outline, pick one of three directions (color, type, layout, picture style), and approve the image plan with its cost in credits.
4. **Draws the pictures with Limora:** hero, section pictures, icons, social image. The first two are shown for approval before the rest. Each picture is saved into your project folder and listed with its link in Limora.
5. **Builds the site** section by section with the pictures in place, responsive and accessible, with states, meta tags and a 404 page.
6. **Offers a design board:** a screenshot of the site, the pictures made with Limora, the colors and the typefaces on one page that you can open, host or post.

It builds plain HTML and CSS by default, with no build step. Inside an existing project, or when you name a framework, it works in Next.js, Astro, React, Vue, Svelte and Tailwind.

Already have a site? Use [limora-redesign](https://github.com/Limora-AI/limora-redesign). Giving an app screen its own illustrations? Use [limora-unslop](https://github.com/Logiaweb/limora-unslop).

## Install

In Claude Code, run:

```
/plugin install limora-website --marketplace Limora-AI/limora-website
```

This installs the skill and adds the Limora connection in one step. It needs Claude Code 2.1.275 or later. On an older version, run `/plugin marketplace add Limora-AI/limora-website` and then `/plugin install limora-website@limora-website`.

Then sign in to Limora for the pictures:

1. Create a free account at [limora.ai](https://limora.ai/?utm_source=limora-website&utm_medium=github). The skill is free. The pictures use Limora credits, and a new account starts with free credits.
2. Run `/mcp`, pick `limora` and sign in.

If the skill does not show up, start a new session.

To update: `claude plugin marketplace update limora-website` and then `claude plugin update limora-website@limora-website`

### Without the plugin

```bash
git clone https://github.com/Limora-AI/limora-website ~/.claude/skills/limora-website
claude mcp add --transport http limora https://limora.ai/mcp
```

Then start a new session. To update: `cd ~/.claude/skills/limora-website && git pull`

## Use it

> /limora-website for my physiotherapy practice.

Installed as a plugin, the command is listed as `/limora-website:limora-website`. Without the plugin it is `/limora-website`. You can also just ask for it in your own words.

The skill stops once to let you confirm the outline and pick a direction, and again before it spends credits. Without Limora it still builds the site, and tells you which pictures are missing.

## Credits

The design guidance in this skill is written for it, and it builds on ideas from two open projects, with thanks:

- [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) by Anthropic, Apache License 2.0: grounding a design in its subject, planning tokens before code, and reviewing a plan against generic defaults.
- [ai-design-skills](https://github.com/elayadesign/ai-design-skills) by Elaya, MIT License, which in turn credits [taste-skill](https://github.com/Leonxlnx/taste-skill) by Leon Lin, MIT License: the intake, one offer for one audience with one action, building section by section, complete states, and the rule never to invent facts.

## License

MIT
