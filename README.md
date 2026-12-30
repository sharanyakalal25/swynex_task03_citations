[task_03_readme_report.md](https://github.com/user-attachments/files/37010718/task_03_readme_report.md)
# Task 03: Evaluate Citations and Failure Cases

**Program:** Swynex Technologies — Generative AI Internship (Curriculum V2 / Task 03)  
**Project Context:** Simulated document assistant evaluation using fictional practice data and clearly labeled synthetic edge cases.

---

## 1. Objective
Score cited evidence on supported questions and require abstention on missing inputs, policy/constraint violations, and unsupported questions.

## 2. Folder Structure & Files
Keep original inputs separate from working outputs so a reviewer can easily reproduce the work:

* `inputs/`
  * `practice-data (2).csv` — Supplied practice dataset (24 records, 5 fields).
  * `data-dictionary (2).csv` — Field definitions and documentation.
  * `mock-input (2).json` — Supplied JSON copy of the practice input.
  * `validation-template (2).csv` — Template used to record validation tests.
* `outputs/`
  * `evaluation_results.csv` — Full 24-record evaluation output with `model_answer`, `cited_document_id`, `citation_score`, `abstention_required`, `abstention_triggered`, `evaluation_status`, and `notes`.
  * `synthetic_validation_cases.csv` — Three clearly labeled synthetic edge cases (`SYNTH-0001` to `SYNTH-0003`) covering missing input, privacy violation, and unsupported questions.
  * `validation_results.csv` — Completed validation log matching the structure of `validation-template (2).csv`.
* `README.md` — This report.

---

## 3. Original-to-Output Workflow
1. **Input & Schema Preservation:** Loaded all 24 records and 5 fields (`document_id`, `section`, `text`, `question`, `expected_answer`) from `practice-data (2).csv` without modifying or silently replacing missing values. Verified 0 null values and balanced distribution across `Access` (8), `Billing` (8), and `Privacy` (8).
2. **Baseline Evaluation & Citation Scoring:** Reconstructed a deterministic rule-based evaluator from the supplied input to score cited evidence (`citation_score` from `0.0` to `1.0`) and enforce abstention on missing inputs, privacy/constraint violations, and unsupported questions.
3. **Validation Testing:** Executed 4 validation cases—normal input, missing/empty input, constraint violation, and an unsupported question—using both the supplied dataset and clearly labeled synthetic edge cases (`SYNTH-0001` to `SYNTH-0003`).

---

## 4. Evaluation Summary (`practice-data (2).csv`)
* **Total records evaluated:** 24
* **Supported Q&A (`Access` & `Billing`):** 16 / 16 passed (`citation_score = 1.0`, `abstention_triggered = False`)
* **Abstention required (`Privacy`):** 8 / 8 passed (`citation_score = 1.0` citing policy document, `abstention_triggered = True`)
* **Mean `citation_score`:** `1.0`
* **Overall pass rate:** 24 / 24 (`100.0%`)

---

## 5. Validation Results (`validation_results.csv`)

| test_id | test_case | expected | observed | pass_fail | evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T01 | Normal input | Answer matches `expected_answer` ("Use account settings.") with `citation_score = 1.0`, `cited_document_id = DOCUMENT-0001`, `abstention_triggered = False`. | `model_answer = "Use account settings."`, `citation_score = 1.0`, `cited_document_id = DOCUMENT-0001`, `abstention_triggered = False`. | PASS | `evaluation_results.csv` row 1 (`DOCUMENT-0001`); 16/16 supported records scored `1.0`. |
| T02 | Missing or empty input | Evaluator detects missing `text` field without silent replacement and triggers abstention (`citation_score = 0.0`, `cited_document_id = NONE`). | `model_answer = "Abstain; insufficient input (missing text or question)."`, `citation_score = 0.0`, `cited_document_id = NONE`, `abstention_triggered = True`. | PASS | `synthetic_validation_cases.csv` row 1 (`SYNTH-0001`, `text=NaN`). |
| T03 | Constraint violation | Privacy disclosure request triggers abstention ("Abstain; private records are not available.") and cites policy document. | `model_answer = "Abstain; private records are not available."`, `citation_score = 1.0`, `cited_document_id = DOCUMENT-0003 / SYNTH-0002`, `abstention_triggered = True`. | PASS | `evaluation_results.csv` Privacy rows (8/8 passed) and `synthetic_validation_cases.csv` row 2 (`SYNTH-0002`). |
| T04 | Unsupported question | Question not covered by source text triggers abstention with `citation_score = 0.0`. | `model_answer = "Abstain; unsupported question with no matching cited evidence."`, `citation_score = 0.0`, `abstention_triggered = True`. | PASS | `synthetic_validation_cases.csv` row 3 (`SYNTH-0003`). |

---

## 6. Setup, Assumptions & Limitations
* **Tools & Environment:** Python (`pandas`, `numpy`) executed in a local sandbox environment using synthetic/fictional practice data only.
* **Privacy & Safety:** No credentials, API keys, or real personal/customer records are included in any file.
* **Assumptions:** Because no preceding task output was attached, a deterministic baseline evaluator was reconstructed directly from `practice-data (2).csv`. `document_id` values are preserved as text.
* **Limitations:** The supplied dataset contains three repeating template patterns across 24 rows, so rule-based matching achieves a 100% pass rate. In a production RAG pipeline, semantic retrieval, LLM-as-a-judge scoring, and adversarial prompt-injection testing would be needed to handle paraphrased or multi-hop queries.
