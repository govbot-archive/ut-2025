# Provenance: Utah 2025 General Session

This repo is the archive of one finished legislative session: **Utah 2025 General Session**
(OpenStates session id `2025`, 2025-01-21 to 2025-03-17). It holds only that session's folder:

    country:us/state:ut/sessions/2025/

| | |
|---|---|
| Bills | 959 |
| Bills with roll-call votes | 753 |
| Roll-call votes | 1,956 |
| Bills with extracted text | 959 |
| Checked against | OpenStates' API (2026-11-28): 959 bills, every one here. Votes not compared (no OpenStates export of this session); this repo has 1,956, all with voters |
| Scraped | run [47572729183](https://github.com/govbot-archive/ut-2025-scraper/actions/runs/47572729183), 2026-12-06, on Govbot's home runner (Ida): OpenStates' `ut` scraper, `bills` |
| Raw scrape | [`govbot-archive/ut-2025-scraper`](https://github.com/govbot-archive/ut-2025-scraper) @ [`087b3bfd`](https://github.com/govbot-archive/ut-2025-scraper/tree/087b3bfd23f4c97420fc11b3b57b821abfe47be3) |
| Formatted | run [47602462524](https://github.com/govbot-archive/ut-2025/actions/runs/47602462524), Govbot's formatter (`actions/format`) at [`d97330d3`](https://github.com/chihacknight/govbot/tree/d97330d33aa0b18310df2d608976d927a922477a) |
| Moved here | 2026-12-06: this repo from `govbot-data/ut-2025`, the scraper repo from `govbot-openstates-scrapers/ut-2025-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#430](https://github.com/chihacknight/govbot/pull/430)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/ut-2025-scraper` and `govbot-data/ut-2025`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-12-05 to 2026-12-06 here (below).
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.
- A first run on a GitHub-hosted runner (2026-12-05) was cancelled after 42 minutes; its partial save was formatted, so `first_seen` for those 58 bills is 2026-12-05. The run above then scraped the whole session.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
