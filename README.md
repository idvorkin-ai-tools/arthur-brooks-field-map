# Arthur Brooks — Field Map

A dark, single-purpose explainer site for the work of **Dr. Arthur C. Brooks** — Harvard social scientist, *The Atlantic*'s "How to Build a Life" columnist, and host of the *Office Hours* podcast.

**Live:** https://idvorkin-ai-tools.github.io/arthur-brooks-field-map/

One page per big idea. Each page pins the primary source at the top, frames the argument in our own words, and quotes Brooks directly — every quote verified against the original and linked back.

## Structure

- `index.html` — the hub: two-color legend (amber = the diagnosis / cyan = the prescription), filterable card clusters, a localStorage reading log.
- `paper.css` — shared stylesheet for the interior pages.
- `casts/` — *Office Hours* episodes: **Ending Your Phone Addiction**, **The Lie That's Keeping You Addicted to Work**, **The 9-Step Evening Protocol**, **3 Ways to Want Less**, **Metacognition** — plus `all-episodes.html`, a complete index of all 119 channel uploads.
- `books/` — all five: *The Meaning of Your Life* (2026, latest), *The Happiness Files* (2025), *Build the Life You Want*, *From Strength to Strength*, *Love Your Enemies*.
- `ideas/` — the core models: the three happiness macronutrients, the reverse bucket list.
- `column/` — *The Atlantic*'s "How to Build a Life": a curated theme tour plus `all-articles.html`, the complete 283-item archive (2020–2025).

Cast pages are built from the episode transcripts (pulled via `yt-dlp` auto-subs, cleaned); the episode and article indexes are enumerated from the YouTube channel and The Atlantic's column index + the Wayback Machine.

## Editorial rules

- **Framing is ours; quotes are his.** Every line in quotation marks is a verbatim Brooks quote verified against a real source (book, column, talk, or podcast) and linked in its `.cite`.
- **No fabricated quotes.** If exact wording can't be verified, it's paraphrased in plain prose and attributed — never dressed up in quotation marks.
- The original always wins. If a page misreads an idea, go read (or watch) the source.

Not affiliated with Arthur C. Brooks. Built July 2026 as one of a family of "field map" explainer sites.
