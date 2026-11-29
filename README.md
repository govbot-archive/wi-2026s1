# Wisconsin legislature: May 2026 Special Session (2026S1)

**A finished legislative session, archived.** 2026-05-13 to 2026-05-25.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, copied unchanged out of Govbot's older repos, when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| Its full git history | [govbot-history/wi-legislation-data](https://github.com/govbot-history/wi-legislation-data) |
| The raw scrapes it was built from | [govbot-history/wi-legislation-scraper](https://github.com/govbot-history/wi-legislation-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://chihacknight.github.io/govbot/catalog.json) · [llms.txt](https://chihacknight.github.io/govbot/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Layout
`country:us/state:wi/sessions/2026S1/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Known gaps
None known.

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
