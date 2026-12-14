# Analyst Sprint (retired)

**Retired on December 14, 2026.** The Excel and SQL Sprints are now part of the
Skill by Skill kits, and the Sprint home page and the Tableau Sprint are archived.

| Old address | Now goes to |
|---|---|
| `/prep-companion-apps/` (Sprint home) | [Skill by Skill](https://michaelnocito.github.io/analyst-prep-kit/) |
| `/prep-companion-apps/excel/` | [Skill by Skill Excel kit](https://michaelnocito.github.io/analyst-prep-kit/excel/) |
| `/prep-companion-apps/sql/` | [Skill by Skill SQL kit](https://michaelnocito.github.io/analyst-prep-kit/sql/) |
| `/prep-companion-apps/tableau/` | [Skill by Skill](https://michaelnocito.github.io/analyst-prep-kit/) |

The last versions of all four pages are kept, unchanged apart from a `noindex`
tag, in `99_Archive/` (same folder layout, so their links to each other still work).
Nothing was deleted.

---

# Analyst Sprint

**Learn data-analyst skills by playing — coach Srbina from sales rep to analyst, one small task at a time.**

A family of free, browser-based games for people starting out in data analytics. Each sprint is 14 bite-size lessons in one skill, with a story that carries from game to game. No install. No account. Just open it and play.

→ **[Play live](https://michaelnocito.github.io/prep-companion-apps/)**

| Sprint | Story | Play |
|---|---|---|
| **Excel Analyst Sprint** | Part 1 — Srbina has a spreadsheet, a list of leads, and a big conversation coming up | [Play →](https://michaelnocito.github.io/prep-companion-apps/excel/) |
| **SQL Analyst Sprint** | Part 2 — the lead data outgrew the spreadsheet and moved to a real database | [Play →](https://michaelnocito.github.io/prep-companion-apps/sql/) |
| **Tableau Analyst Sprint** | Part 3 — the numbers are right, but the room can't read a result grid; make the data seen | [Play →](https://michaelnocito.github.io/prep-companion-apps/tableau/) |
| Python · Stats | Coming next | — |

---

## How it works

- Open a sprint in any browser
- Read the one task on screen — one screen, one task, zero clutter
- Type a real formula, run a real SQL query (queries actually run, against an in-browser SQLite database powered by [sql.js](https://sql.js.org/)), or place fields on Tableau-style shelves to build a real chart
- Get instant feedback, earn achievements, build a 🔥 first-try streak
- Stuck? Tap **Explain it to me** for a plain-language breakdown

Every lesson says why it matters on the job.

---

## Part of the Analyst Prep Kit family

Each sprint mirrors a kit in the **[Analyst Prep Kit](https://michaelnocito.github.io/analyst-prep-kit/)**, unit for unit, and every lesson links to its matching prep-kit lesson for going deeper:

- Excel Analyst Sprint ↔ [Excel Prep Kit](https://michaelnocito.github.io/analyst-prep-kit/excel/)
- SQL Analyst Sprint ↔ [SQL Prep Kit](https://michaelnocito.github.io/analyst-prep-kit/sql/)
- Tableau Analyst Sprint ↔ [Tableau Prep Kit](https://michaelnocito.github.io/analyst-prep-kit/tableau/)

The sprints are the warm-up; the prep kit is the full course — Excel, SQL, Python, Tableau, Power BI, Stats, Chart Literacy, Forecasting, Interview prep, a week-1 job simulator, and a cross-subject final exam. All free, all in the browser.

---

## Repo layout

```
prep-companion-apps/
  index.html             ← hub page: next sprint, progress, links
  excel/index.html       ← Excel Analyst Sprint (self-contained, no build step)
  sql/index.html         ← SQL Analyst Sprint (self-contained, sql.js via CDN)
  tableau/index.html     ← Tableau Analyst Sprint (self-contained, tap-to-shelf viz builder)
  tools/check-syntax.js  ← dev check: node tools/check-syntax.js
  CHANGELOG.md           ← what shipped
  ROADMAP.md             ← what's next
```

Each game is a single self-contained `index.html` — CSS, JS, and content inline. Adding a new sprint means adding one new folder.

---

## Beta — feedback genuinely welcome

This is a beta. It works, it's playable, and it's already teaching things — but there's more to build.

If you play it and something feels off, too hard, too easy, unclear, or missing — **open an issue or drop a comment.** I'm building this in the open and I'd love to develop it alongside people who are actually learning.

**Want to contribute?** PRs are open. Ideas are welcome. If you're learning these tools yourself, you're exactly the right person to help improve this.

---

**→ [prep-companion-apps](https://github.com/michaelnocito/prep-companion-apps)** &nbsp;·&nbsp; HTML · JavaScript · sql.js · SVG
