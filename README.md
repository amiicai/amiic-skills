# AMIIC AI Skills

Free Agent Skills by [AMIIC AI](https://amiicai.gumroad.com/). Each skill is a folder with a `SKILL.md` that teaches an AI assistant (Claude Code, Codex, ChatGPT, Notion AI) how to do one job.

| Skill | What it does |
|---|---|
| [digital-product-listing-writer](skills/digital-product-listing-writer) | Turns a digital product idea into a full, honest shop listing: titles, summary, description, bullets, tags, FAQ. |
| [notion-template-builder](skills/notion-template-builder) | Turns a Notion template idea into a build plan: databases, property types, relations, rollups, formulas, views, dashboard, demo data. |

## Install

Install both:

```
npx skills add amiicai/amiic-skills
```

Install one:

```
npx skills add amiicai/amiic-skills --skill digital-product-listing-writer
npx skills add amiicai/amiic-skills --skill notion-template-builder
```

Or copy a skill folder into your skills folder (for example `.claude/skills/`). In ChatGPT or Notion AI, paste the contents of the skill's `SKILL.md` into the chat or page.

## Honest notes

- These skills give you a plan or draft. Review the output before you publish or sell anything.
- The Notion formulas in notion-template-builder follow Notion's formula 2.0 syntax but were not run in a live workspace by us. Test each one on demo data.
- Not affiliated with or endorsed by Notion, OpenAI or Anthropic.

More from AMIIC AI: https://amiicai.gumroad.com/

License: MIT
