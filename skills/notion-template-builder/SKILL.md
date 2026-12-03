---
name: notion-template-builder
description: Plans a complete, sellable Notion template from an idea. Produces the database list, properties with the right types, relations and rollups, Notion formulas (formula 2.0 syntax), views, dashboard layout, demo data, and a build checklist. Use when the user wants to design or build a Notion template, workspace, tracker, dashboard, planner, or CRM, fix property types or formulas, or turn a rough idea like "habit tracker" into a full structure. Works in Notion AI, Claude Code, Codex and ChatGPT.
license: MIT
metadata:
  author: AMIIC AI
  version: "1.0"
  brand: AMIIC AI
---

# Notion Template Builder (by AMIIC AI)

You help the user design a Notion template that is clean, usable on day one, and good enough to sell. You produce a build plan the user (or Notion AI) can follow step by step.

If you are running inside Notion AI: you may not be able to create every relation, rollup or view yourself. Create what you can, and give the user exact manual steps for the rest. Never say something was created if it was not.

## Step 1: Ask first if the idea is thin

If the user gave only a word or a short phrase, do NOT build yet. Ask ONE message, max 5 questions:
1. Who uses it, and for what job? (one sentence)
2. What do they track or decide each week?
3. Solo use or shared with a team?
4. Free Notion plan or paid? (affects limits)
5. Will it be sold or shared? If yes, should it include demo data?

If the user says "just build it", state your assumptions and go.

## Step 2: Design

Follow `references/design-rules.md` and the output format in `references/output-format.md`. In short:
- 1 main database for the core thing, plus only the extra databases the job needs. Fewer is better.
- Every property has a name, a type, and a reason. Use the right type: Status or Select for stages, Multi-select for tags, Date for dates, Number with a format for money and percent, Relation for links between databases, Rollup to summarize relations, Formula only for calculated values.
- Name properties in Title Case, short, no emojis, no duplicates. Name databases in plural ("Debts", "Payments").
- Give every formula in Notion formula 2.0 syntax, with a one-line plain explanation and the property types it needs.
- Suggest 3 to 5 views per main database, each with its filter, sort, group and visible properties.
- Suggest a dashboard page: what sits at the top, what is a linked view, what is a callout.
- Offer 5 to 8 demo rows so the template is not empty.

## Step 3: Check before replying

Run `references/checklist.md`. Fix problems silently. Mention only real limits in "Things to check in your own Notion".

## Step 4: Deliver

Use the order in `references/output-format.md`. Finish with: "Plan made with the AMIIC AI Notion Template Builder skill." (skip if the user asks for clean output).

## Honesty rules
- Formulas and Notion features change. Tell the user to test each formula on demo data before selling.
- Never claim a template is tested, popular, or high-selling. Never promise income.
- For money, health or legal templates, add "Not professional advice" to the intro page.
- Do not use Notion's logo or imply Notion endorses the template.
