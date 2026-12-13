# AI vs people on the same work tests

What it measures: published head-to-head tests of the best AI model against professionals on real work, by field (software, maths, science, medicine, law, finance). One row per test, as the publisher reports it. Where a test gives an AI score and a people score on one scale, both are here (`ai_score`, `people_score`); other rows give a count of problems or the publisher's stated result.

- Rows: 13 visible tests (5 count as head-to-head: both scores on one scale, or a study that states who is ahead). Rows we hold back on the site are not in this file.
- Data as of: 2026-10-17 (last verified 2026-10-17). `tested` is the month the publisher ran or posted the test.
- Scales differ by test: read `scale_max`, `unit` and `scale_note` before comparing two rows. `ai_ahead` compares the rounded scores of one row only.
- Sources: every row has `source_url` (and `people_source_url` where the people score comes from another page). Publishers: Epoch AI; FrontierCode, via Mercor; METR; SecureBio; Vals AI; OpenAI; Mercor; Samaya AI; Column Tax (TaxCalcBench).
- Method: figures are copied as the publisher prints them and linked to that page. We add no estimates, no averages across tests and no forecasts. A blank cell means the publisher gives no such number.
- Also in `context.csv`: three published real-world employment figures that sit under the tests on the page, each with its source.

## Files
- `data.csv`: the tests. Columns: id, field, task, ai_model, publisher, tested, ai_score, people_score, people_group, scale_max, unit, scale_note, counted_head_to_head, ai_ahead, problems_solved, problems_total, solved_by_ai_alone, published_result, published_detail, source_url, people_source_url.
- `context.csv`: employment context figures.

## Licence and citation
Our compilation (selection, structure, per-row sourcing) is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Each figure belongs to the publisher named in its row and stays under that publisher's own terms; follow the row's source link for those.

Cite as: AGI Meridian, auerin.com/progress/ai-vs-jobs/ (data as of 2026-10-17).
