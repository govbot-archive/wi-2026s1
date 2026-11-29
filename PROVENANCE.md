# Provenance: Wisconsin May 2026 Special Session

This repo is the archive of one finished legislative session: **Wisconsin May 2026 Special Session**
(OpenStates session id `2026S1`, 2026-05-13 to 2026-05-25). It holds only that session's folder:

    country:us/state:wi/sessions/2026S1/

| | |
|---|---|
| Bills | 2 |
| Files | 12 |
| Bills with roll-call votes | 2 |
| OpenStates' count when copied | 2 (API 2026-11-28) |
| Copied from | [`govbot-history/wi-legislation-data`](https://github.com/govbot-history/wi-legislation-data) (until 2026-11-27: `govbot-data/wi-legislation`) |
| Source commit | [`85263f69afc234f215546c3247d016f874e377a4`](https://github.com/govbot-history/wi-legislation-data/tree/85263f69afc234f215546c3247d016f874e377a4) (2026-11-25T02:05:24-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/wi-legislation-scraper`](https://github.com/govbot-history/wi-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/wi-legislation-data.git src
    git -C src checkout 85263f69afc234f215546c3247d016f874e377a4
    diff -r src/country:us/state:wi/sessions/2026S1 country:us/state:wi/sessions/2026S1   # no output: identical

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
