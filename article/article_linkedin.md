# Google killed text fragments in AI Mode. Here is what 153,425 citations say to do about it.

I rebuilt my AI citation study from scratch on the May 2026 versions of Google AI Mode, Gemini, ChatGPT, Perplexity, Copilot, and Grok.

5,000 queries. 153,425 citations. The single biggest finding rewrites the SEO playbook for AI search.

---

**The headline:**

In March 2026, AI Mode citation URLs carried `#:~:text=` fragments that marked the passage Google pulled. Coverage was 70.9%. You could decode the URL and see where the cited passage starts and ends.

Two months later (May 2026), AI Mode fragment coverage is 0.0%. Out of 88,392 AI Mode citations, zero have fragments.

Gemini went the opposite way. Coverage jumped from 51.8% to 84.1%. If you want to see which passage Google pulls, Gemini is now your only window.

---

**Three tips you can act on this week:**

1. **Stop scraping AI Mode for the cited passage.** Pivot fragment monitoring to Gemini.
2. **Front-load your factual claims.** The mean cited passage starts 37% down the page, and three quarters start in the top half.
3. **Write passages that stand on their own.** The median passage Gemini cites is 43 words, and about seven in ten hold two or more full sentences.

---

**Per-platform behavior diverges hard:**

| Platform | Citations | URL in top-10 | Domain in top-10 | Mean rank |
|---|---|---|---|---|
| Gemini | 13,487 | 41.1% | 50.3% | 4.06 |
| Perplexity | 8,562 | 39.4% | 50.3% | 4.18 |
| Copilot | 8,779 | 23.7% | 34.9% | 3.07 |
| AI Mode | 88,392 | 22.5% | 39.5% | 4.43 |
| Grok | 30,676 | 14.1% | 30.4% | 4.41 |
| ChatGPT | 3,529 | 4.2% | 21.1% | 4.14 |

ChatGPT has 4.2% URL overlap with the organic top-10. 95.8% of its citations come from outside the SERP. You cannot win on ChatGPT through Google rankings alone. Brand mentions on Wikipedia and high-DR publishers do the heavy lifting there.

AI Mode and Gemini are both Google products running on Gemini models. For the same question, AI Mode also cited 48% of the sites and 39% of the pages Gemini cited. Track them separately, but the same page can win in both.

---

**Other findings worth your time:**

- YouTube (9,952 citations) and Reddit (7,063) are the two single largest citation sources across all platforms. If you skip video and community content, you skip the two biggest pools.
- Cited passages lean difficult. The median Flesch score is 43, but uncited passages on the same pages score almost the same, so it is not a target.
- The median dated page Gemini cites is 298 days old. 61.9% of its dated pages are from 2025-2026, but evergreen content from 2018-2022 still gets cited.
- At least one platform cited Google's #1 result for 73% of queries. For the #10 result it was 37%.

---

**Full article + open data + code:**

GitHub: https://github.com/danishashko/ai-citation-patterns

Bright Data made the multi-platform scraping possible at this scale.

If you are running AI search visibility for a brand, fix your monitoring scripts first. Anything pulling fragments off AI Mode URLs has been returning empty strings since the change.

#SEO #AISEO #GenerativeSearch #LLMSEO #DigitalMarketing
