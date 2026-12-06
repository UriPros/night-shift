# Phase 1 checkpoint

| Date | Expectation | Observation | Evidence reference | Decision | Next step |
|---|---|---|---|---|---|
| 2026-11-24 | One laptop is enough | 100 batches per night, 100,000 readings | `project_statement.pdf`, `08-multi-100000.json` | Use one laptop with k3s | Check if one worker fits in 2 hours (section 4) |
| 2026-12-06 | `batch_id` alone is enough | The five teams use the same `batch_id` | `04-multi-5.json`, section 3 | The key is `(team_id, batch_id)` | Block a second report with the same key (section 3.1) |
| 2026-12-06 | The files stay small | With millions of batches, about 8 TB in 6 months | Section 4 | Move to S3 on AWS | Estimate the AWS cost (section 4) |
| 2026-12-06 | I can stop the worker before the commit | One batch takes 0.1 seconds, too fast | Sections 4 and 5 | The worker waits 30 seconds in the test | Check the retry leaves one report (section 5.2) |
