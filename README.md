# MP1 Prompt Lab

This project compares four prompts on the same ten job snippets. Each prompt asks for the hiring company, job title, and minimum years of experience. The extraction model is `gpt-4o-mini` at temperature 0 for every strategy, and `gpt-4o` evaluates the extractions on the graded brief’s 1–25 scale.

## Run the notebook

1. From the course’s `Week 5_Graded Mini Project Documents.zip`, copy `job_snippets.jsonl` and `golden_set.jsonl` from `AI-RAG_MP1_PromptLab/MP1_PromptLab/data/` into a `data/` folder beside `mp1_prompt_lab.ipynb`.
2. Open the project folder in Vocareum or Jupyter using Python 3.10 or newer. Install the packages with `python -m pip install -r requirements.txt`.
3. Set `OPENAI_API_KEY` in the environment before starting the notebook kernel. Keep the key out of the notebook and project files.
4. Open `mp1_prompt_lab.ipynb` and run the cells in order from the project folder. The notebook reads both files in `data/`, runs 40 extraction requests, and makes 40 judge requests.

## Interpret the results

The notebook produces the comparison table in Step 5. [mp1_comparison.md](mp1_comparison.md) records the scores from the submitted run and [mp1_writeup.md](mp1_writeup.md) discusses the findings.

- **Accuracy** is the mean number of matching fields out of three. It ignores case and outer whitespace and normalises expressions such as `"5+"` to `5`.
- **Parse rate** is the share of responses from which the parser recovered a JSON object.
- **Judge score** is the mean of the GPT-4o rubric scores out of 25.
- **Total cost** estimates extraction and judge spend from token usage. **Median latency** measures extraction requests in seconds.
