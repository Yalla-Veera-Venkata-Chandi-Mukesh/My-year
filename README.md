# The Year — a 365-day habit tracker

A single-file, no-dependency habit tracker for one full year (1 Jul 2026 → 30 Jun 2027).
Built around one idea: **show up, don't break the chain.** Consistency beats intensity.

It's one `index.html` file. No build step, no server, no accounts. Open it and go.

![Built with HTML, CSS, and vanilla JS](https://img.shields.io/badge/stack-vanilla%20JS-1E6B4D)

## Features

- **Daily check-in** — one tap to mark each habit done for today.
- **The chain** — a full-year contribution grid per habit. Filled = showed up, faint outline = missed, dotted = rest day.
- **Custom habits** — add your own with flexible schedules (every day, Mon–Sat, weekdays, or any custom days). Edit or delete anytime.
- **Overall momentum** — one 0–100 score across every habit (last 14 days) so you can read your form at a glance.
- **Never miss twice** — a gentle alert when you've missed your last session, and a louder one if a streak actually breaks.
- **Milestone badges** — 7 / 30 / 100 / 365-day streaks light up as you reach them.
- **Notes on a day** — tap any day to record *why* you crushed it or missed it. Notes are flagged in the grid so patterns surface.
- **Weekly review** — a Sunday prompt: what worked, what to fix. Saved per week, browsable back through the year.
- **Backup & restore** — export everything to a JSON file and import it on another device or after clearing your browser.

## Use it

**Locally:** download the repo and open `index.html` in any modern browser. That's it.

**Hosted (recommended):** deploy to GitHub Pages (steps below) and open the URL on your phone and laptop.

## Where your data lives

Everything is stored **locally in your browser** — there's no backend, nothing leaves your device.

- Inside the Claude artifact sandbox it uses Claude's built-in storage.
- Anywhere else (GitHub Pages, local file, any host) it falls back to the browser's `localStorage`.

Because storage is per-browser, your phone and laptop keep **separate** copies. To move data between
them, use **Export backup** on one device and **Restore from file** on the other. Don't use private/incognito
windows for daily tracking — they forget everything on close.

## Deploy to GitHub Pages

1. Create the repo and push (see below).
2. On GitHub: **Settings → Pages → Build and deployment → Deploy from a branch**.
3. Set branch to `main` and folder to `/ (root)`, then **Save**.
4. Your tracker goes live at `https://<your-username>.github.io/the-year/` within a minute or two.

## Create the repo

Using the GitHub CLI:

```bash
cd the-year
git init
git add .
git commit -m "The Year: 365-day habit tracker"
gh repo create the-year --public --source=. --push
```

Or with a repo you made on github.com first:

```bash
cd the-year
git init
git add .
git commit -m "The Year: 365-day habit tracker"
git branch -M main
git remote add origin https://github.com/<your-username>/the-year.git
git push -u origin main
```

## Tech

Plain HTML, CSS, and vanilla JavaScript. Fonts (Space Grotesk + Inter) load from Google Fonts;
remove those two `<link>` tags if you want it to run fully offline. No frameworks, no tracking.

## License

MIT — see [LICENSE](LICENSE). Yours to fork, change, and make your own.
