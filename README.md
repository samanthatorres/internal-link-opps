# Internal Linking Opportunities

Three Google Colab notebooks that find internal linking opportunities using embeddings and similarity scoring, not manual page-by-page review. Upload a crawl export, run the cells, get back a ranked list of page pairs that should be linked, sorted by how similar they are and how confident the model is that the link makes sense.

No local setup, no Python environment to manage. Everything runs in the browser on Google's hardware. `rising-tide.ipynb` costs nothing to run; the other two spend a few cents to a few dollars on an LLM call, entirely under your control.

## Why similarity scoring instead of manual review

Finding internal linking opportunities by hand means reading pages and guessing at relatedness, which doesn't scale past a few dozen pages and misses connections that aren't obvious from titles alone. These notebooks embed every page into a semantic vector, cluster pages into topic neighborhoods, then score every pair within a neighborhood by cosine similarity. The full reasoning behind this is in [WALKTHROUGH.md](WALKTHROUGH.md).

## The three tiers

Each tier builds on the one before it. Start with Rising Tide; move up only if you need what the next tier adds.

| Notebook | What it adds | Cost |
|---|---|---|
| [`rising-tide.ipynb`](rising-tide.ipynb) | Embeddings, clustering, and a ranked CSV of linking candidates by similarity score | Free, fully local |
| [`open-water.ipynb`](open-water.ipynb) | LLM validation that each link actually makes sense, primary and alternative anchor text, SEO rationale, priority tier, capped spend | ~$0.01–0.08 per run |
| [`deep-sea.ipynb`](deep-sea.ipynb) | No LLM call cap, Screaming Frog pre-computed embeddings as an input option, OpenAI embeddings as an alternative | A few dollars, scales with site size |

All three tiers use the same clustering approach: K-Means over Sentence Transformers embeddings. What changes between tiers is what happens to the candidates after clustering. Rising Tide gives you a ranked CSV to review by hand. Open Water and Deep Sea send the top candidates to an LLM, which filters out pairs that only look related (near-duplicates, shared boilerplate) and writes the anchor text and rationale for you.

## What you need

- A CSV export of your site (Screaming Frog or a custom crawler)
- Optionally: an export of your existing internal links, to skip pairs that are already linked
- For Open Water or Deep Sea: an OpenAI or Anthropic API key

Screaming Frog's default export works with zero configuration: crawl, **File → Export**, make sure you're on the **Internal** tab with the **HTML** filter active, save as CSV. For existing links, use **Bulk Export → All Inlinks**. Using a different crawler or a custom dataset is fine too, you just remap the column names in the configuration cell. Full details, including what a good export looks like, are in [WALKTHROUGH.md](WALKTHROUGH.md).

## Running one

1. Open the notebook in Colab: **File → Open notebook → GitHub**, then paste this repo's URL.
2. **File → Save a copy in Drive.** You want your own copy so your edits stick.
3. Edit the configuration cell: file paths, column names, thresholds.
4. **Runtime → Run all.**
5. Come back in a few minutes.

## Tuning

**All tiers**

* `N_CLUSTERS` (default 10): how many topic neighborhoods K-Means creates. Rule of thumb: `sqrt(total_pages / 2)`, adjusted after your first run. Re-running from the clustering step is fast since you don't re-embed.
* `SIMILARITY_THRESHOLD` (default 0.6): the minimum cosine similarity to surface a candidate. Raise it if you're getting too many marginal pairs; lower it if too few candidates come back. As a rough guide: 0.90+ often means near-duplicate content rather than a genuine link opportunity, 0.70–0.89 is a strong candidate, below 0.50 usually isn't worth linking.
* `MAX_RECOMMENDATIONS` (default 3): the cap on how many links get recommended per source page.
* `URL_FILTER`: optionally restrict the whole run to one section of the site, e.g. `/blog/`.

**Open Water only**

* `MAX_LLM_CALLS` (default 50): caps how many candidates get sent to the LLM, sorted by similarity score. This is the spend control.

The [tuning guide in WALKTHROUGH.md](WALKTHROUGH.md#tuning-guide) covers what to do when candidates feel generic, when existing links aren't filtering correctly, and how to interpret a low page count after loading.

## What you get back

Every tier renders a content graph map inline, then exports CSVs:

* `all_pages_clustered.csv`: every page with its cluster assignment
* Rising Tide: `internal_linking_candidates.csv`, ranked by similarity score, no anchor text
* Open Water / Deep Sea: `internal_linking_plan.csv`, prioritized, with primary and alternative anchor text and a one-sentence rationale per link

## Reading the output

A high similarity score means two pages are about the same thing, not that linking them is automatically a good idea. Near-duplicate pages (0.90+) are more often a consolidation signal than a linking opportunity. Open Water and Deep Sea's `makes_sense` filter catches most of this, but Rising Tide's raw candidate list should get a human pass before you implement anything from it.

Implement in batches rather than all at once. Adding dozens of new internal links to a site simultaneously looks unnatural and makes it hard to tell what worked. Start with the highest-priority recommendations, let them settle for a few weeks, then move to the next batch.

## Your data stays yours

Rising Tide runs entirely inside your Colab session: nothing about your site leaves the notebook except the files you explicitly download. Open Water and Deep Sea send only the candidate page pairs, already filtered down by similarity, to whichever LLM provider you configure, for the anchor text step alone.

Clear your outputs before sharing a copy of a notebook you have run. Charts and printed candidate tables embed real page data directly in the `.ipynb` file. Use **Edit → Clear all outputs**, then save, before you share a link, email the file, or commit it to a public repo. The same applies to Colab's link sharing: "Anyone with the link" exposes whatever is currently sitting in the output cells.

## License

Released under the [MIT License](LICENSE). Free to use, copy, modify, and redistribute, including commercially. Provided as is, with no warranty.
