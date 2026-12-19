# ai-micro-drama

A Claude skill that takes you from an idea to a posted vertical AI micro-drama series made with Grok Imagine: genre research, titles, a series bible, character and location reference images, shot plans, copy-ready video prompts, an edit checklist and an upload package.

## What's inside

```
ai-micro-drama/
└── SKILL.md    # the whole workflow: production spec, 8 stages, prompt templates, story rules
```

The skill works one stage per reply and stops for your approval before anything that spends generation credits.

## Install

**Any agent (skills CLI, listed on [skills.sh](https://skills.sh)):**

```bash
npx skills add aimwear23/ai-micro-drama
```

**Claude apps (claude.ai / desktop):** zip the `ai-micro-drama` folder, then add it under Settings → Capabilities → Skills.

**Claude Code:** copy the folder into `~/.claude/skills/` (personal) or `.claude/skills/` in a project:

```bash
git clone https://github.com/aimwear23/ai-micro-drama.git ~/.claude/skills/ai-micro-drama
```

## Try it

- "Which micro-drama genres are doing well right now? Pick one for me."
- "Give me 5 titles for a revenge drama about a cleaner who inherits the company."
- "Write the series bible for 'The Maid Owns the Tower'."
- "Make the shot plan and Grok Imagine prompts for episode 1."

## Production spec

Vertical 9:16, 720p, native audio, 15-second clips, 8 clips per 2-minute episode and 3 episodes per series by default. Every clip uses reference images so faces, wardrobe and sets stay consistent.

## Principles

All characters are original and fictional: no real people, celebrities, existing franchises or brand logos. Every upload carries the platform's AI-generated content label, and each series is a distinct story with its own cast.

## License

MIT
