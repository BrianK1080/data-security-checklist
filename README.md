# Personal Data Security Checklist (Australia)

An interactive, single-page checklist that helps people in Australia limit the damage from data breaches, scams and identity theft.

- **Plan menu in the toolbar:** choose Level 1, Levels 1 and 2, or All levels, and the plan shows straight away. "Customise items…" opens a table to add or remove individual items; the menu then shows "Custom".
- **My plan view:** the chosen items in one folder named after the plan, grouped by topic (each topic once, Level 1 items first), with Expand all and Collapse all. **All topics view:** every item by topic, with "Add to plan" buttons.
- **Details:** each item opens in place to show why it matters, how to do it, any warning (scams and traps, in red) and any limits (in amber). Items with a warning show a red Warning tag.
- **Fillable PDF:** created in the reader's browser, grouped by topic, with checkboxes that can be ticked in Adobe Reader, Edge, Chrome or Preview. Readers can choose their plan or everything, with or without explanations, contacts and the deletion letter.
- **Calendar reminders:** .ics files for credit ban extensions (day 15, then yearly), credit report checks (every 3, 6 or 12 months) and the review schedule.
- Plans and ticks are saved only in the reader's browser (localStorage). Nothing is sent anywhere, and there are no trackers or outside services.

General information only, not financial, legal or professional advice.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole page: content, design and code |
| `pdf-lib.min.js` | The library that builds the fillable PDF (loaded only when someone clicks Create PDF) |
| `pdf-lib-LICENSE.md` | pdf-lib's MIT licence; keep it alongside the library |
| `LICENSE` | This project's licences: CC BY 4.0 for the text, MIT for the code |
| `README.md` | This file |
| `PROJECT_INSTRUCTIONS.md` | Maintenance rules: content standards, workflow, yearly review |
| `HANDOVER.md` | Current state, decisions, open items |
| `CHANGELOG.md` | What changed in each version |
| `tools/test_page.py` | Automated browser check; run `python3 tools/test_page.py index.html` before publishing |

## Publish it on GitHub Pages (one-off)

1. Sign in at [github.com](https://github.com) and click **New repository**.
2. Name it, for example `data-security-checklist`. Choose **Public**. Leave **Add a README file** and **Add license** unticked (you have both). Click **Create repository**.
3. On the new repository page, click **uploading an existing file**. Drag in `index.html`, `pdf-lib.min.js`, `pdf-lib-LICENSE.md`, `LICENSE` and `README.md`, then click **Commit changes**.
4. Go to **Settings** → **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, **Branch** to `main` and folder `/ (root)`. Click **Save**.
5. Wait a minute or two, then refresh the Pages settings. Your address appears at the top, in the form `https://YOUR-USERNAME.github.io/data-security-checklist/`.

Your GitHub username appears in that address. If you'd rather not link the page to your usual GitHub identity, create a separate GitHub account for it.

## Yearly review

Things that go stale are in two places:

1. **The Latest section** in `index.html` (search for `LATEST`): dynamic-CVC banks, virtual card providers, alias services, recent breaches, privacy law, credit bureaus and myGov sign-in.
2. **Anything marked Dated** (search for `Dated`): currently the licence replacement fee table (`LICENCE_TABLE`).

Then:

- Update the date everywhere it appears (search for `December 2026`).
- Bump `VERSION` near the top of the script in `index.html`; the version shows in the page header, footer and PDF.
- Click every link in **Official websites** (the `SITES` list) and confirm each still goes to the right place.
- Upload the edited `index.html` (**Add file** → **Upload files** → **Commit changes**). The site updates within a few minutes.

## Editing items

All checklist items are in the `ITEMS` list near the bottom of `index.html`. Each one looks like this:

```js
{id:"cards-alerts", s:"cards", lvl:1, e:"easy", h:"None",
 t:"Turn on a push alert for every card transaction",
 why:"You see fraud within seconds instead of at statement time.",
 how:"In your banking app, open notifications and turn on alerts for all card transactions."},
```

| Field | Meaning |
| --- | --- |
| `id` | Unique name. Never change it once published, or readers lose their tick and plan choice for that item |
| `s` | Which topic it belongs to (an `id` from `SECTIONS`) |
| `lvl` | 1, 2 or 3 |
| `e` | Effort: `easy`, `medium` or `hard` |
| `h` | Everyday hassle once set up, a few words |
| `t` | The action |
| `why` | Why it matters (optional) |
| `how` | How to do it (optional; plain text, or HTML for lists and tables) |
| `warn` | Warning about scams or traps (optional; shown in a red box and as a tag) |
| `limits` | Limits or constraints (optional; shown in an amber box) |
| `tool` | Optional calendar button: `banIcs`, `reportIcs` or `reviewIcs` |

- To add an item, copy an existing one, give it a new `id`, and put it where it should appear in the recommended order.
- Topic titles and intro text are in `SECTIONS`. Official websites are in `SITES`.
- Text inside `"..."` can't contain a plain `"`; write `\"` instead.
- After editing, open `index.html` in your browser to check it before uploading. If the page goes blank, a comma or quote is usually missing near your change.

## Licence

- **Text** (checklist items, explanations, tables, letter template): [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Anyone may copy, share and adapt it, including commercially, if they credit "Personal Data Security Checklist (Australia)" and link to the original.
- **Code** (HTML, CSS, JavaScript, `tools/test_page.py`): MIT licence.
- **pdf-lib** keeps its own MIT licence (`pdf-lib-LICENSE.md`).

Details are in `LICENSE`.
