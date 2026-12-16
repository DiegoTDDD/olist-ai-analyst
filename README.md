# Olist AI analyst

[![tests](https://github.com/DiegoTDDD/olist-ai-analyst/actions/workflows/tests.yml/badge.svg)](https://github.com/DiegoTDDD/olist-ai-analyst/actions/workflows/tests.yml)
[![eval](https://github.com/DiegoTDDD/olist-ai-analyst/actions/workflows/eval.yml/badge.svg)](https://github.com/DiegoTDDD/olist-ai-analyst/actions/workflows/eval.yml)

A data analyst built on a local model. It takes a business question about the real Olist
marketplace data (99,441 orders, Brazil, 2016 to 2018) and returns a decision memo: the
decision the question serves, the answer, a recommendation, the SQL and rows it is based on,
the trend, and the checks it passed. Code checks every step the model takes, and an
evaluation with known answers runs on a free CI runner.

<!-- LATEST:START -->
**Latest evaluation:** run [49418672369](https://github.com/DiegoTDDD/olist-ai-analyst/actions/runs/49418672369) on 2026-12-14 (commit [b600ca0](https://github.com/DiegoTDDD/olist-ai-analyst/commit/b600ca08eb165ab2b879448289008aadb8cd1365)), qwen2.5-coder:7b on a CPU runner, 25 questions. The weekly eval run writes this table ([`scripts/readme_eval.py`](scripts/readme_eval.py)).

| Metric | Value |
|---|---|
| Execution accuracy (result matches the reference SQL) | 80% (20 of 25) |
| Memos whose numbers are all in the query result, each with its own row | 100% (25 of 25) |
| Valid SQL on the first try / after retries with the error | 88% / 100% |
| Median time per question | 60 s |
<!-- LATEST:END -->

Full results per question: [eval/results.md](eval/results.md). Every memo: [eval/memos/](eval/memos/).

## Why

An analyst's answer is worth as much as the decision it supports and the trust it earns. A
language model writing SQL fails in ways that look right: a query that runs but filters the
wrong rows, or a memo that quotes a number the query never produced. This project measures
those failures and stops the ones code can catch, instead of asking another model to judge.

## How it works

The pipeline follows the five steps of the method in the *Data-Driven Decisions* books.

| Step | What happens | Who does it |
|---|---|---|
| 1. Name the decision | The model states the decision the question serves and the metric, and writes SQL | model, JSON with a fixed schema |
| 2. Trust the data | DuckDB's parser checks the SQL: one SELECT, only the three analysis tables, no table functions. It runs on a read-only connection with file and network access off and settings locked. Empty results, all-NULL columns and truncation are flagged. Errors go back to the model, up to 3 tries | code |
| 3. Show the work | The memo carries the SQL and the rows | code |
| 4. Read the trend | A monthly series is read from a fitted line over full months only; partial months are left out and counted | code |
| 5. Make it last | Every number in the memo must exist in the result (or be a percentage, gap or ratio of values in it). The model gets one rewrite, then the memo is marked **Unverified**. The eval reruns every week | code |

The model reads three analysis tables built from the nine raw files (one row per order, one
per item, one per seller), with a description per column generated from the same definition
that builds them. See [docs/adr/0002](docs/adr/0002-three-analysis-tables.md).

## Example

From [eval/memos/q20.md](eval/memos/q20.md), "How did the monthly late delivery rate evolve
between January 2017 and August 2018?":

> **Answer:** The late delivery rate increased from 2.93% in January 2017 to 6.19% in August
> 2018, a 111.3% increase over 20 months.
>
> **Trend (computed by code):** late_delivery_rate went from 0.0293 in 2017-01 to 0.0619 in
> 2018-08 (+111.3%) over 20 full months; the trend is rising, +107.9% along a fitted line.
>
> **Checks:** SQL passed the read-only checks and ran (20 rows, 1 attempt). All numbers in this
> memo were found in the query result.

The memo also carries the SQL and the 20 rows. The rows show what a first-to-last comparison
hides: the rate spiked to 12.4% in November 2017 and 19.0% in March 2018.

## What the evaluation found

Each question has a reference SQL written by hand. An answer is correct when the agent's
result holds the same values as the reference (column names and extra columns do not matter;
counts must match exactly). See [docs/adr/0003](docs/adr/0003-execution-accuracy.md).

| Run | Change | Execution accuracy | Memos with every number in the result | Valid SQL first try |
|---|---|---|---|---|
| 1 | first run | 76%* | 79% | 92% |
| 2 | prompt and checks fixed after run 1, stricter scoring | 52%† | 92% | 88% |
| 3 | scoring bug fixed, two ambiguous questions reworded | 68% | 92% | 88% |
| 4 | numbers must sit next to their own row ([ADR 0005](docs/adr/0005-numbers-next-to-their-own-row.md)) | 72% | 100% | 88% |
| 5 | none (weekly run) | 80% | 100% | 88% |
| 6 | none (weekly run) | 72% | 100% | 88% |
| 7 | none (weekly run) | 80% | 100% | 88% |

Runs 4 to 7 ran the same code: execution accuracy moved between 72% and 80% with no change, which is the
run-to-run spread of a 7B model on a CPU runner. Every weekly run is appended to
[eval/history.jsonl](eval/history.jsonl); the table at the top always shows the latest one.

\* Scored with a 1% tolerance, which let a count cut short by an unrequested date filter pass.
† The stricter scoring compared decimals by their binary expansion, so an unrounded sum never
matched its rounded reference; three correct answers were scored wrong.

What each run taught:

- **Run 1.** The prompt said monthly trends should use 2017-01 to 2018-08, and the model
  applied that cut to totals and shares too (5 of 25 questions). One query used `do` as an
  alias and failed three times. The number check caught two rates written ten times too
  large ("67.9%" for 0.0679, "31.2%" for 0.0312) and an invented total for the top sellers.
  It also flagged the digits inside a seller ID as a number, which was a bug in the check.
- **Run 2.** The scoring bug above. Two questions allowed two reasonable readings ("items
  plus freight" vs. the amount paid; 1-star share of all delivered orders vs. of reviewed
  ones) and were reworded so they have one. The schema now says 8 delivered orders have no
  delivery date.
- **Run 3.** The eight misses left are the model's: a GROUP BY that keeps a NULL group next
  to late and on-time (q03), share of money instead of share of orders (q07), the date cut
  applied once more without being asked (q09), every item instead of each order's first item
  (q22, q25), order totals joined to items and counted once per item (q21), a CTE that filters
  before computing the rate (q05), and rounding to 2 decimals that ties two categories and
  swaps their order (q15). The number check caught "31.2%" for 0.0312 and "6.3%" for 0.0063.
  These are left as they are: tuning the prompt question by question would fit the eval, not
  the task.
- **Run 4** ([46081026116](https://github.com/DiegoTDDD/olist-ai-analyst/actions/runs/46081026116)).
  The new row check fired on no memo: no number sat next to the wrong row. The two memos run 3
  left Unverified (q10 "31.2%", q13 "6.3%") were caught again by the number check; the rewrite
  request now also asks for "each with its own row", and this time both rewrites used the
  result's own values (0.0312, 0.0063), so every memo passed. The one extra correct answer
  (q15) is the rounding tie from run 3 falling the other way: food and office_furniture both
  round to 25%, and their order decides the score. It is variance, not a fix; the other seven
  misses are the same as in run 3. The median time doubled (31 s to 68 s) on every question,
  with the same number of model calls, so the runner was slower, not the pipeline.
- **Runs 5 and 6** ([46473097214](https://github.com/DiegoTDDD/olist-ai-analyst/actions/runs/46473097214),
  [48093385153](https://github.com/DiegoTDDD/olist-ai-analyst/actions/runs/48093385153)), weekly, with
  no change to the pipeline. Run 5 also got q05 (late-delivery rate by state) and q21 right, 80%;
  run 6 missed them again, the same seven misses as run 4. In run 6 the model wrote q05's SQL three
  times with a column outside its GROUP BY and gave up, the one question without valid SQL. So the
  score moves by about two questions between identical runs; a change has to beat that to count.

## Limits

- A number the memo ties to a row ("SP has 4.18", "6.19% in August 2018", a "respectively"
  list) must be that row's value ([ADR 0005](docs/adr/0005-numbers-next-to-their-own-row.md)),
  but looser wording is not judged. Execution accuracy is what catches a wrong answer.
- Execution accuracy scores the SQL, not the recommendation.
- 25 questions is a small set, and the questions were written by the same person who wrote the
  pipeline. Three were reworded after a run, as listed above.
- A CPU runner takes about half a minute per question: fine for a weekly eval and a CLI, not
  for an interactive product.
- The data covers 2016 to 2018 and leaves out geolocation, product dimensions and review text.

## Run it

```bash
pip install -r requirements.txt
scripts/download_data.sh          # the nine Olist CSV files, checked against SHA-256 hashes
python scripts/build_db.py        # data/olist.duckdb with the three analysis tables
ollama pull qwen2.5-coder:7b
python -m analyst "Which states have the highest late delivery rate?"
python scripts/run_eval.py --model qwen2.5-coder:7b
```

Tests (`pytest`) build the tables from a small fixture and drive the whole pipeline with a
scripted model, so they need neither the data nor a model.

## Decisions

- [0001 Code checks the model, not another model](docs/adr/0001-code-checks-the-model.md)
- [0002 Three analysis tables instead of the nine raw files](docs/adr/0002-three-analysis-tables.md)
- [0003 Score answers by running reference SQL](docs/adr/0003-execution-accuracy.md)
- [0004 A local model served by Ollama](docs/adr/0004-local-model.md)
- [0005 A number tied to a row must be that row's value](docs/adr/0005-numbers-next-to-their-own-row.md)

## Data

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce),
CC BY-NC-SA 4.0. The same data feeds [olist-analytics](https://github.com/DiegoTDDD/olist-analytics),
the dbt project in this portfolio.

## License

[MIT](LICENSE)
