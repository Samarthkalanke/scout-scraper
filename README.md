# scout-scraper

Automated opponent scouting reports for UC Riverside men's basketball.

The system downloads box scores and play-by-play from ESPN for UCR, every opponent on
the 2026-27 schedule, and the previous schools of every transfer. It stores everything in
one database, matches each opponent's current roster to last season's stats, and builds a
scouting report (web page + PDF) for any opponent. As this season's games are played, the
reports blend them with last season's numbers, so they get more current after every game
without overreacting to a few hot or cold nights. A private website lists every opponent
with links to its report.

## Before each game

A couple of days before a game, run:

```
python update.py
```

This downloads any new games, rebuilds the database, re-matches the rosters, makes a
report and PDF for every opponent UCR plays in the next 7 days, rebuilds the website
folder, and uploads it to the live website. Reports land in the `reports` folder, the
website in `site`.

Other ways to run it:

| Command | What it does |
|---|---|
| `python update.py --all` | Makes a report for every opponent (the usual "refresh everything") |
| `python update.py denver` | Makes the report for one team |
| `python update.py --days 14` | Looks two weeks ahead instead of one |
| `python update.py --no-download` | Skips the downloads, if you're offline or just changed the report code |
| `python update.py --no-deploy` | Builds everything but doesn't upload the website (check `site\index.html` first) |

Open things with, for example:

```
start reports\denver-pioneers.pdf
start site\index.html
```

The last step uploads `site` to the live website, https://ucr-scout.scout-scraper.workers.dev
(see [The website](#the-website)). If you used `--no-deploy`, or the upload failed, upload it
by hand from the project folder:

```
npx wrangler deploy
```

## What's in a report

1. **At a glance:** last season's record, how much of the team is back (minutes returning), and this season's record once games are played
2. **This season so far** (appears once games are played): each key stat as a best estimate that blends this season with last season, next to the raw numbers and how much of the estimate comes from this season
3. **Top 3 players:** stat line, shooting splits, how each one scores, his shot profile, and rule-based labels, all blended across both seasons
4. **How they score:** share of points from 2s, 3s and free throws, assisted makes, 3-point and free throw rates
5. **Shot profile:** shots by zone compared with the D1 average
6. **What decides their games:** their stats in wins vs. losses, with the three clearest differences written out
7. **Full detail:** the whole roster with per-game stats and shooting splits, the roster compared with UCR's, detailed shot zones, and recent meetings with UCR

## How blending works

Early in a season a team's numbers come from only a few games, so one big night swings
them a lot. Last season's numbers are steadier but may be out of date. The reports mix
the two, giving last season the weight of `k` games (or `k` shot attempts for percentages):

```
per-game stat:  (this season's total + k x last season's average) / (games + k)
percentage:     (this season's makes + k x last season's rate) / (attempts + k)
```

As games pile up, this season's share grows and last season fades out on its own.

- **Offense** (points, FG%, 3P%, turnovers) blends with what the *current roster's* players
  did last season, wherever they played.
- **Defense and rebounding** (points allowed, opponent FG% and 3P%, rebounds, turnovers
  forced) blend with *last season's team*, since those carry over with the coach and system.
  Rebounds use the team because team box scores count "team rebounds" that player stats don't.
- **Top 3 players** blend each player's own numbers the same way. A player needs 5+ games
  last season or 3+ this season to be considered, so freshmen appear after 3 games.
- **Win/loss trends** count all of last season's games together as 10 games and each game
  this season as one.

### Where the k values come from

`replay_test.py` replayed 2025-26 for 21 teams: it stopped the clock after 1, 3, 5, 8 and
12 games, blended those games with each team's 2024-25 numbers using many different k values,
and checked which k best predicted the rest of 2025-26. The blend beat both "this season
only" and "last season only" on every stat.

| k | Stats |
|---|---|
| 3 games | 3PT attempts |
| 5 games | Pace, assists |
| 6 games | FT attempts |
| 8 games | Points scored, points allowed |
| 10 games | Turnovers forced |
| 15 games | Turnovers, offensive rebounds, rebound margin |
| 30 games | Rebounds |
| 150 attempts | FT % |
| 300 attempts | 3PT %, opponent 3PT % |
| 500 attempts | 2PT % |
| 700 attempts | FG % |
| 2000 attempts | Opponent FG % |

The pattern: what a team *tries to do* (pace, 3-point attempts, assists) shows up fast, so
k is small. How well it works (shooting percentages, rebounding, opponent FG%) is noisy
game to game, so last season keeps more weight.

The test also tried shrinking k for teams that lost a lot of players (k x minutes
returning). It predicted *worse* than a fixed k, so it was dropped.

Player k values borrow the team values (they weren't tested separately). A player's shooting
k is counted in games and turned into attempts using his own attempts per game, and no
player's k can exceed the games he actually played last season.

All k values live in `blend.py`. To retune, rerun `python replay_test.py` and edit them there.

### Previewing blending before games exist

```
python make_report.py denver --preview 4
```

This pretends Denver's **first** 4 games of last season were played this season, so you can
see the blending in a real report before the season starts. It works on a copy of the
database in memory (`scout.db` is never changed) and writes
`reports/denver-pioneers-preview.html` and `.pdf` with a "PREVIEW, NOT A REAL REPORT" banner.
Previews are never copied to the website. Try `--preview 12` to see this season take over.

## The website

`build_site.py` (run automatically at the end of `update.py`) builds the `site` folder:

- `index.html`: the home page, with the next game at the top and the full schedule by date,
  each opponent's record this season and last, and **View report** / **PDF** buttons.
  Played games are faded; teams without a report say "No report yet."
- `site/reports/`: copies of every report and PDF (previews left out)

The site is a static-assets **Cloudflare Worker** named `ucr-scout`, live at
https://ucr-scout.scout-scraper.workers.dev, and locked with **Cloudflare Access**: only
emails on the **UCR Staff** list can open it. Visitors enter their email and get a one-time
PIN by email. The lock covers all traffic, both the live address and preview URLs.

`wrangler.jsonc` in the project folder tells Wrangler what to upload:

```jsonc
{
  "name": "ucr-scout",          // the Worker's name: keep it, or you'd get a new, unlocked Worker
  "assets": { "directory": "./site" }
}
```

`npx wrangler deploy` (run by `update.py`) uploads `site` to that Worker. There is no
Worker code, just the files.

**Who can get in:** Cloudflare dashboard -> **Workers & Pages** -> `ucr-scout` -> **Access**
tab -> the **UCR Staff** policy. Add or remove emails there; no redeploy needed.

### One-time setup (already done; for rebuilding from scratch)

1. Free Cloudflare account at cloudflare.com, and Node.js (LTS) from nodejs.org
   (`winget install OpenJS.NodeJS.LTS` also works). Open a new PowerShell window afterwards.
2. If PowerShell says `npm.ps1 cannot be loaded because running scripts is disabled`, run
   once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, then open a new window.
   (Or use `npx.cmd` instead of `npx`.)
3. Log in and deploy a placeholder first, so nothing private is public before the lock is on.
   Temporarily set `"directory": "./placeholder"` in `wrangler.jsonc`, then:
   ```
   npx wrangler login
   mkdir placeholder
   Set-Content placeholder\index.html "Coming soon"
   npx wrangler deploy
   ```
4. Lock it: dashboard -> **Workers & Pages** -> `ucr-scout` -> **Access** tab -> turn on
   Cloudflare Access for **all traffic** (production and previews). Make the Zero Trust team
   on the **Free** plan if asked. Add an **Allow** policy named **UCR Staff** that includes each
   approved email, and make sure **One-time PIN** is on as the login method (Zero Trust ->
   **Settings -> Authentication -> Login methods**).
5. Test in an incognito window and on a phone (an email not on the list should be refused).
6. Set `"directory": "./site"` back in `wrangler.jsonc`, run `python update.py`, and delete
   the `placeholder` folder.

**Cost:** free. Static files on Workers' free plan are free, and Access is free for up to
50 users (then $7 per user per month).

## How it fits together

```
ESPN  ->  download games  ->  database  ->  match rosters  ->  report  ->  website
```

### The scripts, in the order they run

| File | What it does |
|---|---|
| `update.py` | Runs the whole pipeline in one command (see above) |
| `fetch_season.py` | Downloads every game in one team's season, one file per game. Skips games it already has |
| `fetch_opponents.py` | Reads UCR's schedule, finds every opponent, and downloads each one's season |
| `fetch_transfer_teams.py` | Finds the old team of every transfer and downloads that team's season |
| `build_db.py` | Loads every downloaded game into the database `data/scout.db`. Rebuilds from scratch each run and prints a check against UCR's official numbers |
| `label_rosters.py` | Matches each player on the official rosters to last season's stats and labels him Returning, Transfer, or No data |
| `make_report.py` | Builds the scouting report for one opponent as a web page and a PDF. `--preview N` tests blending |
| `build_site.py` | Builds the website folder `site` from the finished reports |

### Supporting files

| File | What it does |
|---|---|
| `blend.py` | The blending formulas and every k value. Run `python blend.py` for a worked example |
| `replay_test.py` | Replays last season to find the best k values. Only prints; changes nothing |
| `shot_zones.py` | Sorts shots into 8 court zones. Used by the report; can also run alone |
| `rosters_2027_official.csv` | Official 2026-27 rosters copied from each school's athletics site. The only hand-entered file |
| `wrangler.jsonc` | Cloudflare settings for the website: the Worker's name (`ucr-scout`) and the folder to upload (`site`) |
| `find_player.py` | Search tool: `python find_player.py mbengue` or `python find_player.py --team howard 2026` |
| `check_subs.py` | One-time check that ESPN's play-by-play includes substitutions (it does, in 2,774 of 3,179 games), needed for future lineup stats |
| `check_sides.py` | One-time test that confirmed left and right on the shot chart |
| `fetch_boxscore.py`, `inspect_shots.py` | Early test scripts, kept for reference |

### Folders (not on GitHub; the scripts rebuild them)

| Folder | Contents |
|---|---|
| `data/raw` | One file per game, exactly as ESPN sent it |
| `data/scout.db` | The SQLite database: games, players, team stats, player stats, shots |
| `data/schedules` | Each team's schedule |
| `data/opponents_27_2027.json` | UCR's opponents with ESPN IDs and game dates |
| `data/rosters_2027.csv` | Every rostered player with his label and last-season numbers (opens in Excel) |
| `reports` | Finished reports, one web page and one PDF per opponent (plus any previews) |
| `site` | The website, built by `build_site.py` and uploaded to Cloudflare |

`site/` is in `.gitignore` along with `data` and `reports`: the repo is public, and the
reports should only be visible through the private website.

## Setting up from scratch

```
pip install requests
python fetch_season.py 27 2026
python fetch_opponents.py 27 2027 2026
python build_db.py
python label_rosters.py 27 2027
python fetch_transfer_teams.py 2027
python build_db.py
python label_rosters.py 27 2027
python update.py --all
```

Reports print to PDF with Microsoft Edge or Chrome in the background; Edge comes with Windows.

ESPN team IDs: UCR is 27. Seasons are named by the year they end, so 2025-26 is `2026`.

## Keeping it current

- **New rosters:** Cal State Fullerton hasn't posted its 2026-27 roster yet (CSUN's is in).
  When it does, add it to `rosters_2027_official.csv`, then run
  `python fetch_transfer_teams.py 2027` and `python update.py`.
- **La Verne and Lincoln (CA):** not Division I, so ESPN has no box scores or play-by-play
  for them. They're scouted separately, outside this system, and show "No report yet" on the site.
- **A player shows "No data":** if his roster page lists a D1 school, check him with
  `find_player.py`. If he shows up there with games, it's a name mismatch worth fixing;
  otherwise he didn't play D1 last season.
- **Retuning blending:** after this season, rerun `replay_test.py` with the new data and
  update the k values in `blend.py`.

## What's next

- **Team pages:** each opponent's starting five on a court with headshots, colored
  blue/yellow/red by UCR's shooter ratings (exact rules to come from the staff), and best
  lineups by plus-minus, calculated from substitutions in the play-by-play. Then the same
  page for UCR.
- **Play designer:** coaches drag players and draw cut, dribble, pass and screen arrows step
  by step; plays save to the site (Cloudflare D1 database, edit rights by login email) and
  players watch them animate. Check first whether the staff already uses a tool like FastDraw.

## Notes

- Data comes from ESPN's public but undocumented endpoints, which could change.
- Every number is checked against official stats: UCR's season totals match gohighlanders.com exactly.
- Shot locations are charted by hand at each game, so zones are approximate.
- 5-man lineup plus-minus is noisy in small samples; show minutes alongside it.
- Box scores can't measure individual defense or how roles change on a new team; film fills those gaps.
