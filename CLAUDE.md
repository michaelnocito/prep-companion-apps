# Dev guide — Sprint games (revived 2026-12-22)

> **Revived 2026-12-22.** The root, `excel/`, `sql/` and `tableau/` pages are live games
> again (retired Dec 14, revived Dec 22 after the traffic review). The Dec 13 builds are in
> git history (commit 9af478c); the pages in `99_Archive/` only redirect to the home page.
> Visible text never says "analyst" or "free"; Gumroad links name the product, never a price. Desktop rules live in the `/* desktop layout v01 */` CSS block,
> the soft modern look in the `soft-modern` block (analyst-prep-kit/tools/soft-modern/apply.py).

Browser games for Excel, SQL and Tableau practice, live at
**https://michaelnocito.github.io/prep-companion-apps/** (GitHub Pages, static,
built from `main`). Companion games to the Analyst Prep Kit
(`github.com/michaelnocito/analyst-prep-kit`) — the Excel and
SQL sprints each mirror one kit; the Tableau sprint points at the Tableau dashboard guide, and the Tableau kit came back on 2027-01-01.

Local repo: `C:\Users\Mike\Projects\prep-companion-apps`
`ROADMAP.md` = what's next · `CHANGELOG.md` = what shipped.

## Structure

One subdirectory per skill, one self-contained `index.html` per game
(inline CSS/JS, no build step). Hub page at the root links every sprint.
`excel-sales-sprint` and `sql-sales-sprint` are archived redirect-stub
repos pointing here — don't push game changes there.

## Product identity (don't regress these)

- **One screen, one task.** Single-column layout. SQL (v1.5.0 on), Excel
  (v1.11.0 on) and Tableau (v1.15.0 on) use candy design N: max 560px, screens
  Home → question → summary (a lesson opens on its question), one main button in the
  bottom dock, long lists collapsed. No mode
  toggles, with one exception: the answer-mode switch (Blocks · Fill · Type)
  on question screens (SQL v1.13.0, Excel v1.14.0, Tableau calculated field v1.15.0, Mike's call). The pick is saved in the
  shared key `candy.answer.v1` and becomes the default everywhere. Hints sit
  above the answer so they stay visible with a phone keyboard open.
- **The story carries.** Srbina's arc runs Part 1 (Excel) → Part 2 (SQL)
  → onward. A new sprint opens with "the story so far" and links back
  with relative URLs (`../excel/`).
- **Real-tool habits.** Excel: the typed `=` is REQUIRED in formula
  answers (missing `=` gets a teaching nudge and breaks the streak); formulas
  run in the page's evaluator and are graded on the result.
  SQL: queries actually run (sql.js) and are graded on the result
  returned, not the text typed.
- **The task stays visible (Michael, 2026-12-08, said more than once).** On
  every question screen the "what do I do" text is pinned at the top
  (`.taskbar`, sticky) so it is always visible next to the answer area and the
  answer key. Never make the learner scroll back up to re-read it. Lessons
  have no separate intro screen: `teachHTML()` puts "How it works" (the story
  line and the tip) above the question, with the worked example folded under
  "Show an example".
- **The answer shows on arrival (2026-12-25).** Under 1024px wide, "How it works"
  starts as one line after the first lesson on every write or build question
  (`teachShut()`), and the answer sits above the Check bar at 500x900. `clearBar()`
  keeps a focused text box off the bar. Task text must fit Blocks, Fill and Type:
  "Write a formula", never "Type a formula".
- **No made-up percentages.** Progress shows lessons done and first-try answers only.
- **Wording rules:** glossary button is "Explain it to me" (never
  "Learn this first"; no emoji in buttons from SQL v1.5.0 on). Don't use the phrase "plain English" in UI copy
  (removed as insensitive); say "plain-language".
- Every lesson has a `why` (how it helps at work) and a `kit` entry, which shows
  the "Go deeper" link: the Excel or SQL kit, or the Tableau dashboard guide (the
  Tableau kit is retired). Write "parentheses" for ( ), and "square brackets" for [ ].

## Hub page

Candy design N (v1.16.0 on). It reads each sprint's saved data to pick the
next sprint and never writes it. `SPRINTS` in the page holds each save key
and lesson count; change them when a sprint's count changes.

## Adding a new sprint (the checklist)

1. Copy the closest existing game (`sql/index.html` is the newest) into
   a new folder named after the skill (`python/`, `tableau/`, `stats/`).
2. Re-theme title and copy; use candy design N (tokens and screen
   patterns from `sql/index.html`).
3. Write 14 lessons matched unit-for-unit to that skill's prep-kit
   curriculum, ending with a from-memory checkpoint + a written/business
   recommendation lesson.
4. Continue the story: opening "story so far" panel + link to the
   previous part; previous part's completion screen links forward.
5. Update: hub `index.html` (new sprint card, its entry in `SPRINTS`,
   the "of 3" part counts, remove from "Coming next" in About),
   `README.md` table, `ROADMAP.md`, footer links in the new game
   ("← All sprints", prep-kit kit links, GitHub link).
6. Cross-promo: point that kit's "Learn by playing" callout in
   analyst-prep-kit at the new sprint.
7. Verify: `node tools/check-syntax.js` (all pages must parse), then
   spot-check the live URL after Pages deploys.

## Versioning + workflow

Same as analyst-prep-kit: semver tags in `CHANGELOG.md` — PATCH for
bug/content-only, MINOR for visible UX, MAJOR for restructure/breaking.
`git pull --rebase` before every push. Commit messages are plain
descriptive sentences.

## No prices, ever (Michael, 2026-11-30)

Never show a price, the word "free", a cost,
"$0 minimum", "pay what you want", "paid version", Buy Me a Coffee or any
other money wording for Michael's own products. This was removed on
2026-11-20 and came back through old copy on rebuilt pages, so:

- Gumroad links name the product ("Get the SQL book on Gumroad"), with no amount.
- When you copy or rebuild a page, check its footer and book pointer for
  old price text before you commit.
- Run `node tools/check-no-prices.js` before every commit. CI runs it too
  (`.github/workflows/no-prices.yml`) and fails on any price.
- Money inside lesson content (revenue, unit_price, exam fees) is fine.

## No people drawings (Michael, 2026-12-24)

He found the old art pack too cartoonish and picked 3D objects in its place.
Use `pic(mood, size)`: a laptop on the story card, a check mark on a right
answer, a light bulb on a miss, a trophy at the end. Each unit has one object
(`UNIT_ART`, drawn by `spot(unit)`), and Home rows use `art(name)`. Art is
Fluent Emoji 3D by Microsoft (MIT): credit it in About and keep the license text with it (each page's header comment).
Character names stay in the story text.
