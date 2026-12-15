# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-12-15: Adding interactive report filters

- **Asked:** "Read AGENTS.md first. My report page is already on main. Create filters for campus area or city, year, number of bedrooms, and price range. Key numbers, such as the median sale price and the number of sales, are shown and update automatically when the filters change. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added an interactive summary panel with campus/city, sale year, exact bedroom count and inclusive price-range filters, plus computed median sale price and matching sale count. Updated the README with the panel's price rules.
- **Checked or changed:** Confirmed the inline JavaScript parses, checked whitespace, and computed the default population from the CSV: 35,371 valid-price sales with a $410,000 median and six without a sale date. I initially considered including years from date-shaped text alone; checking the existing Q9 logic showed it also requires parseable dates, so the new year choices use that stricter check. Browser preview was not run because starting a local server was declined.
