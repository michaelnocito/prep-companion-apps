# Sprint games

**Practice Excel, SQL and Tableau one small task at a time.** Three browser games with one
story: you coach Srbina, a sales rep, as her lead list grows from a spreadsheet to a database
to a chart the room can read. Each game has 14 short lessons.

| Page | Story | Address |
|---|---|---|
| Sprint games home | Picks up where you left off | https://michaelnocito.github.io/prep-companion-apps/ |
| Excel Sprint (Part 1) | A lead sheet and a big conversation coming up | https://michaelnocito.github.io/prep-companion-apps/excel/ |
| SQL Sprint (Part 2) | The leads outgrew the sheet and moved to a database | https://michaelnocito.github.io/prep-companion-apps/sql/ |
| Tableau Sprint (Part 3) | The numbers are right, now show the room | https://michaelnocito.github.io/prep-companion-apps/tableau/ |

## How it works

- Open a sprint in any browser. Nothing to install.
- Each lesson opens on its question, with the idea in two short lines above it. A worked
  example is one tap away where a lesson has one.
- Type a real formula, run a real SQL query (it runs in your browser on
  [sql.js](https://sql.js.org/)), or place fields on Tableau-style shelves to build a chart.
- Instant feedback says what to look at next. Tap **Explain it to me** for more help.
- Progress is saved in your browser: lessons done and first-try answers.

## Go deeper

These links go to [Skill by Skill](https://michaelnocito.github.io/analyst-prep-kit/):

- Excel Sprint: [Excel kit](https://michaelnocito.github.io/analyst-prep-kit/excel/), 78 short lessons
- SQL Sprint: [SQL kit](https://michaelnocito.github.io/analyst-prep-kit/sql/), 78 short lessons, and the
  [SQL Drill](https://michaelnocito.github.io/analyst-prep-kit/drill/)
- Tableau Sprint: [Build a Tableau dashboard](https://michaelnocito.github.io/analyst-prep-kit/guides/build-a-tableau-dashboard/), a guide

## Repo layout

```
prep-companion-apps/
  index.html             home page: next sprint, progress, links
  excel/index.html       Excel Sprint
  sql/index.html         SQL Sprint (sql.js from a CDN)
  tableau/index.html     Tableau Sprint
  social/                link preview pictures
  tools/                 checks: node tools/check-syntax.js, node tools/check-no-prices.js
  99_Archive/            old addresses, now redirects to the home page
  CHANGELOG.md           what shipped
```

Each game is one self-contained `index.html`, with no build step.

## Feedback

Something unclear or wrong? [Open an issue](https://github.com/michaelnocito/prep-companion-apps/issues).

Pictures: Fluent Emoji 3D by Microsoft (MIT license).
