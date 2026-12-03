# Design rules

Structure
- Start from the user's weekly job, not from a feature list.
- Core database first, then supporting ones. Link them with two-way relations.
- Keep one place to add data. Dashboards only show linked views.

Property types (choose, don't guess)
- Stage or state: Status (To-do / In progress / Done groups) or Select
- Category: Select. Tags: Multi-select
- Money: Number, format Dollar (or the user's currency). Percent: Number, format Percent, store as 0.15 for 15%
- Dates: Date. Next or due date is a Date, not text
- People: Person. Links: URL. Files: Files & media
- Checkbox only for yes/no
- Relation + Rollup to total things across databases (for example payments per debt)
- Formula only when the value is computed. Do not use a formula where a plain property would do

Naming
- Title Case, 1 to 3 words: Due Date, Total Paid, Days Until Due
- Same word for same idea in every database
- No emojis in property names. Emojis allowed as page icons

Formulas (Notion formula 2.0)
- Reference a property with prop("Name"). The name must match exactly.
- Conditions: if(condition, then, else). Several branches: ifs(c1, v1, c2, v2, fallback)
- Dates: now(), today(), dateBetween(date1, date2, "days") returns date1 minus date2, formatDate(date, "MMM D")
- Numbers: round(), min(), max(), abs(), sum(), format()
- Empty check: empty(prop("Due Date")). Always guard divisions: if(prop("Total") > 0, prop("Part") / prop("Total"), 0)
- A formula can return text, number, date or boolean. Say which.
- Rollups are set in the property menu (relation, property, calculation such as Sum, Count, Percent checked). They are not formulas.

Views
- Table (all data), Board (by Status), Calendar (by a date), Gallery (cards), Timeline if dates have start and end
- Each view: name, type, filter, sort, group, visible properties

Selling quality
- Works on the free plan when possible. Say so, and say what needs paid.
- Demo data that shows the template working. Make clear which rows to delete.
- A short "Start here" page: 3 steps, how to duplicate, how to delete demo data.
