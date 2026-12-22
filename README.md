# PickleRotate — Fair Pickleball Round-Robin & Club-Night Kit

**Paste tonight's roster. Get a fair doubles rotation in 10 seconds — then print the court sheets.**

PickleRotate is a single offline HTML file for pickleball club organisers, open-play hosts and social groups. Add your players, set your courts and rounds, and it builds a doubling rotation where partners and opponents keep changing, sit-outs are shared evenly and everyone plays about the same number of games.

- **No login. No upload. No subscription.** Everything runs in your browser tab.
- **Works offline** — one HTML file, no external scripts, fonts, trackers or network calls.
- **Free edition: up to 8 players, 2 courts, 5 rounds.**
- **[PickleRotate Pro](https://csjcreative3.gumroad.com/l/picklerotate) — $29 one-time:** up to 64 players, 8 courts, 12 rounds, skill & mixed balancing, 8 printable reports, CSV export, JSON backup / restore and a saved session library.

> Live demo (GitHub Pages): `https://dongmulnongjang.github.io/picklerotate/`
> Local: download `index.html` and double-click it. That's it.

---

## What it does

For every round, the engine tries dozens of candidate draws and keeps the cheapest one:

| Cost | Weight | Meaning |
|---|---|---|
| Repeat partner | 90 pts, +160 per extra repeat | two players partnered again |
| Repeat opponent | 18 pts, +26 per extra repeat | two players faced each other again |
| Uneven sit-out | 25 pts per game of gap | a player rests more than they should |
| Back-to-back bench | 35 pts | the same player sits out twice in a row |
| Mixed rule (mixed on) | team must be one M + one W where possible | mixed doubles |
| Skill gap (★ balancing on) | 60 pts per ★ of team-sum gap | Team 1 vs Team 2 strength |

Then a local-search pass swaps players between courts (re-splitting teams) while the round gets cheaper. Every change is one click to Undo (up to 60 steps).

### The Fairness score (0–100)

| Part | Max | How it is scored |
|---|---|---|
| Court time | 30 | fewest games ÷ most games |
| Partner freshness | 30 | unique partners ÷ the most possible in the games played |
| Opponent variety | 30 | unique opponents ÷ the most possible in the games played |
| Sit-out balance | 10 | spread of bench rounds + back-to-back sit-outs |

With 12 players, 3 courts and 7 rounds the built-in sample comes out at **100/100** — zero repeat partners, everyone on 7 games.

## Features (Free edition)

- **Rotating partners** (mixer) and **fixed partners** doubles
- **Smart fair rotation** — repeat partners, repeat opponents, sit-out fairness
- **Tap-to-swap** any two players in a round; **Regenerate all**
- **Fairness tab** — score, four score bars, stat cards, alerts, per-player table
- **Print this round** (basic round sheet)
- **Sample night** (8 players · 2 courts · 5 rounds) to try it in 10 seconds
- **Undo / Redo** (60 steps) · **dark & light theme** · autosave in this browser (localStorage)
- 100% offline, single file, no external requests

## Quick start

1. Open `index.html` in Chrome, Edge, Safari or Firefox.
2. Press **Load sample night** — or paste your roster (one name per line) in **1 · Setup**.
3. Set **Format**, **Courts**, **Rounds**, **Round length**, then press **Generate schedule →**.
4. Review **2 · Rounds** — tap a player then another to swap them. Check **3 · Fairness** for the score.
5. Press **Print this round** (Free). Need the full print kit, CSV/JSON, skill balancing and up to 64 players? [Get PickleRotate Pro](https://csjcreative3.gumroad.com/l/picklerotate).

### Player input

Paste one name per line. In Pro you can also paste `Name, 4, M` (rating 1–5, group M/W) or set ★ rating, gender and **ALWAYS** per player in the list.

## Free vs Pro

| | Free | Pro — $29 one-time |
|---|---|---|
| Players · courts · rounds | 8 · 2 · 5 | 64 · 8 · 12 |
| Fair rotation engine · swap · fairness score | ✓ | ✓ |
| Undo / Redo · dark & light · Print this round | ✓ | ✓ |
| Skill balancing (★1–5) · Mixed doubles · ALWAYS | — | ✓ |
| Redo one round · Rebuild from a round | — | ✓ |
| Print & PDF kit — 8 reports | — | ✓ |
| CSV export (3 files) · JSON backup / restore · session library | — | ✓ |

**Pro reports:** Court sheets (big print) · Compact schedule · Player × round grid · Player cards · Session report (PDF) · Sign-in & payment sheet · Player notice · Run-sheet checklist.

[Get PickleRotate Pro →](https://csjcreative3.gumroad.com/l/picklerotate) — one HTML file, yours forever, no subscription.

## Privacy

- No account, no signup, no upload, no analytics, no external scripts or fonts.
- Your session is saved only in this browser's localStorage. Clearing browser data removes it — keep a JSON backup (Pro) or print the session report.
- Sample players (Alex M., Bea T., …) are fictional example data — not a real club roster.

## Notes & disclaimer

PickleRotate is a planning aid for club organisers. It is not affiliated with USA Pickleball, DUPR or any governing body — follow your venue rules and your own club's policies. Rotations are suggestions: players can always swap on the night.

## Deploy your own GitHub Pages copy (free)

1. Create a new **public** repository (e.g. `picklerotate`).
2. Upload `index.html` and this `README.md`.
3. Repository **Settings → Pages → Deploy from a branch → `main` / `/ (root)` → Save**.
4. Your free edition is live at `https://dongmulnongjang.github.io/picklerotate/`.

The Gumroad product URL is set in **one place**: the `var UPGRADE_URL = 'https://csjcreative3.gumroad.com/l/picklerotate';` line inside `index.html` (it turns the upgrade modal's note into a real “Get PickleRotate Pro — $29 →” button). The Free edition ships with no dead links.

## Files

- `index.html` — Free edition (single file, offline)
- `README.md` — this page

The Pro edition (`picklerotate_pro.html` + 3-page Quick Start PDF) is delivered through Gumroad after purchase and is not part of this repository.

## License

The Free edition is free to use, including in your club or school. Do not resell or redistribute the Pro edition file. PickleRotate is an independent tool.

---

Built for pickleball club organisers and open-play hosts. Questions: [Gumroad](https://csjcreative3.gumroad.com/l/picklerotate).
