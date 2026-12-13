# Lecture 08 answers

## Exercise

<!-- Leave incomplete steps blank. -->

- STEP 1–3 decisions (pass / fail):
  - STEP 1 (`9f58aae`): Pass (`37 passed, 1 skipped` in Stage 0; `3/3` regression cases passed in Stage 1 with `pass_rate: 1.00`, `citation_rate: 1.00`, `instructions_sha: 28311a20723b`).
  - STEP 2 (`no-citations`): Fail (`37 passed` in unit tests / Stage 0, but Stage 1 failed all `3/3` regression cases with `pass_rate: 0.00`, `citation_rate: 0.00`, exit code `1`, `instructions_sha: 189ff346c6ad`).
  - STEP 3 (`restored`): Pass (`37 passed` in Stage 0; `3/3` regression cases passed in Stage 1 with `pass_rate: 1.00`, `citation_rate: 1.00`, `instructions_sha: 28311a20723b`).
- Why STEP 2 failed, based on the runs and traces:
  - Removing the citation instruction changed `instructions_sha` (`28311a20723b` → `189ff346c6ad`), while `pytest` still passed because unit tests use a deterministic test model.
  - In MLflow traces and run summaries, `search_materials` still executed without error (`search_error_rate: 0.00`) and returned `lecture`, `page`, and `citation` metadata. However, without the prompt rule, the model mentioned lecture numbers in plain text without page numbers or formatted citation labels, causing both `Citation` and `Expected lecture` checks to fail on all 3 cases.
- Notes or questions:
  - Unit tests (`pytest`) alone miss prompt regressions that affect live LLM output formatting; running the quality gate with deterministic rule checks catches missing citations before merge.
  
## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced):
- What you did:
- Results:
- Notes or questions:
