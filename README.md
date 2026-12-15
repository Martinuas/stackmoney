# Budgeting Tool

**A private budgeting and planning app that runs entirely in your browser.**
Live at **[moneymartin.com](https://moneymartin.com)** · Code at [github.com/Martinuas/stackmoney](https://github.com/Martinuas/stackmoney). There's no account to create, no tracking, and it works offline.

Designed and built by Martin: product design, UX, requirements, testing and AI-assisted development.

---

## Why it exists

Most budgeting apps are cluttered, and they keep your financial data on someone else's server. This one keeps everything on your own device. It's built around one habit: **budgeting takes 30 minutes a month**, as two 15-minute check-ins, one around each payday.

## What's inside

| Area | What it does |
|---|---|
| 🏠 **Home & Budget** | Shows "Left to spend" after bills that are still due, monthly limits per category, a spending breakdown and a 12-month projection |
| ➕ **Add** | Quick entry for transactions, and a **Task** mode that sends a to-do to the Backlog, this week's sprint, a project, or under another task as a step |
| ✅ **Execute** | An Agile-style weekly board: Backlog → To do → Doing → Done, with steps, blockers, costs, a weekly recap and small celebrations as you make progress |
| 📐 **Game Plan** | Separate projects, each with its own budget, spending history and task list, plus a debt payoff planner (avalanche vs. snowball) |
| ▶ **Guided tour** | A spotlight walkthrough of a 15-minute check-in, opened from Help |

**Also:** 7 languages (English, Spanish, French, Portuguese, Chinese, Vietnamese, Arabic, including right-to-left), light and dark themes, phone and computer layouts, installable as an app, and works offline.

## Privacy by design

- There's no server, account, analytics, ads or third-party scripts.
- **Enforced, not just promised:** a Content Security Policy makes the browser block every connection to other sites.
- Data is stored only in the browser's own storage (`localStorage`). Pictures are kept in IndexedDB and are never included in backups.
- Backups are text you copy and restore yourself. Restored backups are checked, so a tampered file can't run code.
- The font is built into the page, so nothing loads from elsewhere.
- **To be clear about the limits:** stored data and backups aren't encrypted. Anyone who can open your browser on your device can see the data, so keep backups somewhere only you can open.

Found a security issue? See [SECURITY.md](SECURITY.md) to report it privately.

## Engineering notes

- **Single file:** the whole app is `index.html`. `sw.js` adds offline caching.
- **Safe upgrades:** every change to how data is stored migrates older data automatically, across 150+ releases.
- **Tested before every release:** phone held upright, phone held sideways, and computer, using automated browser tests.
- **Readable code:** `CODE_GUIDE.md` and the table of contents at the top of the script explain how the code is organized.

## Try it or run it yourself

- **Use it:** open [moneymartin.com](https://moneymartin.com). To install it, use Share → Add to Home Screen on iPhone, or menu → Install app on Android or desktop Chrome.
- **Run it locally:** download the repository and open `index.html`, or serve the folder with any static server (for example `python3 -m http.server`).
- **Host your own copy:** GitHub Pages, Netlify and Cloudflare Pages all work with no build step. Publish the repository root.

When updating, bump the `CACHE` name in `sw.js` (for example `stackmoney-v160` → `stackmoney-v161`) so installed copies refresh.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Offline support |
| `manifest.webmanifest`, `icon*` | Lets it be installed as an app |
| `CODE_GUIDE.md` | A tour of the code |
| `LICENSE` | MIT License |
| `SECURITY.md` | How to report a security issue, and how the app protects data |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## Good to know

- Data lives in one browser on one device, and phone and computer don't sync. Use backups to move data between them.
- Clearing browser data erases the budget, so back up regularly. Safari can remove data for sites you haven't opened in a long time, unless the app is added to the Home Screen.
- Keep real account numbers and passwords out of the app. It only needs balances and amounts.

## License

Released under the [MIT License](LICENSE). You're free to use, change and share it.

Font: Inter by Rasmus Andersson, used under the SIL Open Font License 1.1 (https://rsms.me/inter).
