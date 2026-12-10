# KukuTrack — Layer Flock Manager

An offline Android app for managing a layer flock from day-old chicks to point of lay and beyond. No Play Store, no accounts, no internet needed after installation.

**Live site:** https://alpharamloaded-hue.github.io/kukutrack/

## Money first

The home screen starts with **total money spent**, listed clearly as feed, vaccines, medicines, others (and chicks when a chick cost exists), then money in and profit. The live-bird summary follows, with the one-tap actions (add feed, bird died, other cost, eggs). The app's main job is keeping the money records straight.

Four tabs stay within thumb reach: **Home, Feed, Eggs, Health**. A green **🌾 Add feed** pill floats above the tab bar on every screen. The flock page, costs, reports and settings open from Home, the ⋮ menu and the settings gear.

## Install on your phone

1. Open the link above in **Chrome** on the phone.
2. Tap the **⋮** menu → **Install app** (or **Add to Home screen**).
3. KukuTrack now opens from your home screen, fully offline.

## One flock at a time

KukuTrack is built for a single flock so the numbers can never be confused. A new flock can only be started from **Settings → Advanced**, and it asks for confirmation.

On first run the app opens with the farm's own figures already entered (300 chicks arrived 04 Nov 2026, 20 lost in week one, chick mash, and the week 1-3 vaccines that were actually given). Edit or delete any of it — it is only a starting point.

## Made for farmers who do not read easily

- **Big buttons and pictures** (on by default): one tap per record, large targets, emoji beside every field and every action.
- **No typing where it can be avoided** — numbers use − / + steppers, feed prices are one-tap chips of prices you used before, dates default to today.
- **Spoken confirmations** — each save is confirmed out loud (Swahili voice when the phone has one, otherwise English), while the screen shows a short message with an **UNDO**.
- **Picture confirmations** — deleting or erasing asks with two huge buttons ("Yes, delete" / "No, keep it") instead of a small system dialog, and a 9-second **UNDO** follows every delete.

Big buttons and pictures are on by default and can be switched off in **Settings → Easier to use**.
## What it does

- **Home** — total spend with a per-cost breakdown, money in, profit, live birds, age, feed today, eggs today, urgent alerts and the latest records.
- **Feed page** — recommended grams per bird per day, kg for the whole flock, feed type for the stage, how long one 70 kg bag lasts, all feed bought, bags, average price per kg and the feeding guide.
- **Flock & mortality** — number of chicks, live count, every death recorded with date, count, cause and notes; mortality % and cause breakdown.
- **Age tracking** — one clear age (e.g. **5 weeks 1 day**, or days for very young chicks), growth stage, point-of-lay countdown, milestones and age at first egg.
- **Costs** — chicks, feed (bags or kg), vaccines, medication and other expenses. The total-cost card lists each category in **KSh** (feed, vaccines, medicines, others), plus total spend and cost per live bird.
- **Feed guide** — tells the farmer how many **grams per bird per day** at the flock's current age, the **kg for the whole flock**, and how long one 70 kg bag lasts. It updates by itself as the birds grow, when birds die, or when the flock is edited.
- **Vaccinations** — Kenya / East Africa layer programme pre-loaded (Marek's, Newcastle, Gumboro, Fowl Pox, IB, deworming, killed boosters), due/overdue status and cost per dose. The schedule is editable. Hatchery vaccines such as Marek's are switched off by default so they never show as overdue.
- **Health** — medication log with withdrawal periods, outbreak alerts when deaths rise, and a stage-by-stage care guide that follows the flock's age.
- **Eggs & profit** — daily collection recorded in **trays** (30 eggs, adjustable), % lay, egg sales, revenue, cost per egg, break-even eggs and profit.
- **Reports** — charts, category totals, per-bird numbers, CSV exports and a print/PDF summary.

## Your data

All records are stored **on the phone only** (browser storage). Nothing is uploaded.

Export a backup regularly: **⋮ → Export backup**. That writes a `.json` file you can send to yourself on WhatsApp, Drive or email. Restore it with **⋮ → Restore backup**.

> Clearing Chrome's browsing data will delete the app's records. Keep a backup.

## Updating the app

Push a change to `main`; GitHub Pages redeploys automatically. Pages are network-first, so when the phone has internet the newest build loads on the next open and older cached copies are replaced. A new service worker also reopens the app once by itself. To force it immediately, open **Settings → About → Check for updates** (your records are kept). Bump `CACHE` in `sw.js` for every published change.

## For developers

| Path | Purpose |
| --- | --- |
| `index.html` | The whole app (HTML, CSS, JS inline, no dependencies) |
| `manifest.webmanifest` | Install metadata |
| `sw.js` | Offline cache |
| `icons/` | App icons |
| `src/` and `tools/` | Build sources and local tests (not published) |

Local test: `node tools/serve.js` then open `http://localhost:8899/`.
Build: `node tools/build.js` joins `src/01-head.html` + `src/02-core.js` + `src/03-views.js` + `src/04-views2.js` + `src/05-app.js` into the single-file `index.html`.
Checks: `node tools/check.js` (JS syntax) and `node tools/selftest.js` (calculations).
