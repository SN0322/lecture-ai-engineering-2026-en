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

- Level (Basic / Implementation / Advanced): Advanced
- What you did:
 - **Advanced (GitHub Actions CI/CD):** Automated the Lecture 08 quality gate using GitHub Actions by adding `.github/workflows/gate.yml` on `lec08` to run Stage 0 unit tests and Stage 1 regression evaluations on `pull_request` events, using the `GEMINI_API_KEY` repository secret for API access. Created branch `lec08-gate-test` and opened trial PR #9 targeting `lec08` to verify that regressions are detected before merge.
  - **Implementation (Rule check in `app/gate.py`):** Added `EXTRA_PAGE` regex and updated `check_answer()` and `CHECK_NAMES` to extract all `(lecture, page)` pairs from citations—including translated PDF labels and multi-page lists such as `Lecture 2 · PDF p.51, p.52`—and verify `cited_pages.issubset(retrieved)`.
  - **Basic (Fallback model evaluation):** Ran `AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name backup-model` across 3 rounds (9 questions) without modifying code.
- Results:
 - **Advanced:**
    1. Removed the citation instruction from `app/agent.py` (commit `5c464d7`) and opened PR #9 (`lec08-gate-test` → `lec08`).
    2. Stage 0 passed (`30 passed` in 2.81 s).
    3. Stage 1 failed all 3 regression cases (`pass_rate: 0.00`, `citation_rate: 0.00`, `instructions_sha: 189ff346c6ad`, `exit code 1`) because answers omitted page numbers, failing both `Citation` and `Expected lecture` checks.
    4. Restored the original instruction using `git revert --no-edit HEAD` (commit `564d9b2`).
    5. Pushed the revert commit and confirmed GitHub Actions reported `Quality gate / gate (pull_request)` passed (`✓` in 28 s), then closed PR #9 without merging.
  - **Implementation:** Direct unit checks returned `'cited_pages_retrieved': True` for `Lecture 2 · translated PDF, p. 52` and `'cited_pages_retrieved': False` for unretrieved `Lecture 2 · translated PDF, p. 99`. Full gate run (`new-rule-retry`) passed Stage 0 (`30 passed`) and all 3 Stage 1 regression cases (`pass_rate: 1.00`, `citation_rate: 1.00`, `search_error_rate: 0.00`, `requests_per_question: 2.33`, mean/median/max latency `3.37 s` / `3.33 s` / `4.16 s`, `11,902` input tokens, `544` output tokens, `$0.004931`) with `Cited pages retrieved ✓` on every case.
  - **Basic:** `gemini-3.1-flash-lite` (`backup-model`) failed the gate (`pass_rate: 0.67 ± 0.00`, `citation_rate: 0.67 ± 0.00`), failing `lec02-lora` in all 3 rounds (`searches_per_question: 0.67` because the model skipped `search_materials` and omitted page numbers) with roughly 2× higher latency (`9.72 s` mean, `10.43 s` median, `15.84 s` max; `19,775` input tokens, `1,882` output tokens, `$0.007767`) compared to STEP 1 (`4.79 s` mean, `4.83 s` median, `5.21 s` max). Although rate limits are per model, `gemini-3.1-flash-lite` is unsuitable as a drop-in fallback without prompt or tool-selection adjustments.
- Notes or questions: 
 - **Observation and conclusion:** Passing unit tests does not necessarily guarantee that an AI agent maintains its expected behaviour. The Stage 1 regression evaluation (rule-based checks on LLM outputs) detected the missing citation behaviour that Stage 0 did not identify, and GitHub Actions successfully automated the quality gate so regressions are caught during pull-request review before changes are merged.
  - **Implementation edge cases & error codes:** On the initial `new-rule` run, the third case hit a transient `503` API overload across retries (`exit code 2`) before passing cleanly on `new-rule-retry`, illustrating the separation between infrastructure errors (`exit code 2`) and quality regressions (`exit code 1`). A future regex improvement would be expanding hyphenated page ranges (e.g., `p.51–53`) rather than only comma- or conjunction-separated page lists.
  - **Preventing contributors from bypassing or weakening the gate:**
    1. **Branch protection rulesets (on `main` / `lec08`):** Require pull requests before merging, block direct or force pushes, and mark `Quality gate / gate` as a **required status check** that must pass before merge (including for administrators).
    2. **`CODEOWNERS` file:** Define `.github/CODEOWNERS` requiring maintainer review on `.github/workflows/gate.yml`, `app/gate.py`, `tests/`, and `data/eval/*` alongside *"Require review from Code Owners"* so contributors cannot weaken gate rules, thresholds, or evaluation cases in the same PR.
