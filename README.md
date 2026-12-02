# MSc Dissertation: Uncertainty in EHR-grounded Clinical QA

This repository contains the analysis pipeline used for my MSc dissertation on uncertainty in EHR-grounded clinical question answering. The study treats evidence selection and answer generation as two separate stages and measures variability at each stage before examining how the uncertainty measures relate to answer correctness.

## Held-out results

On 100 ArchEHR-QA cases, the reference-informed judge marked 59 representative answers incorrect. AUROC measures how well each signal ranks those errors. Lower area under the risk–coverage curve (AURC) means fewer errors among answers retained as higher-uncertainty cases are set aside.

| Uncertainty signal | AUROC | AURC |
| --- | ---: | ---: |
| Evidence selection | 0.621 | 0.515 |
| Answer generation | 0.583 | 0.543 |
| Equal-weight combination | 0.647 | 0.492 |

The combination had the highest observed AUROC of the three signals. Its paired bootstrap difference from evidence uncertainty alone was +0.026, with a 95% interval from −0.056 to +0.108. The interval includes zero. These figures describe agreement with the study’s correctness judge on this evaluation set. [Held-out metrics](github_results/heldout/prediction_metrics.csv) · [Paired bootstrap comparisons](github_results/heldout/bootstrap_comparisons.csv)

## Notebooks

The notebooks are intended to be read in order:

- [01_data_setup.ipynb](notebooks/01_data_setup.ipynb) — prepares ArchEHR-QA and BioASQ in a common case format.
- [02_evidence_selection_uncertainty.ipynb](notebooks/02_evidence_selection_uncertainty.ipynb) — repeats evidence selection and calculates evidence-selection uncertainty (EU).
- [03_answer_generation_uncertainty.ipynb](notebooks/03_answer_generation_uncertainty.ipynb) — generates repeated answers under fixed representative evidence and calculates answer-generation uncertainty (AU).
- [04_combined_uncertainty_analysis.ipynb](notebooks/04_combined_uncertainty_analysis.ipynb) — compares EU and AU and runs the reliability analyses.

The four linked notebooks are the active workflow. [Archive](Archive/) holds earlier versions. The [development](github_results/development/) and [held-out](github_results/heldout/) folders contain the stored full-run results.

### Local setup

1. Place the ArchEHR-QA development and test XML and key files under `data/dev/` and `data/test/` at the repository root. Put the BioASQ training and batch JSONs under `data/bioasq/`. Notebook 01 lists the precise filenames and uses PubMed to build a local cache.
2. Open the notebooks in order. Notebook 01 prepares inputs in `outputs/processed_data/`. Notebooks 02–04 default to sample mode. Notebook 02 selects three cases per enabled analysis set. Local generation uses Ollama with `gemma3:12b`. Answer clustering also needs the sentence-transformer model.
3. For the Ollama sample in notebook 02, skip the standalone cell immediately after **Shared functions** that sets `VLLM_BASE_URL` and redefines `call_model`. Running it overrides backend selection and sends subsequent generation requests to a vLLM server on port 8000.

## Pipeline

For each case, evidence selection is repeated 10 times. EU is calculated as the mean pairwise Jaccard distance between the selected sentence sets.

A representative evidence set is then formed using a majority rule: a sentence is included if it was selected in at least 50% of the evidence-selection runs.

The representative evidence is kept fixed while 10 answers are generated. The answers are embedded with `sentence-transformers/all-MiniLM-L6-v2` and grouped using agglomerative clustering with cosine distance. AU is calculated from the normalised entropy of the resulting semantic clusters. Mean pairwise cosine distance is also reported as a secondary measure of answer variability.

A representative answer is selected from the largest semantic cluster and compared with the reference answer using a reference-informed LLM judge.

The final analysis includes:

- the relationship between EU and AU;
- relationships between uncertainty and answer error;
- AUROC and risk-coverage/AURC;
- the equal-weight combined score `(EU + AU) / 2`;
- four joint variability profiles;
- bootstrap confidence intervals and paired signal comparisons.

## Main settings

- Evidence-selection runs: 10
- Answer-generation runs: 10
- Generation model: Gemma 3 12B
- Temperature: 0.7
- Top-p: 0.9
- Generation seeds: 1000–1009
- Primary semantic clustering threshold: 0.10 cosine distance
- Correctness judge for the full analysis: Llama 3.3 70B Instruct
- Bootstrap resamples: 5,000
- Bootstrap seed: 42

## Data

ArchEHR-QA is the main EHR-grounded clinical QA dataset. BioASQ is used as a larger biomedical development dataset.

The source datasets are not included in this repository.

## Included results

Only the outputs needed to follow the dissertation analyses are included. Raw repeated generations, full case text, reference answers, judge explanations and processed source data are not committed.

### Development results

`github_results/development/`

- `evidence_summary.csv`
- `answer_summary.csv`
- `threshold_sensitivity.csv`
- `correlations.csv`
- `prediction_metrics.csv`
- `bootstrap_metrics.csv`
- `bootstrap_comparisons.csv`
- `joint_profile_summary.csv`
- `risk_coverage.csv`
- `selective_review.csv`
- `judge_run_metadata.json`

### Held-out results

`github_results/heldout/`

- `evidence_summary.csv`
- `answer_summary.csv`
- `threshold_sensitivity.csv`
- `correlations.csv`
- `prediction_metrics.csv`
- `bootstrap_metrics.csv`
- `bootstrap_comparisons.csv`
- `joint_profile_summary.csv`
- `risk_coverage.csv`
- `selective_review.csv`

These files contain the corresponding results for the 100 held-out ArchEHR-QA cases used for the final evaluation.

## Outputs not included

The following are deliberately excluded from the public repository:

- raw repeated-generation JSONL files;
- case-level answer clustering files;
- judge outputs and explanations;
- `case_analysis.csv`;
- `manual_judge_review.csv`;
- processed dataset files;
- PubMed cache files.
