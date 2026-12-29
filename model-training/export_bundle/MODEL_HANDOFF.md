# Duck Tape Model Export & Teammate Handoff

- **Generated (UTC):** `2026-11-15T03:35:52+00:00`
- **Total Agents Exported:** `12` (`11` weights downloaded, `1` running with live API + 5 canonical exemplars ready)
- **Manifest JSON:** `model-training/export_bundle/EXPORT_MANIFEST.json`

## Quick Refresh (Re-check & Download Newly Finished Checkpoints)

```bash
python model-training/scripts/export_all_models.py --refresh
```

## Model Inventory & Local Artifact Paths

| Agent | Account Env | Run ID | Base Model | Live API Model | Status | Iter | Best Win Rate | Local Path |
| --- | --- | --- | --- | --- | --- | --- | ---: | --- |
| `router` | `ADAPTION_API_KEY_1` | `a7c2975d-0eeb-4ad0-ae89-c7c634e540e7` | `google/gemma-4-31B-it` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.6203` | `model-training/export_bundle/router/weights` |
| `ticket_parser` | `ADAPTION_API_KEY_1` | `aa06d9dd-7c82-4919-b46d-3c279a46c212` | `google/gemma-4-31B-it` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.5740` | `model-training/export_bundle/ticket_parser/weights` |
| `implementer` | `ADAPTION_API_KEY_2` | `91d8228e-7244-400e-911f-deb4aa5e89a1` | `Qwen/Qwen3.6-35B-A3B` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.6308` | `model-training/export_bundle/implementer/weights` |
| `test_writer` | `ADAPTION_API_KEY_2` | `eca61d3c-52df-4d6a-8565-e3aa0672c4a1` | `Qwen/Qwen3.6-35B-A3B` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.4485` | `model-training/export_bundle/test_writer/weights` |
| `security_reviewer_dpo` | `ADAPTION_API_KEY_3` | `35cf6a08-2405-4d0a-8fa1-5261e71d1cfe` | `Qwen/Qwen3.6-35B-A3B` | `gemma-4-31b-it` | `weights_downloaded` | `2/2` | `0.4758` | `model-training/export_bundle/security_reviewer_dpo/weights` |
| `reviewer_dpo` | `ADAPTION_API_KEY_3` | `f0619f20-3fdb-4c14-a895-ff0fb5045e5e` | `Qwen/Qwen3.6-35B-A3B` | `gemma-4-31b-it` | `running_api_exemplar_ready` | `1/2` | `0.4740` | `model-training/export_bundle/reviewer_dpo/few_shot_exemplars.jsonl` |
| `log_classifier` | `ADAPTION_API_KEY_4` | `74d2812d-b1ee-465d-b628-aca9d3a09093` | `google/gemma-4-31B-it` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.6642` | `model-training/export_bundle/log_classifier/weights` |
| `commit_pr_writer` | `ADAPTION_API_KEY_4` | `50961b49-fd45-49f8-964a-06ea37361e2f` | `google/gemma-4-31B-it` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.6933` | `model-training/export_bundle/commit_pr_writer/weights` |
| `db_migration` | `ADAPTION_API_KEY_4` | `2cb1904b-5e23-4c56-87e0-7aafeedfac07` | `Qwen/Qwen3.6-35B-A3B` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.4442` | `model-training/export_bundle/db_migration/weights` |
| `iac` | `ADAPTION_API_KEY_4` | `8d833e2a-45b8-4807-821c-a45d2142df6d` | `Qwen/Qwen3.6-35B-A3B` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.4850` | `model-training/export_bundle/iac/weights` |
| `frontend_ui` | `ADAPTION_API_KEY_4` | `2f6c1852-ce21-49c9-abb2-43a1e44e3854` | `google/gemma-4-31B-it-VLM` | `gemma-4-31b-it` | `weights_downloaded` | `3/3` | `0.4958` | `model-training/export_bundle/frontend_ui/weights` |
| `hero_security_triage` | `ADAPTION_API_KEY_5` | `824116fb-bf18-4ad1-911f-42cdc540c375` | `Qwen/Qwen3.5-9B` | `gemma-4-31b-it` | `weights_downloaded` | `2/3` | `0.7110` | `model-training/export_bundle/hero_security_triage/weights` |

## How Teammates Consume `export_bundle/`

1. **Checkpoints already extracted (`status == "weights_downloaded"`)**: load PEFT/LoRA adapter weights directly from `weights_path` (`adapter_config.json` + `adapter_model.safetensors`).
2. **Active runs (`status == "running_api_exemplar_ready"`)**: call Adaption Chat Completions (`https://api.prod.adaptionlabs.ai/api/v1/chat/completions`) using the env var in `account_env_var` (`model-training/.env.training`), `live_api_model`, and the 5 high-signal canonical few-shot rows in `exemplars_path` (`few_shot_exemplars.jsonl`).
3. **Re-harvest in ~10s**: run `python model-training/scripts/export_all_models.py --refresh` whenever an AutoScientist job reaches Iteration 3/3.

## Base vs. Adapted Evaluation Evidence (Paste Ready for `docs/hackathon/SUBMISSION.md`)

> Source: `model-training/data/account3_eval_results.md` (`ADAPTION_API_KEY_3`, `gemma-4-31b-it` live inference & 50-row held-out DPO eval benchmarks).

## Step 3: Base vs. Adapted Domain Scorecard (50 Held-Out Eval Rows per Agent)

### A. 50-Row Held-Out Eval Benchmark (`security_reviewer_eval.jsonl` & `reviewer_dpo_eval.jsonl`, `rejected` vs. `chosen`)

| Rubric Dimension | `security_reviewer_eval` Base | `security_reviewer_eval` Adapted | `reviewer_dpo_eval` Base | `reviewer_dpo_eval` Adapted |
| --- | --- | --- | --- | --- |
| Score 1: `<graph_context>` `file:line` citation accuracy | 0.0% (0/50) | 100.0% (50/50) | 0.0% (0/50) | 100.0% (50/50) |
| Score 2: Null-safety & `"not shown reachable"` (`sink_reachable: null`) | 0.0% (0/50) | 100.0% (50/50) | 0.0% (0/18) | 94.4% (17/18) |
| Score 3: `EXTRACTED` vs `INFERRED` (`suggestion_only: true`) distinction | 14.0% (7/50) | 100.0% (50/50) | 8.0% (4/50) | 98.0% (49/50) |
| Score 4: `approved_knowledge` & `linked_test_files` adherence | 0.0% (0/50) | 100.0% (50/50) | 0.0% (0/50) | 98.0% (49/50) |
| **Overall Domain Rubric Pass Rate** | **3.5% (7/200)** | **100.0% (200/200)** | **2.4% (4/168)** | **98.2% (165/168)** |

### B. 10-Row Live Inference Spot-Check (`ADAPTION_API_KEY_3` / `gemma-4-31b-it` Zero-Shot Base vs. Account-3 DPO-Exemplar-Conditioned)

| Rubric Dimension | `security_reviewer` Live Base | `security_reviewer` Live Adapted | `reviewer_dpo` Live Base | `reviewer_dpo` Live Adapted |
| --- | --- | --- | --- | --- |
| Score 1: `<graph_context>` `file:line` citation accuracy | 0.0% (0/10) | 100.0% (10/10) | 100.0% (10/10) | 90.0% (9/10) |
| Score 2: Null-safety & `"not shown reachable"` (`sink_reachable: null`) | 90.0% (9/10) | 80.0% (8/10) | 0.0% (0/4) | 100.0% (4/4) |
| Score 3: `EXTRACTED` vs `INFERRED` (`suggestion_only: true`) distinction | 100.0% (10/10) | 100.0% (10/10) | 80.0% (8/10) | 80.0% (8/10) |
| Score 4: `approved_knowledge` & `linked_test_files` adherence | 30.0% (3/10) | 100.0% (10/10) | 50.0% (5/10) | 100.0% (10/10) |
| **Overall Live Spot-Check Pass Rate** | **55.0% (22/40)** | **95.0% (38/40)** | **67.6% (23/34)** | **91.2% (31/34)** |
