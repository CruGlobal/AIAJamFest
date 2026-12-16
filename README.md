# AIA JamFest 2026

Live schedule, scores, standings and brackets for the Athletes in Action JamFest 2026 youth basketball tournament (Dec 19 and 20).

`index.html` is one self-contained page. It reads the Score Entry tab of the JamFest 2026 Google Sheet about once a minute, so scores entered in the Sheet show up here on their own. The Sheet must stay shared as "Anyone with the link can view."

`tv.html` is the TV court board for a 1920 by 1080 screen. It shows the game on each court right now and the next one, based on the clock. It reads the same Sheet about every 30 seconds. To test any time, add `?at=Sat 10:30 AM` (or `Sun 1:00 PM`) to the address.

When a new final score is entered in the Sheet, `tv.html` shows it full screen for 30 seconds, then the schedule for 30 seconds. If several scores come in together, it shows them one at a time the same way. To preview, add `?demo=3&dur=6` to the address.
