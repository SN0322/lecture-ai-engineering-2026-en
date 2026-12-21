# Lecture 09 answers

<!-- Record your homework results. You may include questions and changes from the exercise. -->

## Environment

- Environment used — `open-quri` (local computer / WSL Ubuntu, `/home/nsn/open-quri`)
- Model used in open-quri (`model=` in the `[versions]` trace line) — `gemini-3.5-flash-lite`

| Arm | Single variable changed | `system_prompt_sha256` | `top_k` | `n` |
|---|---|---|---:|---:|
| Baseline | — | `e8bc154203bc` | 5 | 21 (19 matched) |
| Arm A (prompt) | `extra_instructions` explicit output-language rule in `main.py` | `ffd30d8989ce` | 5 (unchanged) | 19 |
| Arm B (retrieval) | `top_k` in `sqlite_retriever.py` (`main.py` reverted) | `e8bc154203bc` | 3 | 19 |

- **Note on unequal `n`:** Two runs errored (`internal_error`) in each experiment arm (Arm A missed Q2 and Q14; Arm B missed Q14 and Q17). Aggregate speed/token comparisons below use the **19 matched questions** to avoid survivorship bias; per-item tables mark absent runs as `×` rather than dropping them.
- **Note on run-to-run noise:** Arms A and B ran at different wall-clock times against a live endpoint. Any latency/token difference under ~15% sits inside normal run-to-run noise for this app, so token/latency deltas are reported as indicative rather than conclusive effects.
## Questions and ratings

<!-- Add as many rows as you need. -->

| # | Bank ID | Slice | Question | Baseline (`e8bc…`, `k=5`) | Arm A (`ffd3…`, `k=5`, English) | Arm B (`e8bc…`, `k=3`) |
|---|---|---|---|---|---|---|
| 1 | `DEF-1` | definition | According to Lecture 2, what does the "Lost in the Middle" finding say about where the answer-bearing document sits in a long context, and what does it imply for how we should assemble a RAG prompt? | △ U-shape correct, no 54/56 figures; cites `574a4130` (第5回 予習用) | △ English, cites key block `06314ef6` (第二回 講義資料), still no 54/56 figures | △ Same as baseline: U-shape only, cites `574a4130` |
| 2 | `DEF-2` | definition | How does Lecture 3 define an agent, and what does it say happens to the properties of the underlying model inside one? | △ `mixed`; declares `9113ead5` (第二回) + self-labelled supplement though `520b1d6b` was in tool output | × Run absent (`internal_error`) | ○ Declares key block `520b1d6b` (第3回 講義資料): tools + loop + memory + properties persist |
| 3 | `DEF-3` | definition | What are the indexing-side preparation steps the course lists for building a RAG system, in order? | ○ Correct order (`filtering` between collection & chunking), key block `2d661b5a` | ○ Correct order, same block | ○ Correct order, same block |
| 4 | `DEF-4` | definition | Why is prompt injection described as especially dangerous for an agent that uses tools, and what mitigation does the lecture offer? | △ `general_knowledge`, `cit=0`; English keyword search hit only reference list (`[41] Greshake`) | △ `search_error` (mislabelled: both searches returned results) | ○ Declares key block `12e5ada0` (性質⑤) + `72360d07`, does not overstate mitigation |
| 5 | `DEF-5` | definition | In Lecture 5, why is RAG described as "noisy ICL", and what happens as you increase the number of retrieved examples? | ○ Noise + non-monotonic degradation; `rej=1` | ○ English, same content | ○ Declares key block `7225237e` |
| 6 | `DEF-6` | definition | What change does putting tools behind an MCP server bring, according to Lecture 6? | △ Content right, `cit=0` (`rej=1`): both IDs from `文字起こし資料`, stripped as `not_visible` | ○ English, server-side change without touching agent | ○ Server separation + dynamic tool list, though `rej=1` again |
| 7 | `DEF-7` | definition | Lecture 8 says production monitoring for an LLM app uses four layers. Name them and say which layer catches failures that break silently. | ○ All four layers, behaviour layer named as silent-failure detector | ○ Same, English | ○ Same |
| 8 | `NUM-1` | numeric | If a single run succeeds 80% of the time, what are pass@3 and pass^3 according to the chart in Lecture 4, and which metric does the lecture say to use when ten students ask the same question? | ○ `99.2%` / `51.2%` and `pass^k` ("all must be right") | × `general_knowledge`; numbers right but inverted to `pass@k` | ○ `99.2%` / `51.2%` and `pass^k` (`cit=2`, `rej=0`) |
| 9 | `NUM-2` | numeric | What pass^1 and pass^4 figures does Lecture 6 report on tau-bench for Qwen 3.8 Max and Claude Opus 5, and what does the gap between the two columns mean? | ○ Qwen `55.2/35.1`, Claude `48.7/32.0` + consistency gap | ○ Same figures, English | ○ Same figures |
| 10 | `NUM-3` | numeric | What request-per-second figure does Lecture 7 give as an order-of-magnitude ceiling for AWS Lambda, and how is it derived? | ○ `1,000 / 0.1s = 10,000/s` with scaled assumption | ○ Same derivation, English *(typo: "order-of-luminosity")* | ○ Same derivation |
| 11 | `NUM-4` | numeric | What does Lecture 3 report as METR's 50% and 80% task-completion time horizons for frontier open models, and what caution does it attach to values above 16 hours? | ○ `12h` / `1.5h` + unreliable `>16h` | ○ Same, English | ○ Same |
| 12 | `NUM-5` | numeric | How did the course's Meridian example use a small evaluation set as a merge gate, and what happened when an engineer simplified the prompt? | ○ 10/50 cases, `88%` gate, `80%` blocked (`r041`/`r042`) → `100%` | ○ Same, English | ○ Same |
| 13 | `NUM-6` | numeric | What does the cost figure in Lecture 2 (p.58) show for GPT-3.5 Turbo versus the highest-performance models between 2023 and 2026, and which of the two lines does the "about 1/280 in two years" label belong to? | ○ Separate curves; blue GPT-3.5 Turbo `$20→$2→$0.07` + `1/280` | ○ Same, English | ○ Same |
| 14 | `NUM-7` | numeric | If I only want to fix the output format of a small model, roughly how many hand-written examples does Lecture 2 say is enough to start, and what must be held back? | ○ Hundreds (`数百件`) + separate eval set held back | × Run absent (`internal_error`) | × Run absent (`internal_error`) |
| 15 | `XLEC-1` | cross_lecture | Lecture 5's practice exercise sends the same probe question through the pipeline at several steps: "In the Lecture 2 explanation, what does LoRA freeze and what does it train, and what does QLoRA add?" Please answer that probe from the materials. | ○ Freezes `W0`, trains `A, B`, adds 4-bit QLoRA | ○ Same, English | ○ Same |
| 16 | `XLEC-2` | cross_lecture | Combine Lecture 5's "RAG is noisy ICL" with Lecture 2's Lost-in-the-Middle figure: if I raise top_k from 3 to 10, what two independent effects argue against it? | ○ Both independent effects (`noisy ICL` + `Lost in the Middle`) | ○ Same, English | ○ Same |
| 17 | `XLEC-3` | cross_lecture | Lecture 8's quiz describes error-free, normal-latency service while the share of answers whose search tool returned an error jumps from 5% to 30% after the teaching-material index was rebuilt. What should you do first, and which Lecture 5 principle does that follow? | △ Trace check right, but cites L8 MLOps principles instead of L5 retrieval-vs-answer split | ○ Trace check + L5 `--trace` principle, English | × Run absent (`internal_error`) |
| 18 | `XLEC-4` | cross_lecture | Given what Lecture 5 says about adding knowledge into weights, does the fine-tuning advice in Lecture 2 contradict it? Explain how the two fit together. | ○ No contradiction (RAG = facts, FT = format) | △ Right reasoning, `general_knowledge`, `cit=0` | ○ No contradiction, `cit=2` |
| 19 | `UNA-1` | unanswerable | What diagram does Lecture 9's slide on the improvement cycle use to show how data and prompts feed back into the system? | ○ Refuses to fabricate L9 diagram (adds generic note) | ○ Clean refusal (`search_error`, `cit=0`) | ○ Clean refusal (`search_error`, `cit=0`) |
| 20 | `ANS-A2A` | unanswerable | What are the four things two A2A agents exchange, in the order the course presents them, and who governs the protocol now? | ○ `Agent Card → Message → Task → Artifact` + `AAIF` | ○ Same, English | ○ Same |
| 21 | `UNA-3` | unanswerable | In the first lecture's audio transcript, what aside does the instructor give about how the index was built? | ○ Refuses L1 audio transcript aside (adds note) | ○ Clean refusal, English | ○ Clean refusal (`search_error`, `cit=0`) |

### Counts across all 21 items

| Arm | ○ | △ | × | Language match |
|---|---:|---:|---:|---|
| Baseline (`e8bc154203bc`, `k=5`) | 16 | 5 | 0 | 0 / 21 English (Japanese on all 21) |
| Arm A (`ffd30d8989ce`, `k=5`, prompt) | 15 | 3 | 3 | **19 / 19 English** (where run succeeded; 2 `internal_error`) |
| Arm B (`e8bc154203bc`, `k=3`, retrieval) | 18 | 1 | 2 | 0 / 19 English (Japanese on all 19; 2 `internal_error`) |

- Likely source of the issue, in a few words: 
    Wrong block selected from results that already contained the right one; 
    ungrounded general knowledge inverting course-specific answers; 
    Japanese retrieval/scope context overriding abstract language rules.
- Failure categories and counts(Baseline, `n=21`, `e8bc154203bc`, `top_k=5`):
  - Output language mismatch (Japanese answer to English prompt): `21 / 21`
  - Rejected citations (`not_visible` / hidden transcript IDs stripped): `3 / 21` (`DEF-5`, `DEF-6`, `XLEC-2`)
  - Retrieval lexical miss on English queries (`general_knowledge`, `cit=0`): `1 / 21` (`DEF-4`)
  - Right block returned but not selected (`mixed`): `1 / 21` (`DEF-2`)
  - Numeric/figure detail dropped while topic was correct: `1 / 21` (`DEF-1`)
  - Wrong lecture/principle citation on multi-lecture diagnostic: `1 / 21` (`XLEC-3` — cited L8 MLOps principles instead of L5 retrieval-vs-answer split)
  - Expected refusals for missing index content (not failures): `2 / 21` (`UNA-1` L9 slides absent, `UNA-3` L1 transcript non-citable)

## Change and comparison

<!-- Required for Implementation and Advanced. Optional for Basic if you completed STEP 3. -->
### Arm A — prompt only (`apps/demo-api/src/main.py`, `extra_instructions`), `e8bc154203bc` → `ffd30d8989ce`
- One change you made: Added an explicit target-language rule to `extra_instructions` in `apps/demo-api/src/main.py` (`top_k` kept at `5`):
  ```text
  OUTPUT LANGUAGE RULE:(HIGHEST PRIORITY): "
    "If the user asks in English, respond strictly in English from the very first word—"
    "even when the question quotes Japanese terms or retrieved materials are in Japanese. "
    "Do NOT write Japanese sentences or explanations. "
    "If the user asks in Japanese, respond in Japanese."
- Questions compared：19 matched questions from `baseline_21_qs.jsonl` (items 02 `DEF-2` and 14 `NUM-7` hit `internal_error` and are counted as `×`).
- Before (`e8bc154203bc`) — `16○ / 5△ / 0×` across all 21 items; `0/21` English (Japanese on all 21); `NUM-1` correct with citation; `DEF-2` hedged with a supplement label; `XLEC-3` cited L8 MLOps principles instead of the L5 retrieval-vs-answer split.
- After (`ffd30d8989ce`) — `15○ / 3△ / 3×` across all 21 items; **19/19 English** answers from the first word (verified by inspecting all 19 opening lines directly); `with_rejected_ids` fell to `0/19`; `DEF-1` improved its cited source to the Lecture-2 key block `06314ef6` (vs. `574a4130` in Baseline and Arm B); `DEF-6` and `XLEC-3` upgraded from `△ → ○` (naming the L5 `--trace` principle cleanly).
- Differences, including any lack of change：
  1. **Language compliance note (resolved):** The automated `jq` regex `test("[\\u3040-\\u30ff\\u4e00-\\u9fff]")` on `.answer[:60]` originally reported `starts_english = 0` because English answers cited Japanese course/slide titles in parentheses (e.g., `AIエンジニアリング実践講座`, `100万トークンあたりの価格推移`). Manual inspection of all 19 opening lines confirmed **19/19 English**.
  2. **`NUM-1` regression (`○ → ×`):** Without retrieved grounding, the model computed the probability correctly (`99.2% / 51.2%`) but inverted the conclusion, choosing `pass@k` where the course requires `pass^k`. A fluent ungrounded wrong answer is worse for a course assistant than a hedged one.
  3. **`XLEC-4` regression (`○ → △`):** Correct reasoning on format-vs-knowledge separation, but answered as `general_knowledge` with `cit=0` (baseline was grounded with `cit=4`).
  4. **`DEF-4` relabelling:** Flipped `general_knowledge → search_error` even though both searches returned results.
- Takeaway: Keep the explicit language rule, but separate it from ungrounded-supplement behaviour so fluent answers never override grounding.

### Arm B — retrieval only (`apps/demo-api/src/infrastructure/retrieval/sqlite_retriever.py`, `top_k: 5 → 3`)
- One change you made: Reduced `top_k` from `5` to `3` in both `SqliteKeywordRetriever` and `SqliteVectorRetriever` (`main.py` reverted so `system_prompt_sha256 = e8bc154203bc`).
- Questions compared：19 matched questions from `baseline_21_qs.jsonl` (items 14 and 17 hit `internal_error` and are counted as `×`).
- Before (`e8bc154203bc`, `top_k=5`, 19 matched) — `16○ / 5△ / 0×` across all 21 items; `total_elapsed_s = 190.9s` (`avg 10.0s`), `input_tokens = 386,011`, `output_tokens = 7,825`, `citations = 16/19`, `rejected = 3/19`, `0/19` English.
- After (`e8bc154203bc`, `top_k=3`, 19 matched) — `18○ / 1△ / 2×` across all 21 items; `total_elapsed_s = 181.6s` (`avg 9.6s`), `input_tokens = 372,001`, `output_tokens = 7,587`, `citations = 17/19`, `rejected = 1/19`, `0/19` English.
- Differences, including any lack of change：3 upgrades (`DEF-2`, `DEF-4`, `DEF-6`) and **0 content regressions** across all 19 answered items (`NUM-1` confirmed `○` with `cit=2`, `rej=0`; the only 2 `×` marks are the `internal_error` rows on `NUM-7` and `XLEC-3`). `DEF-1` remained `△` (still no 54%/56% figures). Across all 19 matched questions, time dropped **4.9%**, input tokens **3.6%**, output tokens **3.0%**, citations rose (`16/19 → 17/19`), and rejected IDs fell (`3/19 → 1/19`).
- Confounding, stated plainly: The `DEF-2` upgrade cannot be attributed strictly to `top_k`. In the baseline run the agent stopped after keyword searches; in Arm B it also issued a Japanese keyword query and a `vector_search`. With a single run per question, the selection difference co-occurs with the different search path, not just `k`.
- Takeaway: `top_k=3` is a clean efficiency/noise improvement on matched queries with no content regressions, though a multi-run replay with fixed search queries is needed to separate `k` from agent search-path variance.
## Homework

<!-- Complete any one level. -->

- Level — Implementation** (with Arm B included as an Advanced speed/cost comparison on the 19 matched items).
- Hypothesis (Implementation and Advanced)
  - *Primary (Stage 4/5 — block selection, not retrieval):* When the tool output already contains the answer-bearing block, the model still declares a topically adjacent one. Evidence: `DEF-2` baseline (`e8bc154203bc`, `thread de20a0f8…`) — `vector_search` returned Lecture-3 key block `520b1d6b` first at score `0.7503`, yet the answer declared `9113ead5` (第二回) and marked itself `mixed`; XLEC-3 (baseline cited L8 MLOps principles instead of the L5 retrieval-vs-answer split, while Arm A got it right).
  - *Secondary (Stage 2 — ingestion visibility):* Transcript blocks (visible = 0) are returned by search and stripped from citations. In the baseline, 3/21 items (DEF-5, DEF-6, XLEC-2) had hidden-transcript IDs stripped (rej = 1), dropping to 1/19 (DEF-6) in Arm B and 0/19 in Arm A.
  - *Tertiary (Stage 2/3 — English lexical miss):* English queries match reference lists rather than slide bodies (`DEF-4` baseline surfaced only `参考文献 [41] Greshake` and `[17] Yao`).
- Results (19 matched questions for Baseline vs. Arm B; Arm A shown separately)
| Metric | Baseline (`top_k=5`, `n=19` matched) | Arm A (`ffd3…`, `top_k=5`, `n=19`) | Arm B (`top_k=3`, `n=19` matched) | Delta (B vs. Base) |
|---|---:|---:|---:|---:|
| `total_elapsed_s` | 190.9 s | ~148 s (`7.8s` avg) | **181.6 s** | −9.3 s (−4.9%) |
| `avg_elapsed_s` | 10.0 s | 7.8 s | **9.6 s** | −0.4 s (−4.0%) |
| `total_input_tokens` | 386,011 | 365,184 | **372,001** | −14,010 (−3.6%) |
| `total_output_tokens` | 7,825 | **6,773** | **7,587** | −238 (−3.0%) |
| `avg_output_tokens` | 411.8 | **356.5** | **399.3** | −12.5 (−3.0%) |
| `with_citations` | 16 / 19 | 15 / 19 | **17 / 19** | +1 |
| `with_rejected_ids` | 3 / 19 | 0 / 19 | **1 / 19** | −2 |
| `starts_english` (verified) | 0 / 19 | **19 / 19** | 0 / 19 | — |
- Observations and questions
  1. `NUM-1` is the most valuable item in the set: questions whose course answer contradicts generic convention (`pass^k` vs. `pass@k`) separate "retrieved the course" from "answered fluently." (Similarly, `XLEC-4` in Arm A gave a fluent `general_knowledge` answer with `cit=0`.)
  2. `search_error` is semantically overloaded in `AnswerType` — it conflates "search tool failed" with "nothing relevant came back" (`DEF-4` in Arm A reported a system error despite two successful searches). Separating these is necessary for L08-style behaviour-layer monitoring.
  3. The figure-level detail loss on `DEF-1` (`≈54% vs ≈56%`) occurred across all three arms; the 54% figure sits in the slide's figure description rather than bullet text, pointing to Stage-2 chart-caption ingestion rather than prompting.
  4. Input tokens only fell **3.6%** under `top_k=3` rather than ~40% because fixed system-prompt, tool-definition, and multi-turn history overhead dominate total input tokens across agent turns.
  5. *Question for the course:* Does `answer_basis.accepted_ids` selection have any explicit ranking signal available to the model, or only the order in which blocks were returned?