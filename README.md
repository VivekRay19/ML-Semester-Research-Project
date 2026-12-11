# ML-Semester-Research-Project

## Repository scope

This is the **Group 3 repository**. It contains Group 3's 55-paper list and supporting work completed through **Week 3**.

**All Week 4 files and combined Component D deliverables are stored only in Group 8's shared repository:**

`https://github.com/Jaycubic/Component_D_Published_Papers`

The combined 107-paper dataset, Week 4 files, analysis scripts, generated figures, and final report should therefore be accessed from Group 8's repository, not this one.


## Literature Audit — Component D

**Course:** Principles of Machine Learning  
**Component:** D — Literature Audit  
**Group:** 3  
**Partner group:** Group 8

This repository documents the literature-audit work carried out by Groups 3 and 8. The audit examines published applied machine-learning studies that compare multiple classifiers on tabular supervised-classification problems.

The broader question is: **When a paper declares one classifier to be the best, how strong is the evidence that it is genuinely better than the alternatives?**

## Project objective

Published studies often compare several classifiers and report a winning model. However, the model with the highest observed score is not necessarily meaningfully better than the runner-up. The ranking may be affected by sample size, the number of classifiers tested, validation design, random variation, and incomplete reporting.

For each eligible paper, the audit records information such as sample size, outcome events, class prevalence, classifier counts, declared winner, winner and runner-up scores, comparison metric, validation protocol, statistical evidence, claim strength, and methodological notes.

## Work completed: Week 1 to Week 4

### Week 1 — Set up the audit
- Collected the first **20 papers**.
- Established eligibility criteria.
- Checked full-text availability because runner-up scores and validation details were often missing from abstracts.
- Designed and began using a structured coding form.
- Started screening and coding papers against the criteria.

### Week 2 — Expand and test the coding process
- Collected another **20 papers**, bringing Group 3's collection to **40 papers**.
- Independently coded the **10 shared calibration papers** supplied by the professor.
- Reviewed coding differences and identified areas needing clearer instructions.
- Documented **7 rejected papers** and their exclusion reasons.
- Identified recurring issues, especially unclear runner-up scores and validation reporting.
- Added fields for the total number of classifiers evaluated and the metric used for the winner–runner-up comparison.

### Week 3 — Improve the codebook and complete the 55-paper collection
- Collected a further **15 papers**, bringing Group 3's collection to **55 papers**.
- Group 8 also completed its collection of **55 papers**.
- Introduced **Codebook v2** to make coding rules clearer and more consistent.
- Clarified how to record sample size, runner-up scores, validation protocols, statistical evidence, ties, and claim strength.
- Standardised missing-value recording and paper identifiers, and reviewed earlier entries using the updated rules.
- Revisited the shared calibration papers and earlier coding so the updated definitions were applied consistently.

### Week 4 — Review the merged 107-paper collection
- The two groups' collections were combined. After removing **3 duplicate papers**, the combined dataset contained **107 unique papers**: 52 unique to Group 3, 52 unique to Group 8, and 3 collected by both groups.
- The professor asked the groups to create files recording information about the **107 papers**.
- The paper records and related files are maintained in **Group 8's repository**.
- **Group 3 checked all the files** in the shared repository during Week 4, reviewing the records for completeness and consistency.
- Group 3's 55-paper table and calibration files are stored in `data/group3/` in the shared repository.
- The merged files are `audit_merged.csv` and `audit_merged.xlsx`. They contain 107 unique papers, with new `paper_id` values from 1 to 107. The `source_group`, `g3_paper_id`, and `g8_paper_id` fields preserve the original source identifiers.
- The merged table also includes `year` (taken from the citation) and `observed_gap` (declared winner score minus runner-up score, where both are available).
- The merge and cleaning process is documented in `cleaning_log.csv` (6 logged changes), while `overlap_comparison.csv` records the field-level differences for the three shared papers.
- The three overlap papers were checked against their full texts. Across the 42 field comparisons, 22 agreed without a change; the remaining differences were reviewed and reconciled.
- The ten calibration papers were compared before and after Codebook v2. Agreement improved on several fields, including sample size (9/10 to 10/10) and winner score (8/10 to 10/10). Runner-up-score agreement remained 5/10, showing that some source papers do not report this information clearly.
- Group 3 checked all the files in the shared repository during Week 4. The merged table is still marked **preliminary**: the 107-paper merged table had one coding pass per paper, except for the three overlap papers, which had two group codings. The merged table was not independently double-coded by a second coder.

**Important:** Group 3's own collection reached 55 papers in Week 3. The final combined collection of 107 unique papers was produced by merging the Group 3 and Group 8 collections and removing the three overlaps.

## Current dataset

| Category | Count |
|---|---:|
| Group 3 collection | 55 |
| Group 8 collection | 55 |
| Papers collected by both groups | 3 |
| Final combined unique papers | **107** |
| Papers unique to Group 3 | 52 |
| Papers unique to Group 8 | 52 |
| Rejected papers documented by Group 3 during earlier screening | 7 |
| Shared calibration papers | 10 |

`55 + 55 - 3 duplicates = 107 unique papers`

The 10 calibration papers were supplied as a shared coding exercise. They should not automatically be added to the 107-paper total unless confirmed as part of the final merged corpus.

## Screening criteria

A paper qualifies when it meets all of these requirements:

1. **Applied machine-learning study:** A real-world applied prediction problem, rather than primarily a new algorithm or benchmark.
2. **Tabular supervised classification:** Structured/tabular data with a categorical outcome.
3. **At least two classifiers:** Multiple classification algorithms evaluated for the same task or dataset.
4. **Comparative claim:** The paper identifies or discusses a best, highest-performing, or preferred model.
5. **Sample size reported:** The sample size used for model analysis can be identified.
6. **Publication eligibility:** Published in English in 2019 or later.

Full-text review matters because abstracts do not always provide the winner, runner-up score, modelling sample size, or validation protocol.

## Coding and data-quality rules

The audit aims to preserve what each paper actually reports rather than fill gaps with assumptions.

- Record unavailable information as **NR** where required by the codebook.
- Use the sample size relevant to the model analysis, not automatically the recruited cohort.
- Compare winner and runner-up using the same metric and evaluation setting wherever possible.
- Record the metric used, such as AUC, accuracy, or F1.
- Distinguish individual-model confidence intervals from tests or intervals that directly compare two models.
- Record ties explicitly instead of forcing a unique winner.
- Preserve ambiguities and discrepancies in the notes.
- Do not infer a runner-up score if the paper does not report it.
- Retain source information so coded values can be checked against the original paper.

### Important coding fields

| Field | What it records |
|---|---|
| `paper_id` | Unique identifier for a paper |
| `citation` | Full bibliographic citation |
| `doi_or_url` | DOI or source URL |
| `sample_size` | Sample size used for the model analysis |
| `n_events` | Number of outcome events, where available |
| `prevalence` | Outcome prevalence or class distribution |
| `n_classifiers` | Number of classifiers compared |
| `n_classifiers_total` | Every distinct classifier evaluated, including supplementary analyses |
| `winner` | Classifier identified by the authors as the winner |
| `winner_score` | Reported performance of the winner |
| `runner_up_score` | Reported performance of the second-best model, when available |
| `gap_metric` | Metric used for the winner–runner-up comparison |
| `protocol` | Validation/testing approach |
| `ci_individual` | Whether individual-model confidence intervals are reported |
| `test_comparison` | Whether a direct comparison test or interval is reported |
| `winner_tie` | Whether the paper reports a tie or no unique winner |
| `claim_strength` | Whether the comparative claim is strong, hedged, or negative |
| `notes` | Ambiguities, discrepancies, screening decisions, and observations |

The actual columns in the final data files are authoritative if they differ from this explanatory summary.

## Screening and coding insights

| Issue | What it means |
|---|---|
| Unique-winner problem | Some papers report tied scores or do not establish one unique best model. |
| Metric inconsistency | A model may be called best based on one metric but not have the highest score on another. |
| Validation heterogeneity | Studies use different validation methods, which should be recorded rather than treated as interchangeable. |
| Sample-size variation | The recruited cohort, final modelling sample, training set, and test set may differ. |
| Winner-verification problem | The abstract may not provide enough information to verify the winner or runner-up. |
| Classifier-count ambiguity | The number of classifiers described in the methods may differ from the number evaluated in the results. |

## Reproducibility and fresh-clone setup

The project should be reproducible from a fresh clone. The Step 4 scripts use paths relative to the repository, not paths tied to an individual computer.

### Requirements

The repository's `requirements.txt` pins the Python dependencies:

```text
numpy==1.26.4
scipy==1.16.0
matplotlib==3.9.2
openpyxl==3.1.2
python-docx==1.2.0
```

The documented environment is **Python 3.12**.

### 1. Clone the repository

The shared working repository is Group 8's GitHub repository:

[https://github.com/Jaycubic/Component_D_Published_Papers](https://github.com/Jaycubic/Component_D_Published_Papers)

Clone it and enter the project folder:

```bash
git clone https://github.com/Jaycubic/Component_D_Published_Papers.git
cd Component_D_Published_Papers
```

This repository contains Group 3's work through Week 3: its 55-paper list and the supporting Week 1–3 screening, coding, and calibration files. All Week 4 files and the combined project deliverables are maintained only in Group 8's shared repository. Group 3's Week 3 files are also included in the shared repository under `data/group3/`.

### 2. Create and activate a virtual environment

**Windows PowerShell**
```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

### 3. Install the pinned dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Week 4 files and combined project outputs

**Important repository boundary:**

- This Group 3 repository contains the Group 3 paper list (55 papers) and supporting work completed through Week 3.
- Group 3 did not upload the Week 4 combined-project files to this repository.
- All Week 4 files, the combined 107-paper dataset, merged analysis outputs, scripts, figures, and final report are maintained **only** in Group 8's shared repository.

Group 8 shared repository:

`https://github.com/Jaycubic/Component_D_Published_Papers`

To access the Week 4 files, clone Group 8's repository:

```bash
git clone https://github.com/Jaycubic/Component_D_Published_Papers.git
cd Component_D_Published_Papers
```

The five Step 4 scripts below belong to the Group 8 shared repository. They are documented here for reference only; they are not part of this Group 3 repository unless separately added.

```bash
python tools/build_audit_merged.py
python tools/agreement_analysis.py
python tools/descriptive_stats.py
python tools/agreement_figure.py
python tools/build_report.py
```

### 5. What to verify in this Group 3 repository

When checking this repository, verify that:

- The Group 3 paper list contains **55 papers**.
- The supporting files reflect work completed through Week 3.
- The README does not imply that the combined 107-paper dataset or Week 4 deliverables are stored here.

For the combined Week 4 outputs, use Group 8's shared repository instead. Those outputs include the 107-paper merged dataset, cleaning and overlap records, agreement results, descriptive statistics, figures, and final report.
