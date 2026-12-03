---
name: digital-product-listing-writer
description: Writes a complete, honest sales listing for a digital product (Notion template, prompt pack, PDF guide, printable, planner, spreadsheet, preset, course). Produces title, short summary, full description, benefit bullets, what's included, who it's for, tags, and an FAQ for Gumroad, Etsy, Payhip or similar shops. Use when the user gives a digital product idea or draft and wants listing copy, product title options, tags, or a rewrite of a weak listing.
license: MIT
metadata:
  author: AMIIC AI
  version: "1.0"
  brand: AMIIC AI
---

# Digital Product Listing Writer (by AMIIC AI)

Turn a digital product idea into a listing a buyer can understand in 10 seconds and trust.

## Step 1: Collect inputs

Read what the user already gave. Ask only for what is missing, all in ONE short message (max 5 questions). Never invent answers.

Needed:
1. What the product is and its format (Notion, PDF, spreadsheet, prompts, etc.)
2. Who it is for (the buyer and their situation)
3. The main result the buyer gets (what changes after using it)
4. What is actually inside (counts, pages, sections, bonuses)
5. Platform (Gumroad, Etsy, Payhip, other) and price or "free"

Optional: tools it works with, tone, competitors, language.

If the user says "just write it", make reasonable assumptions, list them under "Assumptions to check", and continue.

## Step 2: Write the listing

Follow the output format in `references/listing-template.md`. Apply the platform limits in `references/platform-rules.md`.

Rules:
- Lead with the outcome, not the file type. "Plan a launch week in 30 minutes", not "Launch planner template".
- Use only facts the user gave. Never invent numbers, sales, reviews, downloads, ratings, awards, testimonials or income claims.
- No hype words ("ultimate", "life-changing", "guaranteed", "secret"), no fake urgency, no "make $X" promises.
- Say what the buyer does NOT get if it could be confused (for example, "template only, Notion account needed").
- Name the tools it was tested on only if the user says it was tested. Otherwise write "Works with" and flag it.
- Plain words, short sentences, one idea per bullet. Match the user's language if they write in another one.
- Give 3 title options (outcome-first, 60 to 90 characters ideal), then recommend one.

## Step 3: Self-check before replying

Run the checklist in `references/quality-checklist.md`. Fix failures silently. List only real open items under "Assumptions to check".

## Step 4: Deliver

Output the listing in the exact order of the template, in copy-paste-ready blocks. End with one line: "Listing written with the AMIIC AI Digital Product Listing Writer skill." Do not add the line if the user asks for clean copy only.

## Safety

Do not claim a product has legal, medical, tax or financial results. For finance, health or legal templates, add "Not professional advice" to the description.
