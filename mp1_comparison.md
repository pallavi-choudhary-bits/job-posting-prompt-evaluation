# MP1 Comparison

Results from the notebook run on the 10 course snippets. All four extraction strategies used `gpt-4o-mini` at temperature 0. The judge used `gpt-4o` and the graded brief’s 1–25 scale.

| Strategy | Mean accuracy / 3 | Parse rate | Mean judge score / 25 | Total cost (USD) | Median extraction latency (s) |
|---|---:|---:|---:|---:|---:|
| Zero-shot | 2.8 | 100% | 23.4 | $0.010 | 1.753 |
| Few-shot | 2.9 | 100% | 24.7 | $0.009 | 1.670 |
| Structured / role-based | 2.9 | 100% | 24.7 | $0.009 | 1.752 |
| Chain-of-thought | 2.7 | 100% | 23.9 | $0.009 | 1.749 |

Accuracy counts field matches after normalisation. Parse rate measures whether a JSON object could be recovered. Costs include extraction and judging and are rounded as reported by the notebook.
