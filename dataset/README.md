# The Sleeping Past — Episode Catalog Dataset

Long, calm history narrations made to fall asleep to — ordinary people's daily life in the past, told slowly.

- Channel: [The Sleeping Past](https://www.youtube.com/channel/UCYA_Qy1WpqSAxUqGxJXipiQ)
- Contents: every public video on the channel — 56 rows
  (23 long episodes, 33 Shorts), latest published 2026-12-26.
- Files: `the-sleeping-past-episodes.csv` and `the-sleeping-past-episodes.json` (same rows).
- Fields: episode number (long-form sequence in publish order; Shorts
  and compilations unnumbered), title, topic,
  duration (seconds/minutes), publish date, watch URL, type
  (`long` > 180s, otherwise `short`), video ID.
- Source: YouTube Data API, public information only.
- Updates: refreshed daily as new episodes publish; unchanged catalogs
  do not produce new versions.
- License: CC BY 4.0. Please credit The Sleeping Past and link the channel.
