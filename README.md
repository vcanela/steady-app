# Steady

Pace a book or workbook to a deadline, plus a weekly chores checklist. A single HTML file, no frameworks, no build step; installed on an iPhone as a home screen web app.

Live: https://vcanela.github.io/steady-app/

## How the numbers work

- **Position** is the last page finished. A task runs from its first page to its last page.
- **Days left** includes today; the deadline means "finished by the end of that day".
- **Rest days** are a budget per task. The rate assumes every remaining rest day will be used, so taking one never raises the rate; unused rest days mean finishing early.
- **Today's target** is fixed from the position at the start of the day:
  `ceil(pages left this morning / planned working days left)`.
- **From tomorrow** assumes today's target is met, so it only drops when the student goes beyond it.
- **The ghost** 👻 on the bar: where the original plan (a steady rate per working day) had the student this morning. It jumps forward one day's worth each morning, except after a rest day. The lead is shown in pages or days; colour is green when ahead, teal when level, amber when caught.
- **Going beyond the target**: once today's target is met, the message may suggest a few extra pages to hold or build the lead. Never more than 1.5× the day's target in total, and nothing once the student is 3 days ahead. Lead milestones (1 and 3 days, measured after the ghost's next move) are celebrated once per task.
- **Missed days**: when the app was not opened, the next launch asks whether those days were rest days.
- **Fresh start** (⋯ menu; also a link under the bar when the ghost is 2+ days ahead, and a button on overdue tasks): starts a new plan from today. `created` and `pos0` move to today and the current page, so the ghost is level again; unused rest days carry over, and the deadline can be moved in the same sheet, which previews the daily rate either way. Pages, history (kept via `t.origin`) and earned celebrations stay. Rest-day counts only include rests within the current plan (`planRests`).
- **History** (the "History ›" link on each card): pages read per day, newest first, with that day's target as a tick and gold bars on days it was met. Pages per day come from the end-of-day positions in `t.history`; each day's target is recorded in `t.targets` as it is shown, because past targets can't be rebuilt later.

All of this lives in `stats()` in `index.html`.

## Habit helpers

- **One-tap log**: "✓ Read 9" on each card logs exactly what's left of today's target; "Log" opens the full sheet.
- **Undo**: every log's toast offers Undo for 5 seconds (it restores a snapshot of the whole task). Opening a sheet clears any toast.
- **When will you do it?**: an optional plan per task (an implementation intention), shown on the card.
- **Daily reminder**: the app can't notify, so Settings (and the tour) generate a repeating Calendar event (`.ics`) at a chosen time; Calendar sends the notification.
- **Monday look back**: on the first open of each week, a dismissible card summarises last week (pages and target days per task, chores, yoga).
- **Finishing summary**: finishing a task opens a summary (pages, days, best day, target days) with Share and "Not finished yet? Undo". Finished cards keep a Summary button.
- **Share progress**: from the history sheet or the summary, via the iPhone share sheet (clipboard as a fallback).
- **Backup reminder**: a banner every 14 days without a backup (from first use, or the oldest task on existing installs); "Later" snoozes for a week.
- **Welcome tour**: four screens on a fresh install (not shown to existing users); can be replayed from Settings.

## Yoga

A weekly chore with "Yoga" ticked gets a ▶ button that opens four set flows (5 to 15 minutes). The player shows each pose with a one-line cue, a countdown ring, the next pose, pause/back/skip and an optional breathing pacer, with a soft Web Audio chime at each change (no voice, no vibration: iPhone web apps can't vibrate). Finishing a flow ticks the chore and is recorded in `S.yogaLog`; ending early doesn't count.

- Poses and flows live in `POSES` and `FLOWS` near the top of the script; a flow's length is worked out from its steps.
- Timing comes from the clock (`P.endAt`), not from counting ticks, so the timer survives the phone sleeping and catches up when it wakes.
- The screen is kept on with the Screen Wake Lock API, requested inside the tap that starts a flow and again whenever the app comes back to the foreground.

## Files

- `index.html`: the whole app (state in `localStorage` under `steady.v1`)
- `sw.js`: service worker. The page is network-first, so updates appear when online; icons, manifest and fonts are cache-first, so bump `CACHE` when changing those.
- `manifest.webmanifest`, `icons/`: PNG icons (iOS ignores SVG home screen icons)

## Installing on an iPhone

Open the live link in Safari, tap Share, then **Add to Home Screen**. Set up tasks inside the installed app: it has its own storage, separate from Safari. Removing the icon deletes the data, so use Settings → Copy backup code now and then.

## Local preview

```bash
python3 -m http.server 8093
```
