# Regulatory Spectrum v1.3: sensitivity analysis
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/narchondas/regulatory-spectrum-sensitivity-analysis/blob/main/notebook/Quick_reproduction_sensitivity_analysis_EU_v1_3.ipynb)

Author: Nikos Archontas

ORCID: https://orcid.org/0009-0003-5941-4291

This repository contains the replication material for the sensitivity analysis of the Regulatory Spectrum, a dictionary-based NLP tool that positions AI governance documents along two axes: rights- and citizen-oriented safeguards versus innovation, and voluntary versus mandatory-binding orientation. No new data are introduced. The four documents are taken from the public corpus of the EU artefact, and the preprocessing, vocabularies and scoring functions are copied unchanged from the v1.3 replication notebook, so that researchers can test and evaluate the results reported in the accompanying paper.

## Contents

```
notebook/   Artefact_EU_only_documents_1_Replication_Sensitivity_Analysis.ipynb
              the reference notebook: full v1.3 pipeline (Steps 1-32) with the sensitivity analysis
            Quick_reproduction_sensitivity_analysis_EU_v1_3.ipynb
              a short version that reruns only the sensitivity analysis, without uploading files
results/    Result tables (CSV) reported in the paper and its annex
figures/    Regulatory spectrum with and without the legal-force multiplier
```

## What is tested

One document is taken per category of instrument: the Ethics Guidelines for Trustworthy AI (guidelines, EU_03), the AI Act (law, EU_07), the Apply AI Strategy (policy/strategy, EU_09) and the General-Purpose AI Code of Practice (code of practice, EU_13). Three checks are carried out:

i) **Legal-force multiplier.** Each document is scored twice with the same tokens and vocabularies, once with its own legal-force weight (1.5, 0.8, 0.7 or 0.6) and once with the weight set to 1.0. Since the weight applies only to the mandatory count, only the Y-score can change.

ii) **Large language models.** The same four documents were scored by ChatGPT (GPT-6 Instant), GLM 5.3 Flash (Zhipu AI, accessed through Mistral Vibe Work) and Claude (Sonnet 5.5), three runs per model and one document per new chat, giving 36 valid runs. DeepSeek and Grok were excluded, as their chat interfaces did not read the longer documents in full.

iii) **Web application.** The browser version of the tool, which does not lemmatise the text, was applied to the same documents with the same weights.

## Main results

| Document | Weight | X-score | Y (baseline) | Y (weight 1.0) | Shift | Quadrant change |
|---|---|---|---|---|---|---|
| Ethics Guidelines for Trustworthy AI | 0.7 | -57.53 | -43.94 | -28.51 | +15.43 | No |
| AI Act | 1.5 | -65.66 | 48.73 | 31.84 | -16.89 | No |
| Apply AI Strategy | 0.8 | 61.93 | -67.81 | -61.31 | +6.50 | No |
| General-Purpose AI Code of Practice | 0.6 | -79.62 | -8.76 | 16.60 | +25.36 | Yes (voluntary to mandatory) |

The only change of quadrant concerns the General-Purpose AI Code of Practice, whose wording leans towards mandatory language while adherence to it remains voluntary. The three language models agree with the tool's quadrant in all 27 runs on the other three documents. On the Code they split: ChatGPT and GLM place it on the voluntary side, as the tool does with the multiplier, while Claude places it on the mandatory side in all three runs, as the tool does without it. The web application places all four documents in the same quadrant as the Python pipeline, with differences of at most 4.69 points on the X-axis and 1.56 points on the Y-axis.

<img src="figures/legal_force_sensitivity_spectrum.png" width="600" alt="Regulatory spectrum with and without the legal-force multiplier">

## Reproduction

Two notebooks are provided, and both give identical scores.

i) **Reference notebook** (`Artefact_EU_only_documents_1_Replication_Sensitivity_Analysis.ipynb`). This is the notebook used for the paper. It runs the full v1.3 EU pipeline and adds the sensitivity analysis after Step 11. To run it, open it in Google Colab, upload the eighteen PDF files from the `corpus/` folder of the [EU replication repository](https://github.com/narchondas/eu-ai-governance-corpus-v1-3_Replication) to `/content/eu_ai_governance_artefact/data/raw_documents/` after Step 2, and run the cells in order. The saved outputs are those of the run reported in the paper, with one diagnostic printout removed because it listed unrelated local files. In this notebook, EU_13 still carries its earlier label (see the note on document EU_13 below).

ii) **Quick reproduction** (`Quick_reproduction_sensitivity_analysis_EU_v1_3.ipynb`). Click the "Open in Colab" badge above and select *Runtime > Run all*. The notebook installs its dependencies, downloads the corpus itself and runs in a few minutes, without any file upload or API key. Its preprocessing, vocabularies and scoring functions are copied unchanged from the v1.3 notebook, and its Step 9 checks that the scores match the published values, reporting `All scores reproduced: True`.

To run the quick reproduction locally instead, Python 3.10 or later is required:

```
pip install -r requirements.txt
python -m spacy download en_core_web_sm
jupyter notebook notebook/Quick_reproduction_sensitivity_analysis_EU_v1_3.ipynb
```

The results were produced with spaCy 3.8 and the `en_core_web_sm` model. A different spaCy model version may lemmatise a small number of words differently and shift the scores slightly.

## Notes on the LLM runs

The language model scores in `results/llm_runs_all_36.csv` were recorded by hand from the web chat interfaces between 22 and 23 November 2026, so they cannot be regenerated by running code. Outputs of language models are not deterministic, and a new run with the same prompt may give somewhat different scores. The column `read_in_full` records whether the model reported reading the whole document. Run 1 of ChatGPT and of GLM read the AI Act selectively, and Claude did not read the Model Documentation Form of the General-Purpose AI Code of Practice in any run. Runs 2 and 3 of all three models report a full reading of the AI Act, and the means hardly move, so these flags do not affect the results.

## Note on document EU_13

The corpus file `eu_13_CoP_of_AI-generated_content_merged.pdf` keeps its original name in the EU replication repository, but its text is the complete General-Purpose AI Code of Practice published on 10 July 2025 (Copyright, Safety and Security, and Transparency chapters). It is labelled accordingly in the README, the result tables and the quick reproduction notebook, while the reference notebook keeps the label used at the time of the run.

## Licence

The code is released under the MIT licence (see LICENSE). The EU documents remain subject to the conditions applying to the reuse of Commission and institutional material.

## Citation

Archontas, N. (2026). *Regulatory Spectrum v1.3: sensitivity analysis* [Computer software]. GitHub. https://github.com/narchondas/regulatory-spectrum-sensitivity-analysis

Full citation details for the accompanying paper will be added once it has been published.


## Zenodo archive and academic citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24894557.svg)](https://doi.org/10.5281/zenodo.24894557)

Archontas, N. (2026). *Regulatory Spectrum v1.3: sensitivity analysis* (Version 1.3) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24894557
