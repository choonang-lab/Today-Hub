# CLAUDE.md: Today

> **Read `~/app-kit/APPS.md` first** (on the owner's Mac): how the apps connect, one session per app, the `todo.json` contract for the Today hub, privacy and token rules. Update it if this change alters how apps connect.

A private daily hub PWA, built 26 Nov 2026 as v1 of the "Today hub" from the owner's 2027 goals plan.
It holds only the life layer that no other app tracks: the two daily habits, music practice minutes,
weekly items (kids' block, Sunday hour), the "What starts when" schedule, and the three goals with
quarterly status. Family Coach, Investor Coach and The Rebuild keep their own jobs: on iOS each
home-screen app has its own storage, so this app cannot read theirs.

Single-file vanilla HTML/CSS/JS (`index.html`) + `sw.js` + `manifest.json` + icons. No build step, no dependencies.

## Privacy: the repo is public (GitHub Pages on a free plan)
- No names, school, work project names, logs or personal data in this repo. Defaults are generic;
  the owner rewords items, goals and starts on the phone.
- Data lives in localStorage `th_data`; GitHub backup config (incl. token) in `th_gh`, never in backups.
- On iOS, deleting the home-screen icon deletes the data. Never advise a reinstall without
  backup → second copy → restore → verify.

## Conventions
1. Bump both markers on every release: `const BUILD = 'vN'` in index.html and `const CACHE = 'th-vN'` in sw.js.
2. Parse-check after every edit:
   `node -e "const fs=require('fs');new Function(fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*)<\/script>/)[1]);console.log('parse OK')"`
3. Preview at phone width before shipping (launch config `today-hub`, port 8768). Clear test data afterwards.
4. Data shape: `days[YYYY-MM-DD][itemId] = true|false|minutes|null`, `weeks[mondayDate][itemId] = date|null`,
   `starts[] = {id, wk(monday), t, done(date|'')}`, `goals[] = {id, area, t, small, q:{q1..q4}}`,
   `notes[checkinDate]`, `gone{id: date}` (tombstones), `daily[]/weekly[]` item lists,
   `people[] = {id, label, born}` + `mm = {on, age}` + `mmHide(date)` for the time line (v2): one quiet
   rotating line under the date (weekends/summers before each person turns `age`, weekends left this year,
   "about 4,000 weeks"), mixed with `lines[]` (owner's own reminders, v3, replacing HiFutureSelf). Tap hides it for the day. Birth dates and lines live only on the phone.
5. Merge never drops data and the phone wins per field: cleared values are stored as `null` (not deleted)
   and deletions leave a `gone` tombstone, so a backup can't resurrect them. A fresh install (`fresh: true`)
   takes a restore wholesale.
6. Colours are CSS tokens with a dark-mode override; never hard-code colours in markup.
7. To put a new item on the owner's phone, add it to `ADDS` in index.html (v5+). `applyAdds()` runs once per
   item id per phone, records `seeded[id]`, and never re-adds an item the owner deleted (`gone` tombstone).
   Changing `blank()` alone only reaches fresh installs.
   To reword an existing item once, add to `EDITS` (v6+), keyed `vN-name` in `seeded`.
8. Keep the daily part under a minute. Don't add daily items lightly; past systems failed from complexity.
9. v14 (Dec 2026): one item per app (The Rebuild, Investor Coach, Harmony, Guitar Trainer, Biotech Gym,
   Family Coach) as a front-door experiment; the owner reviews whether it is sustainable at the year-end review.
10. v16: a weekly item may carry `steps: [[title, detail], ...]`, shown as a closed 'How to do it' list under the row (set by an EDIT; the phone's Edit dialog leaves steps alone).
11. v17 (12 Dec 2026): a read-only **Parenting** card under Daily shows up to 3 due-now items from Family Coach. It reads
   `todo` from the private `family-coach-data/family-coach.json` with this app's own token (one token covers the three
   `-data` repos), caches it in `th_fc` (not backed up), refreshes on open (10-min throttle), and ranks items with the same
   `dueRank` rules as Family Coach. Ticking stays in Family Coach: a link would open Safari, not the home-screen app.
12. v19 (12 Dec 2026): read-only **Training** and **Investing** cards under Parenting, same pattern as v17. Training reads
   `hyrox-prep-data/todo.json` (The Rebuild writes it after each backup; its full backup is ~1.4 MB, too big to read on open),
   Investing reads `todo` inside `investor-coach-data/investor-coach.json`. Caches `th_rb`, `th_ic` (not backed up). Each card
   only shows a list whose `day` is today; otherwise it asks to open that app once.
13. v20 (12 Dec 2026): the Daily item 'Rebuild: today’s session logged' is removed once (REMOVES `v20-rebuild`, tombstoned in `gone`), because the Training card shows the same thing. Its past ticks stay in `D.days`.
14. v22 (13 Dec 2026): Today as the life coach, small version. `coachLine(t, m)` puts one sentence at the top of This week
   naming the item furthest behind (need ÷ days left incl. today, shown at ≥ 0.5; music target items and unticked weekly items),
   or 'On track this week.' The weekly 'Biotech Gym: one lesson' item is removed once (REMOVES `v22-biogym`): Biotech Gym waits
   for its Start on 1 Feb (one learning app at a time). The 'Start song 1' Start (`s12`) is ticked once (EDIT `v22-song1`,
   done 2026-12-05), because song 1 began in Guitar Trainer on 5 Dec.
15. v23 (13 Dec 2026): the Training and Investing cards fetch on every open while their cached list is from another day
   (or missing), so opening The Rebuild / Investor Coach and switching back shows today's list at once. Otherwise all three
   read-only cards refresh after 2 min (was 10).
16. v24 (13 Dec 2026): a read-only **Music** card (between Training and Investing) reads `todo.json` from the private
   `guitar-trainer-data` (Guitar Trainer v7+) and `vocal-harmony-data` (Harmony v59+) repos: today's blocks/steps with
   minutes, and `week {n, aim, days}`. Caches `th_gt`, `th_vh`. Once a source has sent a list, its manual Daily row
   (`music`, `harmony`) hides and the coach line counts that app's own week. A 404 shows the setup steps (token + the app's
   GitHub backup screen).
17. v25 (13 Dec 2026): Harmony v60 counts ears-only days toward its goal and sends `week.full` + `week.earsOnly`; the Music card shows a one-line nudge when `earsOnly >= 3`.
18. v26 (13 Dec 2026): Sunday hour = 6 steps (~50 min): the Rebuild's "Sunday log" added before Map next week; Map next week is now drafted with Claude (Outlook week + RO1 nights → skeleton in the Plan calendar; daily plans set the times).
19. v27 (13 Dec 2026): Sunday hour = 7 steps (~1 h): Family Coach → Kids' pack review (new) → Sleep week and numbers (own step) → Listening ideas → Rebuild Sunday log (pause point) → Map next week with Claude → Check Starts. The sunday-review skill walks it.
20. v28 (16 Dec 2026): a Start for the investing classics (`classics`, week of 7 Jun 2027) added through ADDS, which also works for `starts` items ({id, wk(monday), t, done}).
21. v29 (16 Dec 2026): the Daily item `invest` (Mon–Thu train) reworded to the owner's ideas-first rule: a new article is judged in Investor Coach › Decide; only when nothing is new does the ride go to a lesson. Either one earns the tick. v30 (same day): the cue names the SSI site, which is its own website, not a Feedly feed.
22. v31 (24 Dec 2026): shared App Kit frame (`~/app-kit/DESIGN.md`, Layout shell): icon-and-word tab bar, scrolling header with the app name on the first tab and the tab name elsewhere, More page in the shared order and words, a Theme switch (`th_look`, phone only; `data-act="look"`, because `theme` is the word for the year). The File path field shows only if a non-default path is saved.
23. v32 (24 Dec 2026): a read-only **Conversation** card after Music reads `conversation-coach-data/todo.json` (cache `th_cc`) and shows only the week's count (`week.n` of `week.aim`). Practice is twice a week, so a list from an earlier day still counts for its week and the card never asks for a daily open. The coach line counts it like Guitar and Harmony.
24. v33 (25 Dec 2026): three Starts closed early at the year-end review are ticked once (EDITS `v33-review` s4, `v33-taper` s7, `v33-goals` s8), same pattern as `v22-song1`.
25. v34 (25 Dec 2026): the final 2027 goals (Family, Health, People; generic wording, public repo) through EDITS on `goals`; the last check-in moves 18 → 4 Dec 2027 (`v34-checkin`). ADDS and REMOVES take an optional `from` date, and ADDS an `after` id: on 4 Jan 2027 Daily 'Prices checked once' leaves (ticks stay in `D.days`) and 'Full attention: phone away, one more question' (`attention`) takes its place. `applyAdds()` also runs when the app comes back to the front, so a dated change doesn't wait for a cold start.
26. v35 (26 Dec 2026): `LINES` adds one rotating line to the owner's list once per phone (`v35-smallstep`: 'First small step before more research.'). The owner's own lines and order are kept.
27. v36 (27 Dec 2026): the Conversation card shows one row for Conversation Coach's daily three funny lines (`items[]` with `id:'wit'`, Conversation Coach v4+): 'Today, 5 min' or 'Done today'. A list from another day counts as not done yet, so the reminder shows without opening that app. No count, no streak, and not in the coach line (owner's wish).
28. v37 (30 Dec 2026): in the Music card, an item that carries `carry` (Guitar Trainer v9's current step) is still shown when the list is from an earlier day, not done, with `carry` as its sub. Before, the card only said to open the app, which the owner did daily without practising. Lists without `carry` (Harmony, Guitar Trainer up to v8) behave as before.
