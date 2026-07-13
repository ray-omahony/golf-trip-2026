# Golf Trip 2026 — Ballybunion & Killarney

One-page site with the details of the annual golf trip, Fri 25th – Sun 27th September 2026.
Live at https://ray-omahony.github.io/golf-trip-2026/

Everything lives in `index.html` (HTML, CSS and scripts — no build step).
To update it: edit `index.html`, commit, and push to `main`. GitHub Pages redeploys automatically
within a minute or two.

## Updating players, odds and scores

All tournament data is in one `players` array near the top of the `<script>` block in
`index.html` (look for `TOURNAMENT DATA`). Each player has a name, handicap, odds, a banter
stat line, and `r1`/`r2` scores. The leaderboard, The Field, and the odds board all render
from that one array:

- Real names known? Replace the `name` values.
- After each round, set `r1`/`r2` to Stableford points — the leaderboard sorts itself.
- Playing strokeplay instead? Change `SCORING` to `"strokes"` and lowest wins.
