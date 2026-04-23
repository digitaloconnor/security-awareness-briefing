# Changelog

## v1.1 — 2026-04-23
- Removed `Top 10 Must-Know Stories`, `Top 10 Latest Updates`, and `Merge Must-Know + Latest` nodes (3 nodes eliminated)
- Consolidated both sort passes (relevance + date) into `Prepare Data for AI` — same output, fewer nodes
- Added `Check Slack Success` IF node: detects `ok: false` in Slack API response
- Added `Slack DM Alert: Delivery Failed` HTTP Request node: DMs workflow owner on Slack delivery failure
- Bumped to 16 active nodes (was 19)

## v1.0 — 2026-04-23
- Initial production release
- 7 parallel RSS feeds: BleepingComputer, The Verge, Wired, Graham Cluley, Krebs on Security, Security Magazine, Okta
- GPT-4o rewrite with strict plain-English system prompt
- Slack Block Kit output with action buttons
- Fixed trigger time bug: `triggerAtHour` was set to 4, corrected to 9
- Replaced hardcoded Slack channel and company URLs with placeholders

## v0.1 — 2026-04-01
- Initial build
- Basic RSS fetch and merge
- First draft AI summarisation prompt
