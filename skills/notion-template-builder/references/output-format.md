# Output format (in this order)

1. Summary: what it is, who it is for, 2 sentences.
2. Assumptions (only if the user left gaps).
3. Databases: for each, a table with columns: Property | Type | Options or settings | Why.
4. Relations and rollups: list each relation (both sides) and each rollup (relation, property, calculation).
5. Formulas: for each, name, returns (number, text, date, boolean), formula, plain explanation.
6. Views: for each, name, type, filter, sort, group, visible properties.
7. Dashboard layout: top to bottom list.
8. Demo data: 5 to 8 sample rows per main database (clearly fake).
9. Build checklist: numbered steps in a sensible order (create databases, add properties, add relations, rollups, formulas, views, dashboard, demo data, test).
10. Things to check in your own Notion: formula tests, plan limits, anything the AI could not create.
