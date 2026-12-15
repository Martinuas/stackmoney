# Budgeting Tool: code guide

This guide is for reading `index.html`, the whole app. Open it next to the file and use your editor's search.

## 1. How the file is laid out

| Part | Search for | What's there |
|---|---|---|
| Table of contents | `BUDGETING TOOL (moneymartin.com)` | A map of the whole file, at the very top |
| §1 Styles | `§1 STYLES` | All the CSS, grouped by screen. Each group starts with a `/* ===== ... ===== */` header |
| §2 Screens | `§2 SCREENS` | The HTML. Every screen is in the page at once; CSS shows the right one |
| §3 App script | `§3 APP SCRIPT` | All the JavaScript, one section per feature |

Every section header has the form `===== NAME =====`, so searching for `=====` steps through them in order.

## 2. The five ideas that explain most of the code

**1. One data object.** Everything you type lives in one JavaScript object called `S`. `save()` writes it to the browser's localStorage under the key `stackmoney.v1`. Nothing is sent to a server.

**2. Change, save, re-draw.** Almost every feature follows the same three steps:

```js
S.goals.push({id: gid(), t: "Trip", g: 500, b: 0});   // 1. change the data
save();                  // 2. store it
renderGoal();            // 3. re-draw that part of the screen from S
```

Functions named `render...()` turn data into HTML. They don't change data.

**3. One page, many screens.** There is no page navigation. The `<body>` tag gets an attribute (`data-tab` on phones, `data-view` on computers), and CSS rules like `body[data-tab=add] #addc{display:block}` (show the Add form on the phone's Add tab) decide what's visible.

**4. Every word is translated.** The object `T` holds each piece of text as `key: [en, es, fr, pt, zh, vi, ar]`.
- In HTML: `<span data-t="tabHome">Home</span>`. `applyLang()` swaps the text.
- In JavaScript: `tr("dpPaid", {d: "Mar 2028"})` returns `"Paid off Mar 2028"`.

**5. Events are listened for once, high up.** Instead of a listener on every button, the code listens on a whole section and checks which button was tapped:

```js
$("bdc").addEventListener("click", e => {
  const b = e.target.closest("button");   // which button?
  if (b.dataset.bdgo) { ... }             // data-bdgo="id" means "move this task"
});
```

When you see `data-something="..."` in HTML, search for `dataset.something` to find what it does.

## 3. The data (`S`)

| Key | What it holds |
|---|---|
| `acc.bank`, `acc.debt`, `acc.save` | Account rows: `n` name, `a` balance. Debts also have `m` minimum and `x` due text, plus the planner fields `apr`, `dd` (due day), `ex` (extra), `dpIn` (in the plan) |
| `tx` | Transactions by month: `{"2026-12": [{v vendor, a amount, cat, acct, d date, n note, goal}]}` |
| `cats` | Your category names |
| `caps` | Monthly budget limit per category |
| `goals` | Savings goals `{id, t name, g goal amount, b saved}` |
| `notes` | Sticky notes |
| `todo.groc` | Grocery list |
| `board` | The weekly sprint. Tasks with `st` column, `p` tag, `blk` blocked, `sub` steps |
| `proj` | Game Plan project: budget, items, transactions |
| `fut` | Projection scenarios |
| `dpl` | Debt planner settings and custom debts |
| `ui` | Settings and which sections are folded |

**When the data shape changes,** old saved data gets upgraded in `ensureUI()` and the `...Norm()` functions (`goalsNorm`, `bdNorm`, `dpNorm`). They fill in missing pieces so older data never breaks.

## 4. Prefixes: what the short names mean

| Prefix | Feature | Prefix | Feature |
|---|---|---|---|
| `acc` | Accounts | `bd` | Sprint board (Execute) |
| `nw` | Net worth | `td`, `gr` | To-do / groceries |
| `cap` | Monthly budgets | `pj` | Game Plan project |
| `lts` | Left to spend | `tl` | Timeline |
| `bc` | Transaction Breakdown | `dp` | Debt payoff planner |
| `lg` | Transactions list (log) | `fu`, `sc`, `fc` | Projection (future, scenarios, chart) |
| `g`, `goal` | Savings goals | `pf`, `pic` | Pictures |
| `rx` | Goal stick figure | `bk` | Backup & restore |
| `tg` | Tab guides (💡) | `fw` | First-visit welcome screen |
| `wl` | Welcome page (computer) | `tsz` | Text size |
| `PHQ` / `DKQ` | Phone / computer layout test | `$` | `document.getElementById` |

## 5. Tracing a feature, worked example

**Question:** what happens when you tap ✓ Done on a sprint task?

1. Find the button text. Search `T` for `"✓ Done"`. The key is `bdFin`.
2. Search for `"bdFin"`. In `bdItem()` the button is built with `data-bdgo="id" data-to="done"`.
3. Search for `d.bdgo`. The click handler calls `bdSet(x, d.to)`.
4. Read `bdSet()`. It sets the column and checks off the task's steps, marking them `ad` so Undo can restore them.
5. The handler ends with `save(); renderBoard()`: idea 2 in action.

The same four moves work for any feature: text → key → `data-` attribute → handler.

## 6. A good reading order

1. The table of contents at the top of the file.
2. **DATA** (`===== DATA =====`): `fresh()`, `save()`, `ensureUI()`.
3. **LANGUAGES**: `tr()` and `applyLang()`. Short, and used everywhere.
4. **ACCOUNTS & NET WORTH**: `renderAcc()` and `totals()`. A small, complete render cycle.
5. **EXECUTE: THIS WEEK'S SPRINT**. A full feature: data shape, rendering, events, steps.
6. **GAME PLAN: DEBT PAYOFF PLANNER**. `dpSim()` is a clear example of a calculation kept separate from drawing.
7. **STARTUP**, at the bottom: how everything gets wired up when the page loads.

## 7. Small exercises

- Change the default try-more amounts (`DPTR`) from `[50,100,250,500]` to your own numbers.
- Add a new Help section: add a title key and a text key to `T` (7 translations each), then add `["name", "titleKey", "textKey"]` to the `HELP` list.
- Find where the sprint decides a new week has started (`bdRoll`), and read how unfinished tasks roll over.

## 8. The other files

- `sw.js`: the offline cache. Change its `CACHE` name on every release so phones fetch the new version.
- `manifest.webmanifest` and the icons: what the app looks like when installed on a phone's home screen.
