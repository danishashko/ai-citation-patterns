# Mermaid Diagrams — May 2026 Edition

These diagrams accompany the May 2026 study and are embedded in the long-form article and README. GitHub renders Mermaid blocks natively.

---

## Diagram 1 — Full Pipeline Architecture (5,000 queries × 6 platforms)

```mermaid
flowchart TD
    A["queries_5k.csv<br/>5,000 queries × 25 verticals"] --> B1["01_collect_ai_mode.py<br/>Bright Data AI Mode"]
    A --> B2["02_collect_gemini.py<br/>Bright Data Gemini"]
    A --> B3["02_collect_chatgpt.py<br/>Bright Data ChatGPT"]
    A --> B4["02_collect_perplexity.py<br/>Bright Data Perplexity"]
    A --> B5["02_collect_copilot.py<br/>Bright Data Copilot"]
    A --> B6["02_collect_grok.py<br/>Bright Data Grok"]
    A --> S["02b_collect_serp.py<br/>Bright Data SERP API"]
    B1 --> P["03_parse_text_fragments.py"]
    B2 --> P
    B3 --> P
    B4 --> P
    B5 --> P
    B6 --> P
    P --> C["citations.csv<br/>153,425 rows"]
    P --> AN["answers.csv<br/>13,710 rows"]
    S --> SR["serp.csv<br/>44,348 rows / 4,998 queries"]
    C --> SC["04_scrape_source_pages.py<br/>fragment-bearing URLs only"]
    SC --> SP["source_pages.csv<br/>11,344 rows · 87.9% match"]
    C --> AZ["05_analyze_patterns.py"]
    SR --> AZ
    SP --> AZ
    AZ --> ST["data/analysis/*.json + *.csv"]
    SC --> RD["10_measure_passages.py"]
    AZ --> FR["08_freshness_analysis.py"]
    ST --> CH["06_generate_charts.py"]
    CH --> R["reports/*.png"]
```

---

## Diagram 2 — How Text Fragments Used to Work (and Where They Still Do)

```mermaid
graph LR
    A["https://example.com/page#:~:text=first%20words,last%20words"]
    A --> B["Base URL<br/>https://example.com/page"]
    A --> C["Fragment directive<br/>#:~:text="]
    A --> D["First and last words of the cited passage"]
    style C fill:#4285F4,color:#fff
    style D fill:#34A853,color:#fff
```

**May 2026 reality:**

```mermaid
flowchart LR
    Q["Same 5,000 queries"] --> AM["AI Mode → 0% URLs carry<br/>#:~:text= (was 70.9% in March 2026)"]
    Q --> G["Gemini → 84.1% URLs carry<br/>#:~:text= (was 51.8% in March 2026)"]
    style AM fill:#EA4335,color:#fff
    style G fill:#34A853,color:#fff
```

---

## Diagram 3 — Where Cited Passages Start in the Source Page

Mean position **0.3704** across 9,968 fragment-resolved citations (t = −63.45 vs 0.50, p < 0.001).

```mermaid
graph TD
    subgraph "Source Page (top → bottom)"
        P1["0–10% (679 cites)"]
        P2["10–20% (1,577)"]
        P3["20–30% (1,920) ← peak"]
        P4["30–40% (1,802)"]
        P5["40–50% (1,487)"]
        P6["50–60% (1,057)"]
        P7["60–70% (711)"]
        P8["70–80% (411)"]
        P9["80–90% (233)"]
        P10["90–100% (91)"]
    end
    style P3 fill:#34A853,color:#fff
    style P4 fill:#34A853,color:#fff
    style P2 fill:#34A853,color:#fff,opacity:0.8
    style P5 fill:#34A853,color:#fff,opacity:0.7
    style P6 fill:#FBBC05
    style P7 fill:#FBBC05,opacity:0.6
    style P8 fill:#EA4335,color:#fff,opacity:0.5
    style P9 fill:#EA4335,color:#fff,opacity:0.4
    style P10 fill:#EA4335,color:#fff,opacity:0.3
```

---

## Diagram 4 — What Gemini Cites That AI Mode Cites Too

1,887 questions both platforms answered with citations.

```mermaid
flowchart LR
    G["What Gemini cited"] --> A["Same pages, same question<br/>39% also in AI Mode"]
    G --> B["Same sites, same question<br/>48% also in AI Mode"]
    G --> C["Same sites, any shared question<br/>59% also in AI Mode"]
    style B fill:#4285F4,color:#fff
```

---

## Diagram 5 — Citation vs Organic SERP Alignment

For 153,425 citations, joined to fresh organic top-10 SERPs from the same queries:

```mermaid
graph LR
    All["153,425 cited URLs"] --> Top["35,360 in organic top-10<br/>(23.05%)"]
    All --> Out["118,065 NOT in top-10<br/>(76.95%)"]
    Top --> R["Mean rank when matched: 4.27"]
    style Top fill:#34A853,color:#fff
    style Out fill:#EA4335,color:#fff
    style R fill:#FBBC05
```

By platform (URL in organic top-10):

```mermaid
graph TD
    G["Gemini 41.14%"]
    P["Perplexity 39.40%"]
    C["Copilot 23.68%"]
    A["AI Mode 22.49%"]
    K["Grok 14.13%"]
    T["ChatGPT 4.19%"]
    style G fill:#34A853,color:#fff
    style P fill:#34A853,color:#fff
    style C fill:#FBBC05
    style A fill:#FBBC05
    style K fill:#EA4335,color:#fff
    style T fill:#EA4335,color:#fff
```

---

## Diagram 6 — Length of the Passages Gemini Cites

Across 10,179 passages measured on their source pages:

```mermaid
graph LR
    A["1–20 words<br/>177 (1.7%)"]
    B["21–30 words<br/>928 (9.1%)"]
    C["31–40 words<br/>2,806 (27.6%)"]
    D["41–50 words<br/>4,326 (42.5%) ← median 43"]
    E["51–60 words<br/>1,508 (14.8%)"]
    F["61+ words<br/>434 (4.3%)"]
    style C fill:#34A853,color:#fff
    style D fill:#34A853,color:#fff
    style B fill:#FBBC05
    style E fill:#FBBC05
```

Median = 43 words · Middle half 37–49 · 99% longer than 18 words.

---

## Diagram 7 — Readability of Cited Passages

```mermaid
graph LR
    A["Very confusing (<30)<br/>3,054 (30.4%)"]
    B["Difficult (30–49)<br/>3,355 (33.4%) ← peak"]
    C["Fairly difficult (50–59)<br/>1,712 (17.1%)"]
    D["Standard (60–69)<br/>1,161 (11.6%)"]
    E["70 and above<br/>751 (7.5%)"]
    style B fill:#4285F4,color:#fff
```

Median Flesch Reading Ease = 43 across 10,033 passages of 20 words or more. One peak, not two.

---

## Diagram 8 — Freshness: Median Page Is ~10 Months Old

```mermaid
graph TD
    A["< 1 month: 436"]
    B["1–3 months: 579"]
    C["3–6 months: 661"]
    D["6–12 months: 554"]
    E["1–2 years: 633"]
    F["2–5 years: 694 ← largest single bucket"]
    G["5+ years: 545"]
    style A fill:#34A853,color:#fff
    style B fill:#34A853,color:#fff,opacity:0.9
    style C fill:#34A853,color:#fff,opacity:0.8
    style D fill:#FBBC05
    style E fill:#FBBC05
    style F fill:#4285F4,color:#fff
    style G fill:#FBBC05
```

Gemini only. Median age = 298 days · 61.9% of dated cited URLs are from 2025–2026 · Long tail back to 1998.

---

## Diagram 9 — Per-Platform Personality

```mermaid
quadrantChart
    title Volume vs Organic Alignment
    x-axis "Low organic alignment" --> "High organic alignment"
    y-axis "Few cites/query" --> "Many cites/query"
    quadrant-1 "High volume + aligned"
    quadrant-2 "High volume + divergent"
    quadrant-3 "Low volume + divergent"
    quadrant-4 "Low volume + aligned"
    "AI Mode": [0.225, 0.50]
    "Gemini": [0.41, 0.20]
    "Grok": [0.14, 0.95]
    "Copilot": [0.237, 0.28]
    "Perplexity": [0.394, 0.25]
    "ChatGPT": [0.042, 0.55]
```
