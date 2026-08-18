# Internal Linking Opportunity Identification

### A Walkthrough Guide

*Sam Torres — The SEO Mermaid*

## Before you open the notebook

This guide explains what the notebook is doing and why at each step — so you understand the decisions being made, not just how to run the code.

If you just want to run it, skip to [Quick Start](#quick-start). But this notebook has more configuration knobs than most, and understanding them will help you tune the output for your specific site.

## Preparing your data

This section tells you exactly what your CSV files need to look like before you open the notebook. Get this right first and everything else runs smoothly.

### This notebook uses one or two CSV files

**File 1 (required):** Your site crawl — same format as Notebook 1. **File 2 (optional but strongly recommended):** Your existing internal links — so the notebook can skip links you've already built.

### File 1: Your site crawl CSV

#### Option A: Screaming Frog export

**How to export:**

1.  Run a crawl of your site

2.  In the top menu: File > Export — exports the current view as CSV

3.  Make sure you're in the **Internal** tab with **HTML** filter active before exporting

4.  Save as .csv

**What the export contains (Screaming Frog defaults):**

| Column | What it is | Required? |
|---|---|---|
| `Address` | Full URL of the page | ✅ Required |
| `Title 1` | Page title tag | ✅ Required |
| `Meta Description 1` | Meta description | ✅ Strongly recommended |
| `H1-1` | First H1 heading | ✅ Strongly recommended |
| `Status Code` | HTTP status (200, 301, 404, etc.) | 👍 Nice to have — filters to live pages automatically |
| `Content Type` | MIME type | 👍 Nice to have — filters to HTML pages automatically |

**Bare minimum:** Address + Title 1. Works but produces lower-quality clusters and linking recommendations.

**Recommended setup:** Address + Title 1 + Meta Description 1 + H1-1 + Status Code + Content Type. This is the default SF export — no additional setup needed.

**What a good export looks like:**

```csv
Address,Content Type,Status Code,Title 1,Meta Description 1,H1-1
https://example.com/blog/seo-guide,text/html,200,The Complete SEO Guide,Everything you need to know about SEO.,The Complete SEO Guide
https://example.com/blog/keyword-research,text/html,200,Keyword Research for Beginners,How to find keywords for your content.,Keyword Research for Beginners
```

#### Option B: Custom CSV

Any CSV with a URL column and at least one text column. Update URL_COLUMN and TEXT_COLUMNS in the config cell to match your headers.

**Bare minimum:**

| Column | What it contains |
|---|---|
| A URL column | Full page URL (`https://example.com/page`) |
| At least one text column | Any descriptive text about the page |

**Config to update:**

URL_COLUMN = "your_url_column_name"

TEXT_COLUMNS = ["your_title_column", "your_description_column"]

### File 2: Existing internal links CSV (optional but strongly recommended)

Without this file, the notebook will recommend links that already exist on your site — not wrong, just noisy. With it, those pairs are automatically skipped.

**How to export from Screaming Frog:**

1.  After your crawl, go to Bulk Export > All Inlinks

2.  Save as .csv

**What it contains:**

| Column | What it is | Required? |
|---|---|---|
| `Source` | URL of the page containing the link | ✅ Required |
| `Destination` | URL being linked to | ✅ Required |
| Other columns | Anchor text, follow/nofollow, etc. | Ignored by the notebook |

**Important:** Screaming Frog's All Inlinks export can include external links (links pointing to other domains) depending on your crawl settings. If your existing link count looks much higher than expected, check your SF crawl settings — you may want to filter to internal links only before exporting, or export from the **Inlinks** tab within the Internal section instead.

**What a good inlinks export looks like:**

Source,Destination,Anchor Text,Type,Follow

https://example.com/blog/seo-guide,https://example.com/blog/keyword-research,keyword research,Hyperlink,true

https://example.com/about,https://example.com/contact,contact us,Hyperlink,true

The notebook only uses Source and Destination. Everything else is ignored.

### What makes good text input for embeddings

The embedding model converts your text into semantic vectors. Better text = better vectors = better linking recommendations.

**Good signals:**

-   Page titles — the clearest statement of what a page is about

-   Meta descriptions — add secondary context and related concepts

-   H1 headings — complement the title with slightly different phrasing

-   Body copy excerpts — first 200-300 words if available

**Noise to avoid:**

-   Navigation labels ("Home", "About", "Contact")

-   Footer boilerplate ("© 2024 Company Name")

-   Template phrases repeated across every page ("Read more", "Get started")

-   Cookie or privacy notice text

If linking recommendations look obviously wrong — pages that don't seem related getting matched together — the most common cause is template text dominating the embeddings. Check whether your titles or meta descriptions are heavily templated across page types.

### Checking your CSV before you run

1.  **Column names are case-sensitive.** Title 1 and title 1 are different. Confirm your config matches your actual headers exactly.

2.  **URLs should be full absolute URLs.** The notebook expects https://example.com/page, not /page. This is especially important for the existing links file — the source and destination URLs need to match the format in your crawl export exactly, or the deduplication won't work.

3.  **Check for empty rows or repeated headers.** Large Screaming Frog exports sometimes include summary rows at the bottom or duplicate header rows mid-file. Delete these before uploading.

4.  **Check your page count.** If your site has 300 pages and your export has 2,000 rows, you exported everything (including images, CSS, JS) rather than HTML-only. Re-export with the HTML filter active, or ensure your export includes Status Code and Content Type so the notebook can filter automatically.

5.  **For the inlinks file: make sure it's internal links only.** Open it and spot-check a few Destination URLs — they should all be on your own domain.

## The problem we're solving

Internal linking is one of the highest-leverage activities in technical SEO. A well-linked page gets crawled more reliably, signals its topical relevance more clearly, and sits more firmly within your site's content architecture. Despite all of this, most internal linking is done manually or with tools that match on keywords.

Manual review doesn't scale past a few hundred pages. And keyword matching only finds the obvious connections — it misses the semantic relationships that actually matter. A page about "content decay" and a page about "keeping articles evergreen" would match on almost no keywords, but they're clearly related and should be linked.

This notebook finds those semantic relationships at scale. It maps your content into topical neighborhoods, scores how similar pages are to each other within those neighborhoods, and surfaces specific linking opportunities with suggested anchor text — ready to hand to a content team or drop into a CMS workflow.

## The three-layer framework

This notebook is built on a three-layer ML pipeline. Understanding the layers is more valuable than understanding the specific code — once you have the mental model, you can apply it to other SEO problems.

### Layer 1: Embeddings — *What is similar?*

An embedding converts text into a vector — a list of numbers that captures its semantic meaning. Two pieces of content about the same thing will have vectors that are close together in vector space, even if they use completely different words.

This is the critical difference from keyword matching. Keyword matching looks for the same words. Embeddings look for the same *meaning*.

In practical terms: once your pages are embedded, similarity is *measurable*, not a judgment call. You can calculate exactly how close any two pages are on a scale from 0 (nothing in common) to 1 (identical) — across hundreds or thousands of pages, without reading any of them manually.

**The model this notebook uses by default:** Sentence Transformers' all-MiniLM-L6-v2. It runs locally, requires no API key, costs nothing, and produces 384-dimensional vectors that are more than sufficient for clustering and similarity scoring. The first run downloads the model (~90MB). After that it's cached and subsequent runs are instant.

**The OpenAI alternative** is available in the code as a commented-out block. If you want higher-quality embeddings and have an API key, uncomment it and set EMBEDDING_PROVIDER = 'openai'. The rest of the notebook is unchanged — the embedding step is the only thing that differs.

### Layer 2: Clustering — *What belongs together?*

Once every page is a point in vector space, k-means clustering groups the ones that belong together. The algorithm places k cluster centers in the space, assigns each page to its nearest center, then iteratively adjusts until the assignments stabilize.

The output is k topic neighborhoods — groups of pages that are semantically similar to each other and semantically distinct from other groups.

**Why cluster at all?** Two reasons.

First, it structures the similarity search efficiently. Without clustering, finding linking candidates would mean comparing every page to every other page — which scales as O(n²) and becomes very slow on large sites. By clustering first, we only compare pages within the same neighborhood. Pages in the same cluster are already topically related, which is exactly the kind of relationship that makes for a good internal link.

Second, it produces a structural map of your content. The clusters reveal how your site is *actually* organized by topic — not how you intended it to be organized, not how your navigation presents it, but what the content itself is actually about. This is often the most revealing part of the output for sites that have grown organically over time.

**Choosing N_CLUSTERS:** Unlike BERTopic (which discovers the number of clusters automatically), k-means requires you to set this upfront. A rule of thumb: start with sqrt(total_pages / 2). For a 200-page site, try 10. Adjust after you see the first results — increasing it produces more granular neighborhoods, decreasing it produces broader ones. Re-running from the clustering step is fast since you don't need to re-embed.

### Layer 3: LLM Synthesis — *What does it mean?*

Clustering and similarity scoring give you candidate pairs — pages that are semantically similar and not already linked. The LLM's job is to evaluate each pair and produce implementation-ready recommendations.

For each candidate, the LLM:

-   Confirms the link actually makes sense (similarity scores can be high between near-duplicate pages, or pages that share boilerplate template text — the LLM filters these out)

-   Suggests primary anchor text (3-6 words, descriptive)

-   Suggests an alternative anchor text option (useful for variety when linking to the same target from multiple pages)

-   Explains the SEO rationale in one sentence

-   Assigns a priority level

The output is not a list of pages to review. It's a list of specific links to add, with the anchor text written for you.

## What you need

**Your site crawl CSV (required):**

-   **Option A — Screaming Frog:** Run a crawl and export as CSV. The default export includes Address, Title 1, Meta Description 1, H1-1. You need at minimum the URL and title columns.

-   **Option B — Custom CSV:** Any CSV with a URL column and at least one text/content column. You'll map the column names in the config.

**Existing internal links CSV (optional but recommended):**

-   Export from Screaming Frog via Bulk Export > All Inlinks

-   The notebook uses this to skip recommending links that already exist

-   Without it, you'll see existing links in the output — not wrong, just noisier

**API key (for LLM synthesis, optional):**

-   OpenAI or Anthropic — add your key in the config cell

-   The notebook is fully useful without this step; the candidate list alone is actionable

-   With it, you get anchor text and rationale for each recommendation

## Step-by-step walkthrough

### Step 0: Install dependencies

sentence-transformers — the embedding model (free, runs locally)

scikit-learn — k-means clustering and cosine similarity math

pandas / numpy — data handling

matplotlib / seaborn — charts

umap-learn — 2D visualization of your content graph

openai / anthropic — LLM synthesis (only used in Step 6)

All of these install cleanly on Google Colab with no additional configuration. The heaviest download is the Sentence Transformers model (~90MB on first run).

### Step 1: Configuration

This is the only cell you need to edit. Here's what each setting does and when to change it.

**YOUR_SITE_CSV** — Path to your crawl export. If using Google Drive, the format is /content/drive/MyDrive/your_file.csv.

**EXISTING_LINKS_CSV** — Path to your internal links export. Optional but strongly recommended. Without it, you'll get recommendations for links that already exist on your site. Leave as an empty string "" to skip.

To get this file from Screaming Frog: after your crawl, go to Bulk Export > All Inlinks. The export includes Source and Destination columns — those are the defaults in the config. Note that Screaming Frog's inlinks export can include external links depending on your settings; if your existing link count seems low, check that you're exporting internal links only.

**URL_COLUMN and TEXT_COLUMNS** — Which columns contain the URL and the content to embed. For Screaming Frog, the defaults (Address, Title 1, Meta Description 1, H1-1) are correct. For a custom CSV, change these to match your column names. Run df.columns.tolist() in a new cell if you're not sure what your headers are.

**N_CLUSTERS** — How many topic neighborhoods to create. Start with sqrt(total_pages / 2) and adjust after seeing the first results. Too many clusters = neighborhoods that are too small to find pairs in. Too few = overly broad groupings that produce weak recommendations.

**SIMILARITY_THRESHOLD** — The minimum cosine similarity score to surface a linking candidate. Scores range from 0 to 1:

| Score | What it typically means |
|---|---|
| 0.90+ | Near-duplicate content — probably not a good link, may be a cannibalization signal |
| 0.70–0.89 | Highly related — strong linking candidates |
| 0.50–0.69 | Topically related — solid candidates, anchor text needs to be specific |
| Below 0.50 | Loosely related — generally not worth linking |

Start at 0.6. If you get hundreds of candidates, raise it. If you get fewer than 20, lower it. The right number depends on how semantically consistent your content is — a highly focused niche site will have naturally higher scores throughout.

**MAX_RECOMMENDATIONS** — Maximum linking recommendations per source page. Defaults to 3. This prevents any single page from becoming a hub of outgoing links, which would dilute the value of each individual link and look unnatural.

**URL_FILTER** — A string to filter URLs by. Set to /blog/ to only surface recommendations involving blog pages, for example. Useful for large sites where you want to run the analysis on one section at a time. Leave as "" to analyze the full site.

**MAX_LLM_CALLS** — The number of top candidates to send through LLM synthesis. Defaults to 50. Candidates are sorted by similarity score before the cap is applied, so you always get the strongest opportunities first. Increase this if you want more coverage; decrease it to reduce API costs.

### Step 2: Load and prepare data

The notebook loads your crawl CSV, filters to live HTML pages (status 200, content type text/html — Screaming Frog specific, skipped automatically if those columns aren't present), and combines your text columns into a single content field per page.

If you provided an existing links CSV, it builds a lookup set of (source_url, destination_url) pairs. Every candidate pair will be checked against this set later — if the link already exists, it's skipped.

**What to check after this step:** The page count output should roughly match the number of indexable HTML pages on your site. If it's much lower than expected, your TEXT_COLUMNS may not match your actual column names, or the status/content-type filter is being too aggressive. Run df.columns.tolist() to inspect your headers.

### Step 3: Generate embeddings

Every page's content is converted into a semantic vector using Sentence Transformers. The model reads the combined text from your TEXT_COLUMNS and outputs a 384-dimensional vector per page.

The first run downloads the model (~90MB, takes about 30 seconds). After that, the model is cached in your Colab session and subsequent runs are instant.

**Why pass title + meta description + H1?** These fields capture the primary topic signal of a page without including boilerplate navigation text, footer content, or other noise that would muddy the embeddings. If you have richer structured content available — body copy, category labels, structured data fields — you can add those to TEXT_COLUMNS for better results. More content generally means better embeddings, with diminishing returns past a few hundred words per page.

**Saving embeddings to avoid re-running:**

If you have a large site or expect to tune settings and re-run multiple times, save your embeddings to disk after this step:

```python
import numpy as np
np.save("embeddings_internal.npy", embeddings)
# To reload: embeddings = np.load("embeddings_internal.npy")
```

This way, if Colab disconnects or you want to re-cluster with different settings, you reload the embeddings in seconds rather than re-running the full embedding step.

### Step 4: Cluster into topical neighborhoods

K-means groups your pages into N_CLUSTERS topic neighborhoods. The algorithm runs on normalized embeddings — normalizing to unit length means clustering is based on the *direction* of each vector (its semantic orientation) rather than its magnitude, which can vary based on content length.

**Reading the cluster summary:** Each row is a topic neighborhood. The page count tells you how many of your pages fall into it. A very uneven distribution — one cluster with 80 pages and several with 2 or 3 — usually means N_CLUSTERS is too high. A very uniform distribution across many clusters often means it's about right.

**The cluster output is itself valuable.** Even before you run the similarity scoring or LLM synthesis, the cluster assignments reveal the structural shape of your content. Pages that cluster together are your implicit topic hubs — whether or not they're currently linked that way.

### Step 5: Visualize your content graph

Two visualizations:

**Cluster size bar chart** — how your pages are distributed across topic neighborhoods. Useful for spotting whether your content investment is balanced across topics or heavily skewed toward one area.

**UMAP topic map** — UMAP (Uniform Manifold Approximation and Projection) reduces your 384-dimensional embeddings to 2D so you can see the content graph as a map. Each dot is a page. Pages that are close together are topically similar. The cluster labels are placed at the centroid of each neighborhood.

UMAP runs separately from the clustering step — the 2D layout is for visualization only and doesn't affect the similarity scoring or recommendations. It typically takes 30-60 seconds.

**What to look for on your content map:**

-   Isolated dots far from any cluster center — pages that don't fit neatly into your topic architecture. These are candidates for consolidation, redirects, or deeper topic development.

-   Very dense clusters — topics where you have significant coverage. Make sure these pages are well-linked to each other — this notebook will help with that.

-   Clusters that sit close together in UMAP space — topic neighborhoods that are semantically adjacent. Cross-cluster links between these areas can be valuable, though this notebook focuses on within-cluster links.

Both charts are saved as PNG files in your Colab session. Download them from the left sidebar file browser.

### Step 6: Find similar page pairs (linking candidates)

This is the core of what makes this notebook different from a keyword match tool.

For each cluster, the notebook calculates cosine similarity between every pair of pages in that neighborhood. For each page, it takes the top TOP_N_SIMILAR most similar other pages, filters to those above SIMILARITY_THRESHOLD, and caps at MAX_RECOMMENDATIONS per page.

Each candidate pair is then checked against your existing links set. If the link already exists in either direction, it's skipped.

**Why within-cluster only?** The clustering step already tells us which pages belong to the same topical territory. Searching for similar pages only within clusters means every recommendation is topically coherent — you're not surfacing links between pages that happen to share a few words but are genuinely about different things.

Links that cross cluster boundaries — for example, a hub page linking out to pages in multiple clusters — are a deliberate architectural decision better made by a human than by similarity scoring. This notebook focuses on the within-cluster opportunity, which is where the highest-density quick wins typically live.

**Reading the candidates output:** The table shows source_url, target_url, similarity_score, and cluster. Higher scores are stronger candidates. The table is sorted by similarity score descending. Scan the top entries before running LLM synthesis — if they look obviously wrong (near-duplicate pages, unrelated content despite the score), adjust SIMILARITY_THRESHOLD upward.

### Step 7: LLM Synthesis — Anchor text and prioritization

The LLM evaluates each candidate pair and produces a structured recommendation. The prompt includes both pages' content and asks for a JSON response with five fields:

**makes_sense** — A boolean. This is the most important field. Cosine similarity measures how close two vectors are, but it can be fooled by pages that share boilerplate (site-wide template text, repeated calls to action, similar navigation labels). The LLM reads the actual content and decides whether the link is genuinely meaningful. Pairs where makes_sense is false are excluded from the final output.

**anchor_text** — Primary recommended anchor text, 3-6 words, descriptive. The LLM generates this based on what the target page is actually about, which is more reliable than trying to pick anchor text manually at scale.

**anchor_text_alt** — A second anchor text option. Useful when you're building multiple links to the same target page from different source pages — varying your anchor text looks more natural and avoids over-optimization signals.

**seo_rationale** — One sentence explaining why this link is valuable. Useful for communicating recommendations to a content team or stakeholder who wasn't in the room when you ran the notebook.

**priority** — High, medium, or low, based on topical relevance and the strength of the semantic relationship.

**Cost estimate:** At the default cap of 50 LLM calls, expect roughly \$0.10--0.30 with GPT-4o and a few cents with Claude Haiku. This is cheap enough to run as a quarterly maintenance task.

### Step 8: Final output — Implementation-ready linking plan

The output is sorted by priority (high first) then similarity score (highest within each tier). Each recommendation prints as:

🔴 [HIGH] Cluster 3 — Similarity: 0.847

FROM: /blog/content-freshness-guide

TO: /blog/how-to-update-old-content

Anchor text: "updating existing content"

Alt anchor: "content refresh strategy"

Rationale: Both pages address content maintenance; linking reinforces topical depth in the content strategy cluster.

**The output CSV** (internal_linking_plan.csv) has one row per valid recommendation with columns for source URL, target URL, both anchor text options, priority, similarity score, cluster, and rationale. This file is designed to be handed directly to a content team or imported into a CMS workflow without further processing.

If you didn't run LLM synthesis (no API key), the raw candidates CSV is exported instead — every pair above the similarity threshold, without anchor text or validation. Still useful as a starting point for manual review.

### Step 9: Cluster preview and full export

A text-based summary of each cluster — URLs and content previews — useful for understanding your content architecture without looking at a chart, and for communicating topic neighborhoods to stakeholders.

The full clustered dataset (all_pages_clustered.csv) exports every page with its cluster assignment. This is useful for:

-   Spotting orphaned or thin topic areas

-   Auditing your content architecture against your intended strategy

-   Feeding cluster data into your content planning or editorial calendar

## Common issues and fixes

| Issue | Likely cause | Fix |
|---|---|---|
| Too many candidates | Threshold too low | Raise `SIMILARITY_THRESHOLD` to 0.7 |
| Too few candidates | Threshold too high or clusters too small | Lower threshold to 0.5, or lower `N_CLUSTERS` |
| Existing links not filtering | Column name mismatch | Check `INLINK_SOURCE_COL` and `INLINK_DEST_COL` against your CSV |
| Most results have `makes_sense: false` | Near-duplicate content or heavy boilerplate | Check for thin or templated content; may be a consolidation issue |
| Anchor text feels generic | Thin content in `TEXT_COLUMNS` | Add richer content columns if available |
| Colab times out or disconnects | Large dataset | Save embeddings after Step 3; use `URL_FILTER` to process sections |
| Page count unexpectedly low | Column name mismatch or aggressive filtering | Run `df.columns.tolist()` and check config |

## Quick start

1.  Open the notebook in Google Colab

2.  Upload your crawl CSV — and your existing inlinks CSV if you have it

3.  Edit the CONFIGURATION cell:

    -   Set YOUR_SITE_CSV and optionally EXISTING_LINKS_CSV

    -   Check URL_COLUMN and TEXT_COLUMNS match your CSV headers

    -   Adjust N_CLUSTERS and SIMILARITY_THRESHOLD if needed

    -   Add an LLM API key for anchor text recommendations (optional)

4.  Runtime > Run all

5.  Download internal_linking_plan.csv from the file browser

Expect about 5-10 minutes for a site of a few hundred pages.

## Tuning guide

Run the notebook once with defaults, then use this:

**Too many results (hundreds of candidates)?**

-   Raise SIMILARITY_THRESHOLD to 0.7 or 0.75

-   Lower MAX_RECOMMENDATIONS to 2

**Too few results (fewer than 20 candidates)?**

-   Lower SIMILARITY_THRESHOLD to 0.5

-   Lower N_CLUSTERS so neighborhoods are larger and contain more candidate pairs

-   Remove URL_FILTER if set

**Results feel too broad (recommendations between pages that aren't really related)?**

-   Raise SIMILARITY_THRESHOLD

-   Add richer content to TEXT_COLUMNS if available

-   Increase N_CLUSTERS for more granular neighborhoods

**Results feel too narrow (missing obvious relationships)?**

-   Lower SIMILARITY_THRESHOLD

-   Decrease N_CLUSTERS

-   Check that your TEXT_COLUMNS are capturing meaningful content, not mostly boilerplate

## What comes next

**Implement in batches.** Don't add all recommended links at once. Start with high-priority recommendations, let them process for 4-8 weeks, then move to medium-priority. This gives you a cleaner read on impact and keeps the changes looking natural.

**Re-run quarterly.** As you publish new content, the linking landscape shifts. New pages won't be automatically connected to related existing content. Running this notebook quarterly keeps your internal link graph current as the site grows.

**Use the cluster map for your content calendar.** The topic neighborhoods you've identified here represent the actual structure of your content — not your intended architecture, but what's really there. Clusters that are large but underperforming in search may have a linking or differentiation problem. Clusters that are small but represent high-value topics may need more content development.

**Look at the orphaned pages.** Pages that didn't score well in the similarity ranking — low similarity to everything around them — often signal a deeper problem: content that's too thin to embed meaningfully, pages that don't belong in the current architecture, or topics that need more supporting content before they can link to anything effectively.

*Sam Torres — The SEO Mermaid*
