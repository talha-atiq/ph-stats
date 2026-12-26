# PaKisTaniHunTeR CoD4 S&D - public player statistics

Read-only snapshot of the server XLR stats, refreshed automatically every 5 minutes when the stats change. Last update: **2026-12-26T19:01:23Z** (UTC). This repository is overwritten by the game server: do not commit to it.

## Files

| URL | Content |
|-----|---------|
| `https://raw.githubusercontent.com/talha-atiq/ph-stats/main/meta.json` | last update time and player count per dataset |
| `https://raw.githubusercontent.com/talha-atiq/ph-stats/main/sd/playerstats.json` | `xlr_sd_playerstats`: kills, deaths, ratio, skill, streaks, rounds (sorted by skill) |
| `https://raw.githubusercontent.com/talha-atiq/ph-stats/main/sd/weaponstats.json` | `xlr_sd_weaponstats`: kills per weapon class, headshots, plants, defuses, ... |

If GitHub Pages is enabled on this repository the same files are also served at `https://talha-atiq.github.io/ph-stats/...`.

## Format

Every stats file is `{"server", "dataset", "table", "updated_at", "updated_at_unix", "refresh_interval_seconds", "count", "players": [...]}`.

* `client_id` is a stable player id: use it to join `playerstats.json` with `weaponstats.json`.
* `name` keeps the CoD4 colour codes (`^1`...`^9`), `name_clean` has them removed.
* `rank` (playerstats only) is the position by skill.
* `last_seen` is a unix timestamp of the last time the player was seen on the server.
* Players who hid their stats in-game are not included.

## Usage

```js
const res = await fetch("https://raw.githubusercontent.com/talha-atiq/ph-stats/main/sd/playerstats.json");
const data = await res.json();
data.players.slice(0, 10).forEach(p => console.log(p.rank, p.name_clean, p.skill));
```

CORS is enabled, so the files can be fetched directly from a browser. Please cache the data on your side for at least `refresh_interval_seconds`: polling more often returns the same content.
