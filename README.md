# AI Citation Patterns — May 2026

> The dataset from this study is now maintained in the consolidated [ai-search-datasets](https://github.com/danishashko/ai-search-datasets/tree/main/ai-citation-patterns) repo alongside newer studies. This repo keeps the full pipeline, notebooks, and charts.


**153,425 citations. 5,000 queries. 6 AI platforms.**

This repo contains the dataset, analysis scripts, and findings from a large-scale study of how AI search platforms select and cite web content.

**Read the full article:** [Google Killed Text Fragments in AI Mode. Here Is What 153,425 Citations Say to Do About It](https://organikpi.com/blog/seo-strategy/ai-mode-text-fragments-dead-153425-citations/)

---

## What This Study Covers

We ran 5,000 queries across six AI platforms and recorded every cited URL, decoding the `#:~:text=` text fragment whenever the platform exposed one. Most fragments hold the first and last few words of the cited passage, so passage length is measured on the source page. Key findings:

- **Google AI Mode** dropped text fragment exposure entirely (was 70.9% in March 2026, now 0%).
- **Gemini** expanded fragment coverage to 84.1% — the only one of the six platforms that still shows which passage it cited.
- **ChatGPT cited URLs overlap Google top-10 at just 4.2%.** Classical SEO does not transfer to ChatGPT.
- **Median cited passage: 43 words.** The middle half runs 37 to 49 words, and about seven in ten passages hold two or more full sentences (10,179 Gemini passages).
- **Cited passages lean toward the top.** They start 37% down the page on average, and 74.9% start in the first half.
- **The median dated page Gemini cites is 298 days old**, and 38% of its dated pages are from 2024 or earlier.

---

## Platforms

| Platform | Citations | Fragment coverage | SERP URL overlap |
|---|---|---|---|
| Google AI Mode | 88,392 | 0% | 22.5% |
| Grok | 30,676 | 0% | 14.1% |
| Gemini | 13,487 | 84.1% | 41.1% |
| Microsoft Copilot | 8,779 | 0% | 23.7% |
| Perplexity | 8,562 | 0% | 39.4% |
| ChatGPT | 3,529 | 0% | 4.2% |
| **Total** | **153,425** | | |

---

## Repo Structure

```
data/
  parsed/
    citations.csv          # 153,425 citation rows: URL, platform, query, fragment, cited_text
    answers.csv            # Raw AI answers per query per platform
    serp.csv               # Organic SERP top-10 for each query
    source_pages.csv       # Scraped source pages for positional analysis
  analysis/
    summary_stats.json
    domain_frequency.csv
    citation_vs_serp_rank.csv
    positional_distribution.csv
    passage_lengths.csv        # Length, position and readability of each cited passage
    readability_per_sentence.csv  # Scores of the fragment markers, not the passages
    readability_stats.json        # Same
    sentence_length_stats.csv     # Word counts of the fragment markers, not the passages
    freshness_dates.csv
    freshness_stats.json
    platform_overlap.csv
    category_breakdown.csv
queries/
  queries.csv              # 5,000 queries used in this study
scripts/
  01_collect_ai_mode.py    # Collect AI Mode citations via Bright Data scraper
  02_collect_gemini.py     # Collect Gemini citations + text fragments
  02b_collect_serp.py      # Collect organic SERP top-10 for each query
  03_parse_text_fragments.py  # Decode #:~:text= fragments
  04_scrape_source_pages.py   # Scrape source pages for positional analysis
  05_analyze_patterns.py      # Core statistical analysis
  06_generate_charts.py       # Initial chart generation
  07_readability_analysis.py  # Readability of the fragment markers
  08_freshness_analysis.py    # Content age analysis
  09_generate_v2_charts.py    # Final publication charts (reports/v2/)
  10_measure_passages.py      # Find each cited passage on its source page and measure it
notebooks/
  01_methodology.ipynb     # Study design and methodology walkthrough
  02_findings.ipynb        # Interactive findings exploration
reports/
  v2/                      # Publication-ready charts (PNG, 2x scale)
article/
  article.md               # Full research article
  article_linkedin.md      # LinkedIn-formatted version
```

---

## Quickstart (data already included)

```bash
git clone https://github.com/danishashko/ai-citation-patterns
cd ai-citation-patterns
pip install -r requirements.txt

# Run analysis on the included dataset
python scripts/05_analyze_patterns.py

# Regenerate charts
python scripts/09_generate_v2_charts.py
```

**To collect fresh data** you need a [Bright Data](https://brightdata.com) account with access to the Google AI Mode and SERP scrapers:

```bash
cp .env.example .env
# Edit .env and add your BRIGHTDATA_API_KEY
python scripts/01_collect_ai_mode.py --limit 50
```

---

## Data Schema

### `citations.csv`

| Column | Description |
|---|---|
| `query` | Search query |
| `platform` | ai_mode / gemini / chatgpt / perplexity / copilot / grok |
| `url` | Cited URL |
| `domain` | Extracted domain |
| `fragment_raw` | Raw `#:~:text=` fragment (Gemini only, May 2026) |
| `cited_sentence` | Start marker: the first few words of the cited passage |
| `text_end` | End marker: the last few words of the passage |
| `cited_passage` | Both markers together. The full passage is the text between them on the source page |
| `cited_sentence_word_count` | Words in the two markers. This is not the length of the passage, see `passage_lengths.csv` |
| `answer_id` | Foreign key to answers.csv |

### `serp.csv`

| Column | Description |
|---|---|
| `query` | Search query |
| `url` | Organic result URL |
| `rank` | Position 1-10 |
| `domain` | Extracted domain |

---

## Prior Study

March 2026 (42,971 citations, 520 queries, Google AI Mode only): [grounding-citation-analysis](https://github.com/danishashko/grounding-citation-analysis)

---

## Citation

```
Shashko, D. (May 2026). AI Citation Patterns: 153,425 citations across 6 AI platforms.
https://github.com/danishashko/ai-citation-patterns
```

---

## License

MIT
