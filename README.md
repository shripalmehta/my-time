# Time Blocking — Day, Week & Month Planner

A standalone, public-hostable version of Shripal's time-blocking and daily
routine app. A Jira-style board of unscheduled tasks blended with a
drag-and-drop calendar. Everything is a time block — sleep, getting ready,
travel, meals, work — no special cases.

## What it does

- **Board + calendar:** unscheduled tasks sit on the board. Drag one onto the
  calendar, or click it to select it and then click a time slot (tap-to-place).
- **Free-time metrics:** top cards show free time, clock time used, assigned
  time, parallel time, block counts and overcommitted days for the **day**,
  the **week** (Monday–Sunday) and the **month** — plenty of numbers, none
  trimmed.
- **Parallel blocks share the clock time:** free time is unallocated clock
  time (24h − clock time covered by blocks). "Assigned" is the raw sum of
  block minutes, so assigned − clock used = parallel time.
- **Overcommitted days are flagged, never blocked:** a day is overcommitted
  when assigned > 24h. You can still schedule on it; it shows a red flag.
- **No actual-time logging:** planning and organising only.
- **Recurring tasks:** one-off, daily, weekly, fortnightly, monthly. When a
  recurring task is first scheduled, **all** its occurrences are created up
  front through 31 Dec 2027. The calendar is limited to 2026–2027.
- **Tasks** carry title, duration, category, priority (Urgent / Important /
  Normal = no priority / Avoid) and notes.
- **Day view by default**, with week and month views. Dragging and resizing
  snap to **5 minutes**.
- **Categories:** presets are Sleep, Work, Meals, Travel, Getting ready,
  Exercise and Personal; you can add, rename and delete more.
- **Daily routine template:** an editable template (sleep, getting ready,
  breakfast, travel, lunch, dinner) that can be applied to any range of days.
- **Overnight blocks split at midnight** for day counts: sleep 23:00–07:00
  counts 1h on the first day and 7h on the next. The overnight portion is
  shown dashed at the top of the next day and labelled "overnight".
- **Month card covers only that month's days** — for December that is
  1–31 Dec, labelled clearly on the card and the month view.

## Starter data (seeded on first open)

- The preset categories above, and the routine template:
  Sleep 23:00 (8h), Get ready 07:00 (45m), Breakfast 07:45 (30m),
  Travel to work 08:15 (45m), Lunch 13:00 (45m), Dinner 19:30 (45m).
- The template is already applied to **10–16 Dec 2026**.
- **Gym**, 45 min, weekly, Mondays at 18:00 from Mon 14 Dec 2026, with all
  occurrences created through 31 Dec 2027.
- Three unscheduled starter tasks on the board: Plan Dublin trip (60m,
  Important), Weekly review (30m), Read a book (30m).

## Run locally

Just open the file — there is no build step and no external dependency:

```sh
open index.html
# or serve it:
npx serve .
# or:
python3 -m http.server 8000
```

Then visit http://localhost:8000 (or :3000 for `npx serve`).

## Deploy on Vercel

1. Push this folder to a GitHub repo (e.g. `time-blocking`).
2. In Vercel: **Add New → Project → Import** the repo.
3. Leave the defaults: **no build command, no output directory change**
   (it's a static site; `vercel.json` only sets clean URLs).
4. Deploy. That's it.

## Honest note: data does not sync

This public version stores everything in the visitor's browser
(`localStorage`). Each visitor gets their own copy, it stays on their device,
and it does **not** sync across devices or browsers. Use **Export JSON /
Import JSON** in the app to move your data. This is the one real difference
from the Muse-hosted version, where data lives server-side.

## Files

- `index.html` — the whole app: inline CSS and JS, no build step, no
  external resources (works offline once downloaded).
- `vercel.json` — static hosting config (clean URLs only).
- `README.md` — this file.

## Verification (done 2026-12-10)

- `node --check` on the extracted inline script: passes.
- Served with `python3 -m http.server` and fetched with `curl`: HTTP 200,
  and the page contains no external URLs/scripts.
- The app's own day/week/month arithmetic was run in Node against the seed
  data and hand-checked:
  - **Mon 14 Dec 2026** (template + 45m Gym): clock used 12h 15m, assigned
    12h 15m, parallel 0, **free 11h 45m**. Hand check: sleep counts 8h
    (7h spill-in 00:00–07:00 + 1h 23:00–24:00) + get ready 45m + breakfast
    30m + travel 45m + lunch 45m + dinner 45m = 11h 30m, + Gym 45m = 12h 15m
    used; 24h − 12h 15m = 11h 45m free. ✓
  - **Fri 11 Dec 2026** (template only): clock used 11h 30m, **free 12h 30m**. ✓
  - **Thu 10 Dec 2026** (first template day, no spill-in from 9 Dec):
    clock used 4h 30m (1h of sleep that day + 3h 30m of daytime routine),
    **free 19h 30m** — the overnight split working as specified. ✓
  - **December 2026 month card** (1–31 Dec only): clock used 82h 45m,
    **free 661h 15m**, 0 overcommitted days. Hand check: template days
    10–16 Dec = 4h 30m + 6 × 11h 30m = 73h 30m, plus the 7h of sleep from
    16 Dec that spills into 17 Dec = 80h 30m; Gym on 14, 21, 28 Dec =
    2h 15m; total 82h 45m; 31 × 24h − 82h 45m = 661h 15m. ✓

## Known limitations

- Data is per-browser (see above); clearing browser data loses it unless
  exported.
- Dragging uses pointer events on the day/week timelines; on touch devices
  tap-to-place is the reliable route (select a board task, then tap a slot).
- Editing a task updates its existing blocks' title/category/priority/notes
  but does not re-time or re-generate occurrences; delete all occurrences
  and re-place it to change its schedule.
- The Gym anchor is Mondays at 18:00 from 14 Dec 2026 (chosen when seeding
  the public version); move any occurrence in the app if another time suits.
