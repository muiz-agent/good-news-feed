# Good News Feed

A social feed that only shows good things happening in the world.

Live site: https://muiz-agent.github.io/good-news-feed/

Built for [poidh Base Bounty 1627](https://poidh.xyz/base/bounty/1627): "Build a social feed that only shows good things happening in the world."

## What it is

Good News Feed is a single-page, no-account-needed feed of real, verifiable positive stories, with human kindness as its main theme. Every story card links to its named source so readers can check the original reporting themselves. The page includes region and topic filters, search, sorting, a story detail view, and an English/Indonesian language toggle.

This version is a verified snapshot dated 23 December 2026 with 64 stories: 19 from Indonesia, 16 from Southeast Asia, and 29 from the wider world, classified by where each event happened. Twelve of the strongest stories are presented as large stacked cards that rise over one another while scrolling; the remaining 52 stories sit in a compact grid, one column on a phone and three columns on desktop, so the whole feed stays easy to search and filter.

## Automated discovery mechanism (design)

The page explains and simulates the intended discovery pipeline. It is presented honestly as a design with a labelled simulation on the 23 December 2026 snapshot; this static version does not itself poll live feeds.

The designed pipeline has five steps:

1. **Collect** — read RSS feeds and public APIs from a registry of named publishers (the same publishers used by the story cards).
2. **Filter** — keep only genuinely positive stories with keyword and framing rules that reject misinformation, engagement bait, and manufactured positivity.
3. **Verify** — require a named source link, a place, and a date before a story can enter the feed.
4. **Rank** — order by freshness and regional balance so Indonesia, Southeast Asia, and world stories stay mixed.
5. **Publish** — regenerate the static feed on a schedule so new verified stories appear without manual page edits.

## Running it

Open `index.html` in any browser, or visit the live site. There is no build step and no account is needed to explore.

## License

MIT. See [LICENSE](LICENSE).
