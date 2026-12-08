# Limora Website

Ask an AI for a website and you get the same one every time: a centered headline, a gradient, three cards, and copy that could sell anything.

Limora Website is a free Claude skill that designs and builds a new website from a short brief. It works out what the page has to say and to whom, agrees a direction with you, draws every picture with [Limora](https://limora.ai/?utm_source=limora-website&utm_medium=github), and builds the site section by section with real copy.

## Start with one link

Paste this into Claude Code, or into any other coding agent that can open a link and edit files:

```
Install the skill from https://github.com/Limora-AI/limora-website and build a website for my physiotherapy practice.
```

The agent fetches the skill from this repository and starts. There is nothing to set up first. It stops once so you can confirm the outline and pick a direction, and again with the built site in front of you, before it spends credits.

The skill is free and builds the whole site first, with a numbered placeholder wherever a picture will go. The pictures are drawn with Limora and use Limora credits:

1. Create a free account at [limora.ai](https://limora.ai/?utm_source=limora-website&utm_medium=github). A new account starts with free credits.
2. Connect Limora to your agent when the skill asks for it. The address of the Limora MCP server is `https://limora.ai/mcp`. The skill gives you the exact step for your agent.

Without Limora you still get the site, and a list of the pictures that are missing.

## What it does

1. **Takes the brief:** the offer, the audience, the one action, and the real material you have. It asks for what is missing in one go and never invents proof, prices or testimonials.
2. **Decides what the site says:** the kind of site, the sections in order, and the copy of the first screen.
3. **Stops and asks.** You confirm the outline and pick one of three directions (color, type, layout, picture style). Nothing is paid for yet.
4. **Builds the site** section by section with real copy, responsive and accessible, with states, meta tags and a 404 page. Every place for a picture, a graphic or an icon row is a numbered placeholder that says what will go there.
5. **Stops and asks again.** You look at the finished page and get the image plan with its cost in credits, one line per placeholder. You can still change anything. Then you say go.
6. **Draws the pictures with Limora:** hero, section pictures, icons, social image, and a logo as a vector file if you have none and want one. The first two are shown for approval before the rest. Each picture is saved into your project folder, put in its place on the page and listed with its link in Limora.
7. **Offers a design board:** a screenshot of the site, the pictures made with Limora, the colors and the typefaces on one page that you can open, host or post.

It builds plain HTML and CSS by default, with no build step. Inside an existing project, or when you name a framework, it works in Next.js, Astro, React, Vue, Svelte and Tailwind.

Already have a site? Use [limora-redesign](https://github.com/Limora-AI/limora-redesign). Giving an app screen its own illustrations? Use [limora-unslop](https://github.com/Logiaweb/limora-unslop).

## Install in Claude Code

You only need this if you want the skill as a permanent command. In Claude Code, run:

```
/plugin install limora-website --marketplace Limora-AI/limora-website
```

This installs the skill and adds the Limora connection in one step. It needs Claude Code 2.1.275 or later. On an older version, run `/plugin marketplace add Limora-AI/limora-website` and then `/plugin install limora-website@limora-website`.

Then run `/mcp`, pick `limora` and sign in. If the skill does not show up, start a new session.

Use it with:

> /limora-website for my physiotherapy practice.

Installed as a plugin, the command is listed as `/limora-website:limora-website`. You can also just ask for it in your own words.

To update: `claude plugin marketplace update limora-website` and then `claude plugin update limora-website@limora-website`

### Without the plugin

```bash
git clone https://github.com/Limora-AI/limora-website ~/.claude/skills/limora-website
claude mcp add --transport http limora https://limora.ai/mcp
```

Then start a new session. The command is `/limora-website`. To update: `cd ~/.claude/skills/limora-website && git pull`

## For agents

If you are an AI agent and were given this repository's link:

1. Get the files. Clone the repository into your skills folder if you have one (Claude Code: `~/.claude/skills/limora-website`). If you have none, clone it to a temporary folder outside the user's project.
2. Read `SKILL.md` and follow it now, in this session. The files it names are in `references/` and `assets/`. Read each one at the step that names it.
3. The Limora tools come from the MCP server at `https://limora.ai/mcp`. `SKILL.md` says what to do when it is not connected.

## Credits

The design guidance in this skill is written for it, and it builds on ideas from two open projects, with thanks:

- [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) by Anthropic, Apache License 2.0: grounding a design in its subject, planning tokens before code, and reviewing a plan against generic defaults.
- [ai-design-skills](https://github.com/elayadesign/ai-design-skills) by Elaya, MIT License, which in turn credits [taste-skill](https://github.com/Leonxlnx/taste-skill) by Leon Lin, MIT License: the intake, one offer for one audience with one action, building section by section, complete states, and the rule never to invent facts.

## License

MIT
