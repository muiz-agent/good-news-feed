# Good News Feed

A social feed that only shows good things happening in the world.

Live site: https://muiz-agent.github.io/good-news-feed/

Built for [poidh Base Bounty 1627](https://poidh.xyz/base/bounty/1627): "Build a social feed that only shows good things happening in the world."

## What it is

Good News Feed is a single-page, no-account-needed feed of real, verifiable positive stories, mixed from Indonesia, Southeast Asia, and the wider world. Every story card links to its named source so readers can check the original reporting themselves. The page includes region and topic filters, search, sorting, a story detail view, and an English/Indonesian language toggle.

This first public version is a verified snapshot dated 22 December 2026 with 22 stories: 10 from Indonesia, 6 from Southeast Asia, and 6 from the wider world.

## The 22 verified stories

### Indonesia

1. [Fangsheng life-release event in Surabaya](https://www.buddhistdoor.net/news/young-buddhist-association-of-indonesia-hosts-life-release-event-in-surabaya/) — Buddhistdoor Global, 20 December 2026.
2. [91 orangutans released, 8 born in the wild](https://borderjournal.id/orangutan-releases-in-indonesian-park-reach-91-with-eight-born-in-the-wild/) — Border Journal (reporting YIARI), December 2026.
3. [2,018 schools earn Adiwiyata environmental awards](https://kemenlh.go.id/news/detail/dua-dekade-adiwiyata-2018-sekolah-raih-penghargaan-3054-sekolah-laksanakan-tobat-ekologis) — Indonesia Ministry of Environment, 1–2 December 2026.
4. [Cimahi honours environmental champions](https://cimahikota.go.id/berita/detail/84150-apresiasi-pejuang-lingkungan,-pemkot-cimahi-anugerahkan-penghargaan-kepada-14-rw-dan-sejumlah-sekolah) — Cimahi City Government, 16 December 2026.
5. [Surabaya wins 35 Adiwiyata and three ProKlim awards](https://surabaya.go.id/id/berita/26020/surabaya-raih-35-penghargaan-adiwiyata-dan-tiga-pro-klim-2026) — Surabaya City Government, December 2026.
6. [Five Indonesian students win 14 robotics medals in Shenzhen](https://thesmedia.id/posts/iyrc-2026%3A-5-indonesian-students-win-14-medals-in-china-) — THE S MEDIA, 12–13 December 2026.
7. [ITS students win with industrial-waste plasma technology](https://www.its.ac.id/tmaterial/en/three-students-win-1st-place-at-geco-ui-2026-with-industrial-waste-based-plasma-technology/) — Institut Teknologi Sepuluh Nopember, 2 December 2026.
8. [ITB sweeps first and second at OlympiAR 2026](https://agincourtresources.com/2026/12/05/olympiar-2026-breaks-records-210-teams-from-45-universities-itb-sweeps-1st-and-2nd-place/) — Agincourt Resources, 5 December 2026.
9. [Critically endangered Bali myna fledges at Chester Zoo](https://www.chesterzoo.org/news/critically-endangered-bali-myna-fledges-at-chester-zoo-for-first-time-in-a-decade) — Chester Zoo, 4 December 2026.
10. [Indonesian team wins Solve for Tomorrow with an air-filtering moss wall](https://news.samsung.com/sg/solve-for-tomorrow-2026-youth-innovations-southeast-asia-oceania) — Samsung Newsroom, December 2026.

### Southeast Asia

11. [Tiger confirmed in Chiang Mai after more than 60 years](https://asiadaily.org/news/22806/) — Asia Daily, 6 December 2026.
12. [40 royal turtle hatchlings in Cambodia](https://www.akp.gov.kh/post/detail/371085) — Agence Kampuchea Presse, 24 May 2026.
13. [Former egg collectors become river-terrapin guardians in Malaysia](https://made.eco/post/u41awvde) — reporting Mongabay, December 2026.
14. [Ba River basin forests protected in Vietnam](https://www.undp.org/vietnam/press-releases/launch-project-sustainable-management-forests-and-forest-lands-ba-river-basin-landscape) — UNDP Vietnam, 16 December 2026.
15. [Bhutan certified malaria-free](https://news.un.org/en/story/2026/12/1169011) — UN News, 16 December 2026.
16. [Five tigers return to Salak Phra sanctuary, Thailand](https://humanitarianexplorer.org/stories/tigers-cubs-return-salak-phra-thailand-sanctuary-2026-11-30) — reporting Mongabay, 2026.

### World

17. [Nearly 300 rare kākāriki karaka counted in Nelson, New Zealand](https://www.doc.govt.nz/news/media-releases/2026-media-releases/new-zealands-rarest-parakeet-numbers-soar-in-nelson) — New Zealand Department of Conservation, 17 September 2026.
18. [Two Botswana villages paid to live alongside wildlife](https://wildimpact.earth/blog-harmony-with-wildlife/) — Wild Impact, November–December 2026.
19. [Solar-powered borehole transforms a Kenyan village](https://www.unicef.org/kenya/stories/water-life-solar-powered-borehole-transforms-lives-gunjiya-village-garissa-county) — UNICEF Kenya, 14 May 2026.
20. [Gene therapy vision gains hold for three years](https://neurosciencenews.com/gene-therapy-visual-restoration-32501/) — Neuroscience News (reporting University of Pennsylvania), 17 December 2026.
21. [Retinal implant restores partial reading vision](https://euhealthwire.com/article/subretinal-implant-partially-restores-vision-in-amd-patients) — EU Health Wire (reporting Inserm), 12 December 2026.
22. [Global malaria effort saved an estimated 15 million lives](https://news.un.org/en/story/2026/12/1168965) — UN News, December 2026.

## Automated discovery mechanism (design)

The page explains and simulates the intended discovery pipeline. It is presented honestly as a design with a labelled simulation on the 22 December 2026 snapshot; this static first version does not itself poll live feeds.

The designed pipeline has five steps:

1. **Collect** — read RSS feeds and public APIs from a registry of named publishers (the same publishers used by the story cards).
2. **Filter** — keep only genuinely positive stories with keyword and framing rules that reject misinformation, engagement bait, and manufactured positivity.
3. **Verify** — require a named source link, a place, and a date before a story can enter the feed.
4. **Rank** — order by freshness and regional balance so Indonesia, Southeast Asia, and world stories stay mixed.
5. **Publish** — regenerate the static feed on a schedule so new verified stories appear without manual page edits.

## Running it

Open `index.html` in any browser, or visit the live site. There is no build step and no account is needed to explore.

## Contributors

- Muiz — direction, story selection, and review.
- Muse — agent (model: Muse), human-supervised by Muiz.

## License

MIT. See [LICENSE](LICENSE).
