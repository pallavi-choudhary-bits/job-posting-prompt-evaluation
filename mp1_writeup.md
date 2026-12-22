# MP1 Reflection

## 1. Which strategy won, and on what dimension?

Few-shot and structured prompting tied for the highest mean accuracy (2.9 out of 3) and judge score (24.7 out of 25). Each matched 29 of 30 fields. Few-shot also had the lowest median extraction latency at 1.670 seconds, compared with 1.752 seconds for structured prompting, so I’d pick it for this dataset. All four strategies parsed successfully, and the rounded total costs ranged from $0.009 to $0.010. On ten snippets, a single field match changes the mean accuracy by 0.1, so I’d want a larger sample before treating the ranking as stable.

## 2. What surprised me?

I expected the judge and the exact-field scorer to rank the prompts the same way. Zero-shot matched 28 fields and chain-of-thought matched 27, yet the judge gave chain-of-thought 23.9 and zero-shot 23.4. J10 exposed another difference. Zero-shot returned the string `"not specified"` for the unstated experience requirement, while the other three strategies returned JSON `null`. The scorer normalised the string to `null`, so all four scored 3/3. That made me realise that the same accuracy score can hide a difference in how consistently the prompts follow the output schema.

## 3. Which strategy would I try first for my capstone?

For my agentic RAG capstone, I’d start with structured prompting when one step hands extracted fields to another. An explicit schema and a clear rule for missing values would give the next step predictable inputs it can validate. Since structured prompting tied for accuracy here, I’d use few-shot as the comparison when the capstone documents express the same information in varied ways.

## 4. What would I try with another day?

I’d add a held-out set with more ambiguous experience requirements, including ranges, spelled-out numbers, and postings with no minimum. I’d hold the model and temperature fixed and compare few-shot with structured prompting on those cases. I’d tally errors by field and read the judge’s rationale whenever it disagrees with exact matching. That would help me see whether the tie holds and which kinds of experience phrases still cause mistakes.
