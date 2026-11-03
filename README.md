# ML-Semester-Research-Project

## Literature Audit — Component D

Semester Research Project | Principles of Machine Learning | Component D: The Literature Audit

This repository contains the literature-audit dataset for Component D, documenting published studies that compare multiple machine-learning classifiers on applied, tabular supervised-classification problems.

The purpose of the audit is to build a transparent evidence base for the broader research question: how often are published classifier comparisons performed on datasets where sample size may be too limited to support reliable winner selection?

## Project Objective

Published machine-learning studies frequently compare several classifiers and report a "best" model. However, when datasets are small, the identity of the winning classifier can be unstable and the reported performance of the winner can be optimistic.

This audit records the information needed to connect published classifier comparisons to the project's later simulation and power analysis.

For every qualifying paper, the audit captures:

- Sample size
- Number of outcome events where available
- Class prevalence
- Number of classifiers compared
- Total number of classifiers evaluated
- Declared winning classifier
- Winner's reported performance
- Runner-up performance
- Metric used for the winner/runner-up comparison
- Validation/testing protocol
- Whether testing or statistical uncertainty was reported
- Whether the comparative claim appeared in the abstract
- Notes about important methodological or reporting details

## Current Dataset

| Category | Count |
|---|---:|
| Qualifying papers | 40 |
| Rejected/excluded papers documented | 7 |
| Total papers screened and documented | 47 |

The repository contains:

- **40 qualifying papers** — papers that passed the current screening criteria.
- **10 agreement-check papers** — independently coded papers provided by the professor, maintained as a separate file.
- **Rejection Tally** — papers screened but excluded, together with the rejection taxonomy.
- **Screening Insights** — recurring methodological and screening issues identified during the audit.

The main research workbook also contains supporting worksheets for the audit.

Important: These counts represent the current working dataset and form part of the planned 400-paper literature audit. The dataset is expected to grow as screening continues.

## Screening Criteria

A paper is treated as qualifying when it satisfies the following screening requirements:

### Applied machine learning study

The study addresses a real-world applied research question rather than being primarily a methodological benchmark or classifier-comparison paper.

### Tabular supervised classification

The prediction task uses structured/tabular data and a categorical outcome.

### At least two classifiers compared on the same data

Multiple classification algorithms must be evaluated for the same prediction task/dataset.

### Comparative claim / winner identified

The paper must make a comparative claim that identifies one model as the best, highest-performing, or otherwise preferred model.

### Sample size reported

The study must report enough information to identify the sample size used for the model analysis.

### Publication eligibility

The study must be in English and published in the project's defined date window (2019 or later).

## Handling Borderline Cases

The audit does not silently assume missing information.

When a paper contains ambiguity — for example, different sample sizes for the collected cohort and the final modelling cohort, unclear runner-up scores, or conflicting performance metrics — the issue is recorded in the notes field.

This is intentional: the audit is designed to preserve uncertainty rather than manufacture precision.

## Data Dictionary

| Field | Description |
|---|---|
| Paper No. | Internal sequential identifier |
| paper_id | Identifier assigned to each paper |
| citation | Full bibliographic citation |
| doi_or_url | DOI or source URL used to access the paper |
| sample_size | Sample size used for the relevant model analysis |
| n_events | Number of positive/outcome events, where applicable |
| prevalence | Outcome prevalence or class distribution information |
| n_classifiers | Number of classifiers compared |
| winner | Classifier identified as the winner/best model |
| winner_score | Reported performance of the winner |
| runner_up_score | Reported performance of the second-best model when available |
| protocol | Train/test split, cross-validation, external validation, etc. |
| test_reported | Whether testing/uncertainty/statistical comparison information was reported |
| claim_in_abstract | Whether the comparative claim was explicitly present in the abstract |
| notes | Screening decisions, ambiguities, discrepancies, and methodological observations |
| n_classifiers_total | Every distinct classifier evaluated anywhere in the paper, including supplementary material |
| gap_metric | Metric used for the winner and runner-up comparison, such as AUC, accuracy, F1, or another metric |

## Examples of Important Audit Cases

The dataset deliberately retains cases where the published evidence is not perfectly straightforward.

### Winner-definition ambiguity

Some papers identify a model as the overall winner even when another classifier has a higher value for a particular metric. These cases are retained with an explanatory note rather than forcing the data into a single simplistic ranking.

### Different modelling sample sizes

Some studies begin with one cohort size but use a smaller population after exclusions or missing-data handling. The audit records the sample size relevant to the modelling analysis and documents the original cohort size in the notes where necessary.

### Missing runner-up information

Some papers clearly identify a winner but do not report the exact score of the runner-up. In these cases, the runner-up field is recorded as NR rather than estimated.

### Excluded single-classifier studies

A study can be highly relevant to machine learning while still failing this audit. For example, a paper evaluating only one ML classifier does not satisfy the requirement for a comparison of two or more classifiers.

### Methodological/benchmark studies

Studies whose primary purpose is to compare algorithms or benchmark datasets rather than answer an applied real-world prediction question are excluded under the applied-study criterion.

## Rejection Log

The Rejection Tally documents seven excluded papers.

To make exclusions reproducible, rejected papers are assigned a standardized primary rejection taxonomy rather than using ad-hoc descriptions.

Current rejection taxonomy categories include:

- Non-applied / methodological / benchmark study
- Publication eligibility failure
- Insufficient classifier comparison
- No unique winner
- Incompatible comparison design
- Required outcome information unavailable for complete coding
- Required comparative score unavailable

The taxonomy is intended to make exclusion decisions consistent and to distinguish different types of eligibility failure.

Keeping rejected papers is important because it makes the screening process auditable rather than showing only the papers that survived.

## Screening Insights

The screening process revealed several recurring issues that were important when deciding whether a paper genuinely satisfied all inclusion criteria.

| Screening insight | What we found |
|---|---|
| Unique-winner problem | Some papers report ties for the highest score or do not establish one unique best model. In such cases, record ties explicitly rather than forcing a unique winner. |
| Metric inconsistency | A model identified as “best” by the authors may not have the highest value on every metric. Winner and runner-up scores must be compared using the same metric and evaluation set. |
| Validation heterogeneity | Papers use different evaluation strategies, including hold-out splits, k-fold cross-validation, external validation and bootstrap resampling. These methods should be recorded accurately and not treated as interchangeable. |
| Sample-size variation | The initial cohort, final analytic sample, training set and test set may differ. Record the sample size relevant to the model comparison and explain exclusions or separate validation cohorts in the notes. |
| Winner-verification problem | The abstract alone may not establish the winner or runner-up. Check the full comparative results tables and supplementary material where available. If a value cannot be confirmed, record NR rather than infer it. |
| Classifier-count ambiguity | Some studies report a different number of model approaches in the methods than the number shown in their comparative results table. Count distinct evaluated models consistently and document ambiguous cases. |

## Winner Consistency Audit

As an additional quality-control step, the included studies were checked to determine whether the classifier identified as the paper's winner was consistent with the reported comparative results under the same evaluation setting and metric.

This was important because a paper's narrative conclusion does not always correspond directly to the highest numerical value in an individual metric. Rather than silently overriding the authors' conclusion, such cases were retained and explicitly documented in the notes.

This check also helped distinguish genuine winner selection from situations where the paper reported multiple metrics, different validation settings, or conflicting performance values.

## Audit Workflow

The intended workflow is:

Literature search  
↓  
Initial screening  
↓  
Apply inclusion/exclusion criteria  
↓  
Full-text access  
↓  
Extract standardized fields  
↓  
Record ambiguities  
↓  
Quality-control / agreement check  
↓  
Final literature-audit dataset  
↓  
Map published sample sizes to the project's power surface

The spreadsheet is therefore an audit dataset, not merely a bibliography.

## Relationship to the Research Project

Component D supplies the empirical literature layer for the broader project.

The overall research design investigates whether small samples can make classifier winner selection unstable and inflate the apparent performance of the selected winner.

The literature audit contributes the real-world quantities needed to compare published practice with the project's simulation results, particularly:

- Sample size
- Number of classifiers
- Total number of classifiers evaluated
- Class prevalence
- Winner/runner-up performance gap
- Metric used for the comparison
- Validation protocol
- Uncertainty/statistical testing practices

The eventual goal is to determine how frequently published classifier comparisons resemble regions of the project's simulated setting where winner selection may be unreliable.

## Data Quality Principles

This audit follows several principles:

- Do not guess missing values.
- Preserve the paper's reported terminology where possible.
- Distinguish reported values from calculated values.
- Document discrepancies instead of silently correcting them.
- Record exclusion reasons explicitly.
- Use the modelling sample size when it differs from the originally recruited cohort.
- Keep source links for traceability.
- Treat the screening rules as fixed criteria rather than deciding eligibility on a paper-by-paper basis.

Reported values are preserved as published. Derived quantities, such as prevalence calculated from reported event counts and sample size, are treated as derived values and are not presented as directly reported measurements.

## Current Status

Phase: Literature Audit / Component D

Current qualifying papers: 40

Current documented exclusions: 7

Agreement-check papers: 10

Status: Ongoing — the initial 40-paper dataset and agreement check have been prepared, and the literature audit will continue to expand during the screening stage.

## Reproducibility and Transparency

The spreadsheet is intended to allow a reviewer or instructor to trace each included paper from:

citation → source → eligibility decision → extracted evidence → coded variables → notes

The repository should therefore be treated as a living research record. Changes to inclusion criteria or previously coded values should be documented through Git commits rather than silently replacing the original information.

## Source and Citation

Each paper's DOI or source URL is stored directly in the dataset. The original papers remain the authoritative source for the extracted values.

This repository contains research notes and structured literature-audit data; it does not reproduce the full text of the cited publications.

## Team

Aliraza Mulla  
Riya Shingare  
Guru Sandeep Mygapula  
Vivek Ray

Course: Principles of Machine Learning

Component: Week 2 — Component D: The Literature Audit

Group: Group 3

## License / Academic Use

This repository is intended for academic coursework and research documentation.

The cited publications remain the property of their respective authors and publishers. This repository stores bibliographic information, extracted study-level metadata, screening decisions, and research notes.
