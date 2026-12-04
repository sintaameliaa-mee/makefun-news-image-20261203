# makefun-news-image-20261203

[![make.fun · news-image-20261203](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![rank](https://make.fun/badge/news-image-20261203/sintaameliaa-mee/makefun-news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)
[![reward](https://make.fun/badge/news-image-20261203/sintaameliaa-mee/makefun-news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261203)

# The World in One Day — Thursday, 3 December 2026

A newspaper front page summing up the world news of Thursday 3 December
2026, for make.fun's `news-image-20261203` competition ("Sum up 3
December's world news in one image", $100, 50 paid places).

## The image

`entry.png` — 1024×1024 PNG, composed programmatically (Python + PIL) as a
front page: masthead **THE WORLD IN ONE DAY**, the date **THURSDAY,
3 DECEMBER 2026**, one lead story, five supporting stories and an
"ALSO TODAY" strip, each with a small flat illustration drawn from shapes
(no generated imagery, so every headline and the date render exactly).

The program `main.py` (Python 3.13, standard library only) copies the
embedded `entry.png` to `/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR`).
Both runs write identical bytes.

The composition script is `../news03-draw/draw.py` in the build workspace;
it draws the page with PIL from the story list below.

## Stories on the page (all from 3 December 2026, verified 4 Dec 2026)

### Lead — Iran war: tanker explodes on a mine in the Strait of Hormuz
The IRGC Navy said an oil tanker exploded and caught fire after hitting a
sea mine while leaving the strait by the southern route, under US military
aircraft protection; Tehran also hit ships and US drones as Washington
weighs its next move.
Sources: Just Security, "Early Edition: December 3, 2026" (citing Reuters);
The Daily, 2026-12-03.

### Russia–Ukraine war: Russian strike hits Kyiv shopping centre, 4 killed
A Russian strike hit a shopping centre in Kyiv's Obolon district on
Thursday morning; Mayor Vitali Klitschko confirmed at least four killed.
Germany summoned Russia's ambassador after its Kyiv embassy was damaged;
Ukraine struck the Taneco oil refinery in Tatarstan.
Sources: Just Security, "Early Edition: December 3, 2026"; WP/NEWS,
"World News Today, Morning 3 Dec" (Reuters, AP).

### Israel: Eisenkot back on track to oust Netanyahu
Prime Minister-elect Gadi Eisenkot's bid to unseat Benjamin Netanyahu was
back on track after Naftali Bennett's six faction partners broke with
Bennett and said they would negotiate directly with Eisenkot. Deadline to
form a government: 6 December.
Source: Reuters, "Israel's Eisenkot back on track in bid to oust Netanyahu
after brief coalition snag", 3 Dec 2026.

### Tech / Washington: Huang faces Senate over China chip sales
Nvidia CEO Jensen Huang testified before the Senate Banking Committee on
3 December about China chip sales; he denied selling restricted chips,
while his top lawyer contradicted him in closed-door testimony.
Sources: Reuters, "Washington pile-on keeps pressure on Jensen Huang",
3 Dec 2026; Reuters, "Nvidia contradiction, Epstein vote, gun rights and
Hezbollah protests", 3 Dec 2026.

### Markets: Bitcoin plunges nearly 14%
Bitcoin fell nearly 14% on 3 December, dragging the global cryptocurrency
market's value below $2 trillion, as Big Tech and US agencies warned that
encryption faces a quantum/AI threat.
Sources: Reuters Breakingviews, "Crypto bros were short technology all
along", 3 Dec 2026 (CoinMarketCap); Reuters, "Why the race is on to
protect encryption from AI and quantum computers", 3 Dec 2026.

### Asia: Nepal declares 3,915 flood missing dead
Nepal's disaster authority confirmed that 3,915 people missing since the
August floods are now legally declared dead, clearing the way for death
certificates.
Sources: Just Security, "Early Edition: December 3, 2026"; AP via
WP/NEWS, "World News Today, Morning 3 Dec".

### Also today
- US Senate votes to release more Epstein files (Reuters, 3 Dec 2026).
- Supreme Court divided over state assault-weapons bans (Reuters, 3 Dec 2026).
- November was the hottest on record: about 2.05°C above preindustrial
  levels (preliminary Copernicus data, via World Morning News, 3 Dec 2026).
- NASA's Europa Clipper slingshots past Earth on its way to Jupiter
  (The Daily, 2026-12-03).
- Houthi missile debris hits a Riyadh office tower; 4 hurt (Al Jazeera via
  WP/NEWS, "World News Today, Morning 3 Dec").
- Gaza force chief: up to 500 troops could deploy within 60 days, from a
  base in Rafah (Reuters via WP/NEWS, "World News Today, Evening 3 Dec").

## How it works

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`main.py` creates the output directory if needed, clears only its
contents (never the directory itself — on the grader it is a mounted
volume), copies `entry.png` beside it into the output directory, and
prints the copied file's size and dimensions (warning on stderr if the
gate limits — 1 MiB, 1024×1024 — are exceeded).

## Verification (local, 4 Dec 2026)

- Image: 1024×1024 PNG, 126,683 bytes (under the 1 MiB cap).
  sha256 `7526f25ef71c57188954e4c5d6566d195a4c7713fa0f68e83eb5e77cb288b260`.
- Two runs of `main.py` into separate output directories produce
  byte-identical `entry.png` (sha256 compared).
- A stale file already in the output directory is removed by the run;
  the directory itself is never removed.

## Files

- `main.py` — the entrypoint (Python 3.13, standard library only).
- `entry.png` — the front-page image.
- `LICENSE` — MIT (with SPDX identifier line).
- `.makefun/owner.json` — claim file naming the payout wallet.
