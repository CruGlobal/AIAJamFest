# AIA JamFest 2026

Live schedule, scores, standings and brackets for the Athletes in Action JamFest 2026 youth basketball tournament (Dec 19 and 20).

`index.html` is one self-contained page. It reads the Score Entry tab of the JamFest 2026 Google Sheet about once a minute, so scores entered in the Sheet show up here on their own. The Sheet must stay shared as "Anyone with the link can view."

`tv.html` is the TV court board for a 1920 by 1080 screen. It shows the game on each court right now and the next one, based on the clock. It reads the same Sheet about every 30 seconds. To test any time, add `?at=Sat 10:30 AM` (or `Sun 1:00 PM`) to the address.

When a final score is entered in the Sheet, `tv.html` shows that game full screen for 15 seconds, then the schedule for 15 seconds. When every game in a time slot is scored, it also shows one screen with all of that slot's results for 30 seconds, with who is on each court right now along the bottom. If several results arrive together, they show one at a time with a schedule break between. To preview, add `?demo=game`, `?demo=slot` or `?demo=all` (plus `&dur=6` to speed it up) to the address.

On Saturday, `tv.html` also shows the division standings twice an hour, starting at :20 and :50 (9:00 AM to 7:00 PM), for one minute: boys divisions for 30 seconds, then girls for 30 seconds. It waits if a score screen is on, and it skips until at least one pool game has a final score. Ranking matches the main app: wins, then points for, then points against. To preview, add `?demo=standings&dur=5`.

Before Saturday the standings also run at :20 and :50 (9:00 AM to 7:00 PM) as a preview, with whatever scores are in the Sheet. On Saturday they wait for the first final score.

Every 15 minutes, day and night (:00, :15, :30, :45), the board floods white for 30 seconds with the full-color Athletes in Action logo and a thank-you to visitors of the John Wooden Family Fieldhouse, then goes back to the schedule. To preview, add `?demo=thanks&dur=5`.
