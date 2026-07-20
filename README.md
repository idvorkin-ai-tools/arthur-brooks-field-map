# Arthur Brooks — Field Map

A dark, single-purpose explainer site for the work of **Dr. Arthur C. Brooks** — Harvard social scientist, *The Atlantic*'s "How to Build a Life" columnist, and host of the *Office Hours* podcast.

**Live:** https://idvorkin-ai-tools.github.io/arthur-brooks-field-map/

One page per big idea. Each page pins the primary source at the top, frames the argument in our own words, and quotes Brooks directly — every quote verified against the original and linked back.

## Structure

- `index.html` — the hub: two-color legend (amber = the diagnosis / cyan = the prescription), filterable card clusters, a localStorage reading log.
- `paper.css` — shared stylesheet for the interior pages.
- `casts/` — *Office Hours* episodes (seeded with **Ending Your Phone Addiction**).
- `books/` — the trilogy: *From Strength to Strength*, *Build the Life You Want*, *Love Your Enemies*.
- `ideas/` — the core models: the three happiness macronutrients, the reverse bucket list.
- `column/` — *The Atlantic*'s "How to Build a Life."

## Editorial rules

- **Framing is ours; quotes are his.** Every line in quotation marks is a verbatim Brooks quote verified against a real source (book, column, talk, or podcast) and linked in its `.cite`.
- **No fabricated quotes.** If exact wording can't be verified, it's paraphrased in plain prose and attributed — never dressed up in quotation marks.
- The original always wins. If a page misreads an idea, go read (or watch) the source.

Not affiliated with Arthur C. Brooks. Built July 2026 as one of a family of "field map" explainer sites.
