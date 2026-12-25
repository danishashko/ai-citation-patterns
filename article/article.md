# Google Killed Text Fragments in AI Mode. Here Is What 153,425 Citations Say to Do About It.

*By Daniel Shashko | May 2026 | [LinkedIn](https://www.linkedin.com/in/daniel-shashko/) | [Live version](https://organikpi.com/blog/seo-strategy/ai-mode-text-fragments-dead-153425-citations/) | [Code and data](https://github.com/danishashko/ai-citation-patterns)*

---

## Actionable Tips for Experts (Read This First)

If you only have five minutes, here is what to do this week. Every claim ties to data later in the article.

1. **Stop scraping `#:~:text=` fragments out of AI Mode URLs.** AI Mode now ships zero [text fragments](https://organikpi.com/blog/geo-ai-search/decoded-42971-ai-citations-google-research/) in its citation URLs. The trick that still worked in March 2026 is gone. Your monitoring scripts are returning empty strings.
2. **Pivot your fragment scraping to Gemini.** Gemini moved the other way. 84.1% of Gemini citation URLs now carry the fragment, up from 51.8%. Gemini is the new passage-level signal source.
3. **Front-load your factual claims.** Across 9,968 matched Gemini citations, the mean position of a cited passage is at 37% of the page. Three quarters start in the top half.
4. **Write passages that stand on their own.** The median passage Gemini cites is 43 words, and about seven in ten hold two or more full sentences. A short paragraph that answers one question fits that shape. Our guide to [clear, single-claim sentences](https://organikpi.com/blog/content-strategy/atomic-sentence-seo-ai-citations/) covers how to write one.
5. **Optimize separately for AI Mode and Gemini.** They share only 4.66% of cited domains (Jaccard 0.0466). Same parent company, almost no source overlap.
6. **Do not chase a readability score.** Cited passages have [a median Flesch score of 43](https://organikpi.com/blog/content-strategy/bimodal-readability-ai-search/), which counts as difficult. Uncited passages on the same pages score almost the same, so the score is not a target.
7. **For Perplexity and Copilot, double down on traditional ranking.** Perplexity has 50.3% domain overlap with the organic top-10. Copilot has the lowest mean rank when found (3.07).
8. **For ChatGPT, you cannot win through Google rankings alone.** Only 4.2% of ChatGPT URL citations rank in the organic top-10. [Bing shows a similar pattern](https://organikpi.com/blog/geo-ai-search/chatgpt-citations-bing-overlap-study/), with 10.2% of cited URLs in its top 20. Brand mentions on high-authority sites matter more than backlinks here.
9. **Treat [YouTube](https://organikpi.com/blog/distribution/youtube-reddit-wikipedia-ai-citation-dominance/) and Reddit as primary citation surfaces.** YouTube alone got 9,868 citations (69% of queries hit it at least once). Reddit got 6,595. If you are not creating video and community content, you are skipping the two largest citation pools.
10. **Do not treat a recent date as a requirement.** The median dated page Gemini cites is 298 days old, and 38% of its dated pages are from 2024 or earlier. We have no page dates for the other five platforms.
11. **Track citations per platform, not in aggregate.** Grok returns 35.79 citations per query. Gemini returns 7.06. Aggregate stats hide the per-platform behavior you need to act on.

---

## TL;DR

>

---

## Why This Study Exists, Round Two

In March 2026 I published [a study](https://organikpi.com/blog/geo-ai-search/decoded-42971-ai-citations-google-research/) on 520 queries across 6 AI platforms (42,971 citations). The headline finding was that AI Mode and Gemini were both leaking the cited passage inside the URL itself, via the [Web Text Fragments](https://web.dev/articles/text-fragments) anchor (`#:~:text=`). At the time, AI Mode hit 70.9% fragment coverage and Gemini hit 51.8%. That gave us our first passage-level look at what Google cites.

Two months later, I ran the whole pipeline again. Bigger query set (5,000 instead of 520). Same six platforms. Same parsing logic. The results say two things very clearly.

**One: Google quietly killed text fragments in AI Mode.** Out of 88,392 [AI Mode citations](https://organikpi.com/blog/technical-seo/decode-ai-mode-text-fragments-tutorial/), none carry a `#:~:text=` fragment. Either Google flipped a flag or shipped a different citation renderer between March and May 2026. Either way, the breadcrumb is gone.

**Two: Gemini doubled down on fragments.** Gemini coverage went up from 51.8% to 84.1%. Gemini is now the only platform of the six that exposes which passage got pulled.

That single change reorders the SEO playbook for AI search. The old "scrape AI Mode for the cited passage" trick is dead. The new passage-level signal lives on Gemini. And the broader question, which pages get cited, has new answers at the larger sample size.

The chart below shows what happened in two months.

![Fragment death](../reports/v2/01_fragment_death.png)

---

## How the Fragment Trick Used to Work

For background, here is the mechanism that AI Mode quietly turned off.

Google's [Web Text Fragments](https://web.dev/articles/text-fragments) spec lets a URL point to a specific passage on a page. When the browser opens the URL, it scrolls to and highlights that passage. The format is:

```
#:~:text=[prefix-,]textStart[,textEnd][,-suffix]
```

In March 2026, most AI Mode citation URLs looked like this:

```
https://www.healthline.com/nutrition/intermittent-fasting-guide#:~:text=Intermittent%20fasting%20is%20an%20eating%20pattern%20that%20cycles%20between%20periods%20of%20fasting%20and%20eating
```

Decode that fragment and you get the text Google pointed to. This one holds a full sentence. Most hold only the first and last few words of a longer passage:

```
Intermittent fasting is an eating pattern that cycles between periods of fasting and eating
```

No NLP guessing. Google was telling you what it cited.

Then it stopped. As of the May 2026 collection window, AI Mode citation URLs are bare:

```
https://www.healthline.com/nutrition/intermittent-fasting-guide
```

Same source. Same domain. No more passage pin. Gemini went the opposite direction and now embeds fragments in 84.1% of citations, so the same trick still works on Gemini. We process Gemini fragments to recover passage-level data for findings 2, 3 and 7 in this article.

---

## Architecture: Three Layers, Six Platforms

```mermaid
flowchart TD
    A[5000 Queries queries.csv] --> B[Layer 1: Bright Data 6 Platform Scrapers]
    B --> D[Raw JSON Snapshots data/raw/*.json]
    D --> F[Layer 2: Text Fragment Parser 03_parse_text_fragments.py]
    F --> G[citations.csv 153,425 rows]
    G --> H[Layer 2b: Source Page Scraper 04_scrape_source_pages.py]
    H --> I[source_pages.csv positions and structure]
    G --> J[Layer 3: Statistical Analysis 05_analyze_patterns.py]
    I --> J
    J --> K[summary_stats.json plus 8 CSVs]
    K --> L[09_generate_v2_charts.py]
    L --> M[Publication Charts reports/v2/]
```

**Why Bright Data instead of the Gemini API?** The public Gemini developer API returns different answers and different citations from what real users see on the web app. We scrape the actual user-facing surface for every platform through residential proxies. That keeps the data faithful to what users (and your customers) actually see.

---

## Methodology

### Query Set

5,000 queries across 25 categories: health, finance, tech, career, fitness, travel, food, legal, parenting, history, science, education, economics, business, marketing, environment, politics, psychology, lifestyle, ecommerce, real estate, law firm marketing, geo strategy, ai research, saas. Query types favor the kinds of prompts that trigger AI grounding: informational ("what is X"), instructional ("how to do X"), and comparison ("X vs Y").

### Data Collection

All 5,000 queries were sent to each of the 6 platforms through Bright Data scrapers. Each scraper returned the answer text, the citation array, and the inline link positions in the answer.

| Platform | Citations | Queries Answered | Mean per Query |
|---|---|---|---|
| AI Mode | 88,392 | 4,913 | 17.99 |
| Grok | 30,676 | 857 | 35.79 |
| Gemini | 13,487 | 1,911 | 7.06 |
| Copilot | 8,779 | 868 | 10.11 |
| Perplexity | 8,562 | 970 | 8.83 |
| ChatGPT | 3,529 | 183 | 19.28 |

The big spread in "queries answered" is real. ChatGPT only returned cited responses for 183 of the 5,000 queries because it routes most simple factual questions through its own knowledge instead of grounded search. AI Mode returned cited responses for 4,913 queries (98.3%). Grok answered 857 queries but returned 35.79 citations per query, the highest in the set, so it still ends up at 20% of the total dataset by volume.

### Parsing Cited Passages

For Gemini citations, we decode the `#:~:text=` fragment. In most cases it holds two short markers, the first few words of the passage (`textStart`) and the last few (`textEnd`). Everything between them is the cited passage. AI Mode no longer ships fragments, so we treat AI Mode at the URL and domain level only.

To measure a passage, we find both markers in the text of the source page and count every word from the first to the last. That worked for 10,179 of the 11,346 fragments (89.7%). The rest had no saved page, a page whose text had changed, or a marker that did not match. About 3% come out longer than 100 words. Most of those are false matches, which is why we report medians.

### Matching Passages to Source Pages

For each Gemini fragment, we fetch the source page and locate the opening words of the cited passage by:

1. Exact substring match (primary)
2. Token overlap of 60% or higher (fallback for paraphrased citations)

Position in the document is `block_index / total_blocks`, where blocks are paragraphs, headings, list items, and table rows. We matched 9,968 of the 11,346 fragments (87.9%).

### What We Tested

| Question | Test | Threshold |
|---|---|---|
| Do citations cluster near the top? | One-sample t-test, mean position less than 0.5 | p < 0.05 |
| How long are cited passages? | Distribution analysis | n/a |
| How much do platforms overlap? | Jaccard similarity on domains | n/a |
| Does AI alignment with organic SERP differ by platform? | Per-platform overlap rates | n/a |
| Has freshness behavior shifted? | Year-of-publication distribution | n/a |

---

## How We Compare to Prior Work

| Study | Sample | Granularity | Method | Unique Contribution |
|---|---|---|---|---|
| **This study (May 2026)** | 5,000 queries, 153,425 citations, 6 platforms | URL plus passage (Gemini) | Bright Data scrapers + fragment parser | Documents the end of AI Mode fragments. Passage-level data on Gemini. |
| **Prior study (March 2026)** | 520 queries, 42,971 citations, 6 platforms | Passage markers (AI Mode + Gemini) | Same pipeline | Passage markers for AI Mode citations. |
| **Ahrefs** (2025, 1.9M citations) | 1M AI Overviews | Page level | Custom crawler | 76% of AI Overview citations come from organic top-10. |
| **Ahrefs** (2025, 15K prompts) | ChatGPT, Gemini, Copilot | URL level | Multi-platform crawl | Only 12% of AI-cited URLs rank in non-Google organic top-10. |
| **Ahrefs** (2025, 17M citations) | 7 platforms | URL plus pub date | Brand Radar | AI cites content 25.7% fresher than organic SERPs. |
| **Surfer SEO** (2025, 36M overviews) | 46M citations | Domain level | Surfer AI Tracker | YouTube/Wikipedia dominance; API vs SERP gap. |
| **Seer Interactive** (2025) | Variable | Query level | Gemini API | Sub-query fan-out behavior. |

What is new here:

1. **AI Mode dropping fragments**: 70.9% to 0% in two months.
2. **One pipeline for six platforms**: 153,425 citations across 6 platforms on the same query set.
3. **Per-platform behavior matrix**: queries answered, citations per query, fragment coverage, SERP overlap.
4. **Reproducible**: all code and queries are public.

---

## What a Cited Passage Looks Like

The Gemini fragments show the shape of the text Google points to. They do not show how Google splits or scores a page internally.

- **A short paragraph.** The median is 43 words, and 85% fall between 31 and 60 words.
- **More than one sentence.** About seven in ten hold two or more full sentences.
- **A clean start.** 96% begin at the start of a sentence, heading or list item.

### How to Use This

Write paragraphs that make sense when someone reads only that paragraph. Name the subject instead of writing "it" or "this". Put the answer in the opening sentence, then add the number, condition or example that supports it.

These length figures have a limit. They cover only passages Gemini cited, so they cannot show that a 43-word paragraph gets cited more often than a 90-word one.

---

## Findings

>

### Finding 1: AI Mode Now Returns Zero Text Fragments

The single biggest change since the March 2026 run.

| Platform | March 2026 Fragment Coverage | May 2026 Fragment Coverage |
|---|---|---|
| **AI Mode** | 70.9% | **0.0%** |
| **Gemini** | 51.8% | **84.1%** |
| ChatGPT, Perplexity, Copilot, Grok | 0% | 0% (unchanged) |

Out of 88,392 AI Mode citations in the new dataset, exactly zero carry a `#:~:text=` fragment. Either Google patched the citation renderer or flipped a feature flag. Either way, the passage-level signal is no longer leaking through AI Mode URLs.

Gemini moved the other way. 11,346 of 13,487 Gemini citations (84.1%) now carry the fragment. If you want to see which passage Google pulled, Gemini is now your only window. AI Mode is closed.

**What this means for SEO:**

- Update your monitoring scripts. Any pipeline that scrapes `#:~:text=` from AI Mode URLs is returning empty strings now.
- Pivot fragment-based research to [Gemini](https://organikpi.com/blog/geo-ai-search/gemini-sge-optimization-complete-guide/). The 84.1% coverage rate is high enough to study cited passages at scale.
- For AI Mode, study citations at the URL and domain level only. The passage pin is gone.

### Finding 2: Citations Cluster in the Top Half

![Position bias](../reports/v2/02_position_bias.png)

Across 9,968 matched Gemini citations, the mean position of the cited passage is at **37.04%** through the source page. The peak decile is 20-30% (19.3% of all citations). The bottom decile (90-100%) is only 0.91%.

Decile breakdown:

| Position decile | Citations | Share |
|---|---|---|
| 0-10% | 679 | 6.81% |
| 10-20% | 1,577 | 15.82% |
| 20-30% | 1,920 | 19.26% |
| 30-40% | 1,802 | 18.08% |
| 40-50% | 1,487 | 14.92% |
| 50-60% | 1,057 | 10.60% |
| 60-70% | 711 | 7.13% |
| 70-80% | 411 | 4.12% |
| 80-90% | 233 | 2.34% |
| 90-100% | 91 | 0.91% |

**74.9% of all cited passages start in the first half of the page.** The last 30% of the page holds only 7.4%. The t-test against a uniform distribution returns t = -63.45, p effectively 0.

**What this means for SEO:** Your most citable claims belong in the [top half of the page](https://organikpi.com/blog/content-strategy/top-of-page-positional-bias-ai-citations/). The second half of the page holds a quarter of the citations.

### Finding 3: The Median Cited Passage Is 43 Words

![Bar chart of cited passage length in Gemini. 27.6% run 31 to 40 words, 42.5% run 41 to 50 and 14.8% run 51 to 60.](../reports/v2/03_passage_length.png)

We measured the full text of 10,179 passages. The median is **43 words**. The middle half runs 37 to 49 words. 99% are longer than 18 words.

| Passage length | Passages | Share |
|---|---|---|
| 1-10 words | 17 | 0.2% |
| 11-20 words | 160 | 1.6% |
| 21-30 words | 928 | 9.1% |
| 31-40 words | 2,806 | 27.6% |
| 41-50 words | 4,326 | 42.5% |
| 51-60 words | 1,508 | 14.8% |
| 61-100 words | 113 | 1.1% |
| Over 100 words | 321 | 3.2% |

**What this means for SEO:** Gemini points to short stretches of text, often a heading plus the text below it. Give each question on your page a self-contained answer of a few sentences. Clear sentences still help the reader, but this data does not support a word limit per sentence.

### Finding 4: Top 15 Domains Concentrate Citations

![Top domains](../reports/v2/04_top_domains.png)

The top 20 domains account for roughly 23% of all 153,425 citations. The long tail is enormous (41,370 unique domains in total). Top 15:

| Rank | Domain | Citations | Queries | Platforms |
|---|---|---|---|---|
| 1 | youtube.com | 9,868 | 3,469 | 5 |
| 2 | reddit.com | 6,595 | 2,248 | 5 |
| 3 | pmc.ncbi.nlm.nih.gov | 2,273 | 741 | 6 |
| 4 | medium.com | 2,269 | 876 | 5 |
| 5 | linkedin.com | 2,267 | 988 | 5 |
| 6 | facebook.com | 1,488 | 914 | 5 |
| 7 | en.wikipedia.org | 1,483 | 895 | 6 |
| 8 | instagram.com | 1,091 | 682 | 4 |
| 9 | mayoclinic.org | 1,045 | 280 | 5 |
| 10 | investopedia.com | 795 | 386 | 5 |
| 11 | my.clevelandclinic.org | 772 | 268 | 6 |
| 12 | quora.com | 745 | 470 | 2 |
| 13 | sciencedirect.com | 734 | 425 | 5 |
| 14 | forbes.com | 618 | 344 | 5 |
| 15 | healthline.com | 582 | 302 | 5 |

**YouTube** is the single most-cited domain (9,868 citations, 69% of queries). **[Reddit](https://organikpi.com/blog/distribution/reddit-seo-ai-citations/)** is second (6,595, 45% of queries). Together they account for 10.7% of the entire dataset. The shape of this list is a story by itself: video and community content beat every individual editorial publisher by a wide margin.

PMC (PubMed Central), Wikipedia, Mayo Clinic, and Cleveland Clinic round out the medical/encyclopedia tier. Medium and LinkedIn show up because both index-friendly publishing platforms keep getting promoted by AI assistants. Facebook and Instagram appear because brand pages and product pages on those domains rank for product and how-to queries.

**What this means for SEO:** If your strategy ignores YouTube and Reddit, you are skipping the two largest citation surfaces in the AI search world. [Topical authority](https://organikpi.com/blog/seo-strategy/topical-authority-vs-domain-authority-ai-search/) on a domain matters more than any single page. Get cited on PMC or Wikipedia and you ride that authority across queries.

### Finding 5: AI Mode and Gemini Cite Almost Different Webs

![Platform overlap](../reports/v2/05_platform_overlap.png)

AI Mode cites 29,795 unique domains. Gemini cites 5,143. The overlap between the two sets is **1,556 domains**. The Jaccard similarity is **0.0466**, which means they share 4.66% of their cited domains.

To put it plainly:

- 5.2% of AI Mode's domains also appear in Gemini.
- 30.3% of Gemini's domains also appear in AI Mode.

The shared 1,556 are the heavy-hitters: PubMed, Wikipedia, Mayo Clinic, Cleveland Clinic, government sources, top universities. The "must-cite" tier that any retrieval system independently surfaces.

At the URL level, divergence is sharper. Both might cite healthline.com, but they pick different pages on the same domain.

**What this means for SEO:** Visibility on AI Mode does not transfer to Gemini. Two Google products. Same parent. Different retrieval pipelines, different corpus snapshots, different ranker behavior. Optimize for both as if they were unrelated platforms.

### Finding 6: AI Citations Reach Far Beyond Organic Top-10

![SERP alignment](../reports/v2/06_serp_alignment.png)

We collected the organic SERP for all 5,000 queries via Bright Data SERP API and matched cited URLs against the organic top-10 for the same query.

| Platform | Cited URL in Top-10 | Cited Domain in Top-10 | Mean Rank When Found |
|---|---|---|---|
| **Gemini** | 41.14% | 21.39% | 4.06 |
| **Perplexity** | 39.40% | 50.25% | 4.18 |
| **Copilot** | 23.68% | 34.88% | **3.07** |
| **AI Mode** | 22.49% | 39.54% | 4.43 |
| **Grok** | 14.13% | 30.43% | 4.41 |
| **ChatGPT** | 4.19% | 21.05% | 4.14 |
| **Overall** | **23.05%** | **38.83%** | **4.27** |

A few things stand out.

- **Gemini has the highest URL-level overlap** with the organic top-10 (41.14%). Gemini still pulls heavily from results that already rank.
- **Perplexity has the highest domain-level overlap** (50.25%). Perplexity behaves most like a traditional search-based system at the domain level.
- **Copilot has the lowest mean rank when found** (3.07). When Copilot cites a page that does rank organically, that page is in the top three 68% of the time.
- **ChatGPT is the most independent of organic rankings**. Only 4.19% of ChatGPT URL citations rank in the organic top-10. 95.8% of its citations come from elsewhere.
- **AI Mode dropped on URL overlap** since the March 2026 study (was 25.1%, now 22.5%) but its domain overlap held steady at ~40%. AI Mode is still pulling from authoritative domains, just from different pages on those domains.

**What this means for SEO:**

- Organic ranking still matters, but it is not enough on its own.
- For Perplexity and Copilot, classical SEO carries the most weight.
- For ChatGPT, brand mentions and authority signals matter more than your own ranking.
- 76.95% of all cited URLs do not appear in the organic top-10. The "rank for it" playbook covers less than a quarter of cases.

### Finding 7: Cited Passages Lean Difficult

![Bar chart of Flesch Reading Ease for cited passages. 30.4% score under 30, 33.4% score 30 to 49, and the share falls steadily above 50.](../reports/v2/07_readability.png)

We scored the 10,033 passages of 20 words or more with Flesch Reading Ease. The median is **43**, which counts as difficult. There is one peak, at 30 to 49, and the share falls with every easier band above it.

| Flesch Reading Ease band | Passages | Share |
|---|---|---|
| Very confusing (under 30) | 3,054 | 30.4% |
| Difficult (30-49) | 3,355 | 33.4% |
| Fairly difficult (50-59) | 1,712 | 17.1% |
| Standard (60-69) | 1,161 | 11.6% |
| Fairly easy (70-79) | 551 | 5.5% |
| Easy (80-89) | 174 | 1.7% |
| Very easy (90 or more) | 26 | 0.3% |

**What this means for SEO:** Gemini cites plenty of dense text. In a paired comparison, uncited passages from the same pages scored 49 and cited ones 46, so this is no reason to write harder. Use the plainest wording the topic allows.

### Finding 8: Most Dated Pages Gemini Cites Are From 2025-2026

![Freshness year](../reports/v2/08_freshness_year.png)

We pulled publication and modified dates for the 6,970 unique pages behind the Gemini fragments, so this finding covers Gemini only. 4,718 had at least one extractable date (67.7%). 4,102 had a valid published-before-snapshot date that we could use for age calculations.

| Metric | Value |
|---|---|
| URLs with extractable dates | 4,718 / 6,970 (67.7%) |
| Valid age calculations | 4,102 |
| Mean age | 838.8 days (2.30 years) |
| **Median age** | **298 days (9.8 months)** |
| 25th percentile | 91 days (3.0 months) |
| 75th percentile | 942.8 days (2.58 years) |
| Maximum age | 10,158 days (27.8 years) |

Year-of-publication distribution (top years):

| Year | Cited pages | Share |
|---|---|---|
| 2026 | 1,398 | 34.1% |
| 2025 | 1,140 | 27.8% |
| 2024 | 466 | 11.4% |
| 2023 | 274 | 6.7% |
| 2022 | 182 | 4.4% |
| 2021 | 149 | 3.6% |
| 2020 | 100 | 2.4% |
| 1998-2019 | 393 | 9.6% |

**61.9% of these pages are from 2025 or 2026.** In the March 2026 study, the median dated page Gemini cited was 458 days old, but that rests on 152 pages and a different query set. Treat the drop as a hint, not a trend.

But the long tail is still alive: 393 cited pages were published between 1998 and 2019. Authoritative older content still gets cited, especially for medical, scientific, and historical queries.

**What this means for SEO:** [Recent](https://organikpi.com/blog/content-strategy/content-freshness-recency-bias/) pages make up most of what Gemini cited here. We did not compare cited pages with uncited ones, so this does not show an edge for new pages. "Recent" is not a hard requirement. A solid 2021 page on a fundamental topic still gets cited if the structure and authority are right.

### Finding 9: Each Platform Has Its Own Personality

![Platform personality](../reports/v2/09_platform_personality.png)

Pulling all the per-platform metrics together gives you a quick map of who behaves how. The bubble chart above plots URL top-10 overlap (x-axis) against domain top-10 overlap (y-axis). Bubble size scales with total citation count.

Quick reads:

- **Perplexity**: lower-right (39.4% URL, 50.3% domain). Most like classical search. Reward: rank well organically.
- **AI Mode**: middle-upper (22.5% URL, 39.5% domain). Big bubble (88K citations). Pulls from authoritative domains but specific pages diverge from rankings.
- **Copilot**: middle (23.7% URL, 34.9% domain). Strongest preference for top-3 organic results when it pulls from rankings at all.
- **Gemini**: upper-right corner on URL axis (41.1% URL, 21.4% domain). Pulls from URLs that rank but a narrower domain set.
- **Grok**: lower-middle (14.1% URL, 30.4% domain). Largest single-call output (35.79 citations per query) but loose alignment with rankings.
- **ChatGPT**: bottom-left (4.2% URL, 21.0% domain). The most independent. Almost no overlap with organic search.

---

## Platform-by-Platform Optimization Playbook

The averages hide huge per-platform differences. The same content strategy will not work equally on all six. Here is what to do per platform.

### Google AI Mode (n = 88,392 citations)

**URL top-10 overlap: 22.5% | Domain top-10 overlap: 39.5% | Mean rank when found: 4.43 | Fragment coverage: 0.0%**

[AI Mode](https://organikpi.com/blog/seo-strategy/google-ai-mode-optimization-playbook/) is now the largest source of AI citations in our dataset (57.6% of total) but no longer the source of passage-level data. The fragment trick is dead. What you can still do:

- **Front-load important claims.** Mean cited position is 0.3704 across the matched Gemini sample. AI Mode's underlying retrieval likely behaves similarly. Aim for the top half of the page.
- **Build domain authority across many pages.** AI Mode cites 29,795 unique domains. Domain-level trust is the bigger lever than any single ranking.
- **Do not rely on organic rank alone.** 77.5% of AI Mode citations are not in the organic top-10. Brand presence and topical authority matter at least as much.
- **Stop scraping AI Mode for the cited passage.** It is gone. Use Gemini for that.

### Gemini (n = 13,487 citations)

**URL top-10 overlap: 41.1% | Domain top-10 overlap: 21.4% | Mean rank when found: 4.06 | Fragment coverage: 84.1%**

Gemini is now the only platform that exposes which passage got pulled. That makes it the place to study cited passages. Plus its URL-level SERP overlap (41.1%) is the highest of the six platforms.

- **Answer in one self-contained paragraph.** The median cited passage is 43 words, and three quarters start in the top half of the page.
- **Rank well organically.** 41.1% of Gemini citations match URLs in the organic top-10. That is high enough that classical SEO directly drives Gemini visibility.
- **Smaller domain pool to break into.** Gemini cited 5,143 unique domains, vs AI Mode's 29,795. Harder to crack but more stable once in.
- **Keep important pages up to date.** 61.9% of the dated pages Gemini cited are from 2025 or 2026.
- **Monitor your `#:~:text=` fragments here.** Gemini is the only one of the six platforms that still shows the cited passage.

### Perplexity (n = 8,562 citations)

**URL top-10 overlap: 39.4% | Domain top-10 overlap: 50.3% | Mean rank when found: 4.18 | Fragment coverage: 0%**

[Perplexity](https://organikpi.com/blog/geo-ai-search/perplexity-citation-strategy/) has the highest domain-level overlap of any platform. It behaves most like a traditional search engine.

- **Rank organically.** This is the primary lever for Perplexity. 39.4% of the pages it cited ranked in the organic top 10 for the same query.
- **Freshness matters.** Ahrefs has previously found Perplexity cites content ~250 days fresher than organic results.
- **Domain authority and backlink profile** carry more weight here than for ChatGPT or Gemini.

### Microsoft Copilot (n = 8,779 citations)

**URL top-10 overlap: 23.7% | Domain top-10 overlap: 34.9% | Mean rank when found: 3.07 | Fragment coverage: 0%**

[Copilot](https://organikpi.com/blog/geo-ai-search/microsoft-copilot-b2b-content-optimization/) has the lowest mean rank when found of any platform: 3.07. When Copilot does cite a page that ranks in the top 10, it is in positions 1-3 68% of the time.

- **Position 1-3 is gold for Copilot.** Rank #1 is dramatically more valuable than rank #5 here.
- **Bing SEO matters.** Copilot runs on Bing's index. Structured data, fast page load, and Bing-specific crawlability pay off.
- **Freshness matters.** Like Perplexity, Copilot is tightly integrated with real-time web search.

### Grok (n = 30,676 citations)

**URL top-10 overlap: 14.1% | Domain top-10 overlap: 30.4% | Mean rank when found: 4.41 | Fragment coverage: 0%**

[Grok](https://organikpi.com/blog/geo-ai-search/grok-xai-seo-guide/) returns the most citations per query (35.79). 20% of the entire dataset is Grok. It cares about domain authority broadly, not specific page rankings.

- **Topical authority across a domain matters more than any single URL.** If your domain is the authority in a space, Grok will cite multiple pages from your site even if none individually rank in the top 10.
- **Breadth of coverage.** Grok rewards sites that cover many angles of a topic.
- **High volume of citations means more chances to surface.** Get cited once per query area and you compound across the dataset.

### ChatGPT (n = 3,529 citations)

**URL top-10 overlap: 4.2% | Domain top-10 overlap: 21.1% | Mean rank when found: 4.14 | Fragment coverage: 0%**

[ChatGPT](https://organikpi.com/blog/geo-ai-search/how-to-rank-in-chatgpt-search/) is the most independent of organic rankings of any platform we studied. 95.8% of its cited URLs are not in the organic top-10. Traditional SEO has the weakest carry-over here.

- **Brand presence beyond Google.** ChatGPT pulls from pages Google may not heavily surface: Wikipedia, GitHub, academic repositories, big publications, documentation.
- **Unlinked brand mentions.** Per Ahrefs, branded web mentions correlate far more with AI visibility than backlinks. ChatGPT is where this matters most.
- **High-DR mentions.** Get referenced in Wikipedia or high-authority press for direct ChatGPT lift.
- **Freshness.** ChatGPT cites content ~458 days newer than organic Google results per Ahrefs. Keep important pages updated.
- **Sample caveat:** ChatGPT only returned cited responses for 183 of 5,000 queries. Use ChatGPT-specific stats as directional, not definitive.

### Reading the Rank Distribution

Across all platforms, the steep drop in citation frequency by organic rank shows the compounding advantage of top positions:

| Organic rank | Times cited across all platforms |
|---|---|
| #1 | 6,096 |
| #2 | 5,335 |
| #3 | 4,592 |
| #4 | 4,092 |
| #5 | 3,691 |
| #6 | 3,452 |
| #7 | 3,078 |
| #8 | 2,638 |
| #9 | 1,732 |
| #10 | 654 |

Moving from rank #10 to rank #1 is roughly a **9.3x improvement** in citation probability across the platforms that integrate SERP data. The top three positions (16,023 citations) hold 45% of the top-10 total. Positions 4-10 share the other 19,337. The first page of Google still pulls a disproportionate share of AI citations, even on platforms that are mostly independent of rankings.

---

## Want to Run This Yourself?

```
# 1. Clone and install
git clone https://github.com/danishashko/ai-citation-patterns
cd ai-citation-patterns
pip install -r requirements.txt

# 2. Add your Bright Data API key
cp .env.example .env
# Edit .env: BRIGHTDATA_API_KEY=your_key

# 3. Collect data (AI Mode)
python scripts/01_collect_ai_mode.py --limit 50

# 4. Parse text fragments (Gemini-only as of May 2026)
python scripts/03_parse_text_fragments.py

# 5. Analyse
python scripts/05_analyze_patterns.py

# 6. Generate charts
python scripts/09_generate_v2_charts.py
```

**Estimated cost:** ~$200-400 for 5,000 queries across all platforms plus source page scraping.

---

## Discussion

### What Changed Between March 2026 and May 2026

Two big shifts.

1. **AI Mode dropped text fragments**. From 70.9% coverage to 0%. Either an intentional UX change or a backend renderer change. We do not know the internal reason. We know the external effect: the passage-level breadcrumb is gone.
2. **Gemini doubled down on fragments**. From 51.8% to 84.1%. Google clearly sees value in the fragment mechanism for Gemini's surface, just not for AI Mode anymore.

### The SERP vs API Problem (Still True)

Every prior study that used the Gemini developer API has a validity problem. Surfer SEO documented it explicitly: API responses differ from what real users see. This study uses Bright Data's scrapers, which hit the actual user-facing surfaces of all six platforms via residential proxies, not developer API approximations.

### On Google Saying "GEO and AEO Are Still SEO"

On May 15, 2026, Google published an official AI Optimization Guide directly in Search Central documentation. The headline: "Optimizing for generative AI search is optimizing for the search experience, and thus still SEO." The guide explicitly lists what you do NOT need for AI visibility: llms.txt files, content chunking, AI-specific rewrites, and inauthentic brand mentions.

The SEO community picked this up as vindication that GEO and AEO were never real disciplines. Google also confirmed that its AI systems (AI Overviews and AI Mode) draw from the same regular search index, so whoever ranks well in classic search already meets the technical prerequisites for AI visibility.

I agree with Google. For Google products.

The problem is that this dataset covers six platforms, not one. Look at what the data says about the other five:

- **ChatGPT** overlaps the organic top-10 at 4.2% URL level. Classical SEO has almost no carry-over to ChatGPT citations.
- **Grok** overlaps at 14.1%. Its citation logic is opaque and only weakly correlated with Google rankings.
- **Perplexity** overlaps at 39.4%. Classical SEO works reasonably well here.
- **Copilot** uses Bing's index, not Google's. Bing SEO and Google SEO diverge on technical and domain-level signals.
- **Gemini** overlaps at 41.1% at the URL level. Classical SEO works for Gemini too.

So Google's statement is accurate for Google AI Mode and Gemini. It does not extend to the other four platforms that collectively returned 51,546 citations in this dataset. If you only care about showing up in Google's own AI surfaces, standard SEO is your playbook. If you care about ChatGPT, Grok, and cross-platform AI visibility, the picture is different.

**On chunking specifically**: Google says you do not need to chunk content for its systems. That may be true for its own products. But Dan Petrovic at DEJAN AI published research in December 2025 analyzing 7,060 queries and 2,275 tokenized pages to measure exactly how Google's AI selects content for grounding. His key finding: each AI answer operates on a fixed budget of approximately 2,000 words per query, distributed across sources by rank. The #1 source gets a median of 531 words (28% of the total budget). By rank #5 that drops to 266 words. And coverage falls off sharply as page size increases: pages under 1,000 words get 61% of their content selected; pages over 3,000 words get only 13%.

That is not chunking in the sense of "add headers and bullet points for AI systems." But it is a strong signal that density and brevity matter more than length, and that Google's retrieval pipeline is extracting passages, not full pages. The practical advice from Petrovic's work overlaps with what this dataset shows. Gemini points to short passages, most of them in the top half of the page.

The distinction that matters: you should not restructure your content specifically for AI systems as a separate task from writing clear, structured content. If you write with clarity and density, both Google's AI Mode and the non-Google platforms benefit. The difference is that for non-Google platforms, content structure and brand presence outside of Google rankings carry more independent weight.

### Limitations

1. **5,000 queries is large but not exhaustive.** Per-platform behavior should still hold at higher samples but specific percentages will drift.
2. **US-only.** Citation behavior likely varies by country and language.
3. **Point-in-time snapshot.** AI grounding behavior changes constantly. The March 2026 to May 2026 comparison is the clearest evidence of that. Two months apart and the AI Mode fragment behavior fully flipped.
4. **Scraper blocks.** Some source pages block scrapers. Those rows are excluded.
5. **Fragment coverage on AI Mode is now zero.** No passage-level data possible from AI Mode in this dataset.
6. **No comparison group for position or length.** Findings 2 and 3 describe what Gemini cited. They do not show what it passed over.
7. **Positional sample is from Gemini only.** 9,968 matched citations. AI Mode positional behavior is inferred to be similar but not directly measured here.
8. **Partial freshness data.** Dates were extractable for 67.7% of the pages Gemini cited. Finding 8 is based on 4,102 dated pages and says nothing about the other platforms.
9. **No DR or backlink correlation.** That is the obvious next study.
10. **No semantic similarity scoring.** Same.

### What We Did Not Cover (Yet)

1. **AI Mode positional behavior post-fragment-removal.** Without fragments, we cannot directly measure where the cited passage sits on the page. Workaround: scrape the page, run a similarity search between the answer text and the page text, infer the position. That is the next study.
2. **Domain authority and brand presence.** YouTube, Reddit, Wikipedia at the top of the citation list scream authority signals. Joining citations.csv with Ahrefs DR data would untangle "cited because well-written" from "cited because high DR."
3. **Query-to-passage semantic similarity.** Position in the document is one signal. Semantic match to the query is another. Computing query-passage cosine similarity with embeddings is the natural next step.

### Implications for Content Strategy

1. **Stop relying on the AI Mode fragment trick.** It is dead.
2. **Use Gemini fragments for passage-level monitoring.** Run a regular crawl on Gemini citations for your priority queries. Decode the `#:~:text=` fragments to see which passages Google is pulling from your competitors.
3. **Front-load your most important claims.** Aim for the top half of the page.
4. **Write self-contained paragraphs.** A few sentences that answer one question and make sense alone.
5. **Write for the reader, not a readability score.** Use the plainest wording the topic allows.
6. **Build domain-level authority.** YouTube and Reddit citations show that platform authority transfers across queries.
7. **Treat AI Mode and Gemini as separate platforms.** They are.
8. **For ChatGPT, invest in brand presence beyond your website.** Wikipedia, GitHub, big publications.
9. **For Perplexity and Copilot, classical SEO is still the play.** Rank in the organic top-10.
10. **For Grok, build topical breadth across your domain.** Cover many angles of every topic.

---

## Conclusion

The biggest signal in this dataset is what changed, not what stayed the same. Google killed text fragments in AI Mode at some point between March 2026 and May 2026. The breadcrumb that showed SEOs which passage was cited is gone from AI Mode. Gemini still ships them, and at higher coverage than before, so the technique survives on a different surface.

Everything else in the playbook stayed roughly the same. Different platforms behave differently and you cannot win all six with one strategy.

The full pipeline is published. Run it yourself. Add categories. Test in other countries. Extend the query set. Everything is reproducible and auditable.

---

## Cheatsheet: Getting Cited in AI Search (May 2026 Edition)

```
+-----------------------------------------------------------------------+
|  AI SEARCH CITATION CHEATSHEET                                        |
|  153,425 citations, 5,000 queries, 6 platforms, May 2026              |
+-----------------------------------------------------------------------+
|                                                                       |
|  WHAT CHANGED                                                         |
|  - AI Mode fragment coverage: 70.9% (Mar 2026) -> 0.0% (May 2026)     |
|  - Gemini fragment coverage: 51.8% -> 84.1%                           |
|  - Use Gemini for passage-level monitoring, not AI Mode               |
|                                                                       |
|  PASSAGE STRUCTURE (Gemini fragment data)                             |
|  - Median cited passage: 43 words, middle half 37 to 49               |
|  - About 7 in 10 cited passages hold two or more full sentences       |
|  - Make each paragraph stand on its own and answer one question       |
|  - Median Flesch score 43. Describes cited text, not a target         |
|                                                                       |
|  PAGE STRUCTURE                                                       |
|  - Most important claims in the top half (mean cite position 37%)     |
|  - Use h2 / h3 headings to signal topic sections                      |
|  - Add structured lists or tables for enumerations                    |
|  - Lead with the answer, then provide context                         |
|                                                                       |
|  PER-PLATFORM PRIORITIES                                              |
|  - AI Mode: domain authority, top-of-page placement                   |
|  - Gemini: classical SEO + self-contained paragraphs                  |
|  - Perplexity: rank in organic top-10 (50.3% domain overlap)          |
|  - Copilot: rank #1-3 specifically (mean rank when found = 3.07)      |
|  - Grok: topical breadth across many pages on one domain              |
|  - ChatGPT: brand mentions on Wikipedia and high-authority publishers |
|                                                                       |
|  FRESHNESS (Gemini only)                                              |
|  - Median dated page is 298 days old                                  |
|  - 61.9% of dated pages are from 2025-2026                            |
|  - But evergreen content from 2018-2022 still gets cited              |
|                                                                       |
|  MONITORING                                                           |
|  - Pull Gemini citations for your priority queries                    |
|  - Decode the #:~:text= fragments with urllib.parse.unquote           |
|  - Track per-platform citation counts, not aggregate                  |
|  - Update any AI Mode fragment scraper: it returns empty now          |
|                                                                       |
|  DECODE A GEMINI FRAGMENT:                                            |
|  python -c "from urllib.parse import unquote;                         |
|             print(unquote('Sentence%20goes%20here'))"                 |
|                                                                       |
+-----------------------------------------------------------------------+
```

---

## References

**Prior citation studies (for comparison)**

1. Ahrefs (2025). *76% of AI Overview Citations Pull From Top 10 Pages.* https://ahrefs.com/blog/search-rankings-ai-citations/
2. Ahrefs (2025). *Only 12% of AI Cited URLs Rank in Google's Top 10.* https://ahrefs.com/blog/ai-search-overlap/
3. Ahrefs (2025). *90+ AI SEO Statistics, 17 Million Citations Across 7 Platforms.* https://ahrefs.com/blog/ai-seo-statistics/
4. Ahrefs (2025). *AI Assistants Prefer to Cite "Fresher" Content (17M Citations Analyzed).* https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/
5. Ahrefs (2025). *AI Overview [Brand Visibility](https://organikpi.com/blog/seo-strategy/diy-ai-brand-visibility-audit/) Factors (75K Brands).* https://ahrefs.com/blog/ai-overview-brand-correlation/
6. Surfer SEO (2025). *AI Citation Report 2025: 36M AI Overviews, 46M Citations.* https://surferseo.com/blog/ai-citation-report/
7. Seer Interactive (2025). *Initial Research: Gemini 3 Query Fan-Outs.* https://www.seerinteractive.com/insights/gemini-3-query-fan-outs-research

**Specifications and infrastructure**

8. Chromium / web.dev (2020). *Boldly link where no one has linked before: Text Fragments.* https://web.dev/articles/text-fragments
9. Bright Data. *Google AI Mode Scraper Documentation.* https://brightdata.com
10. Daniel Shashko (2026). *ai-citation-patterns (May 2026 dataset).* https://github.com/danishashko/ai-citation-patterns
11. Daniel Shashko (March 2026). *Prior study: We Collected 42,971 AI Citations: What Google Points To in AI Mode and Gemini.* https://organikpi.com/blog/geo-ai-search/decoded-42971-ai-citations-google-research/

**GEO/AEO and chunking**

12. Google Search Central (May 15, 2026). *AI Optimization Guide.* https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
13. Dan Petrovic / DEJAN AI (December 2025). *How Big Are Google's Grounding Chunks?* https://dejan.ai/blog/how-big-are-googles-grounding-chunks/
