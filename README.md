# METABRIC Five-Year Survival Classification

**Özlem Molu | CENG 599 — Generative AI for Interdisciplinary Research | İzmir Institute of Technology (Fall 2026–2027)**

## Research question

How do hidden-layer width, dropout and class weighting affect the generalization of neural networks compared with logistic regression for five-year overall survival classification in breast cancer?

The task is binary five-year vital-status classification, **not** time-to-event survival modeling. The processed METABRIC cohort contains 1,904 records; excluding 60 patients censored before the 60-month horizon yields 1,844 records (1,432 alive, 412 deaths). The 502 inputs combine clinical variables and gene-expression values; outcome, identifiers and treatment-related variables are excluded. Imputation, standardization and encoding use training-set statistics only.

## Methods

- Majority-class and logistic regression baselines; PyTorch MLP with two hidden layers.
- Widths (16,8), (64,32), (256,128); dropout rates 0, 0.2, 0.5; class weighting.
- Stratified training/validation/test partitions, seed 42; three MLP initialization seeds (42, 123, 2026).
- Macro-F1 as the primary validation criterion; complementary balanced accuracy and death-class recall/precision.
- Frozen historical primary test evaluation, with a separately identified exploratory test comparison.

## Recorded results

| Model/configuration | Validation Macro-F1 |
|---|---:|
| Unweighted logistic regression | 0.5823 |
| Weighted logistic regression | 0.5684 |
| Medium MLP (dropout 0.2) | 0.5788 |
| Weighted medium MLP (dropout 0.2) | 0.5951 |

On the recorded frozen primary test, logistic regression obtained Macro-F1 **0.5986**, compared with **0.5850** for the selected weighted MLP. Increasing MLP width from 8,506 to 166,786 parameters gave little validation improvement and substantial train–validation gaps. The results illustrate that greater nonlinear model capacity does not guarantee stronger generalization in a limited, imbalanced biomedical cohort.

![Width ablation](results/figures/width_learning_curves.png)

[Class weighting](results/figures/class_weighting.png) · [Dropout ablation](results/figures/dropout_learning_curves.png) · [Primary test table](results/final_test_comparison.csv)

**Study-specific limits:** Binary classification excludes early-censored patients; the model does not account for censoring as a survival model would. No external cohort validation was done. The test comparison is historical, not prospective.

## Repository structure

```text
data/          # sources, download instructions and fingerprints (inputs excluded)
notebooks/     # metabric_survival_classification.ipynb
results/       # recorded aggregate metrics and figures
requirements.txt
README.md
```

## Data and running the project

See [data/README.md](data/README.md) for exact dataset and model references, download links, expected filenames and original file hashes.
The recorded environment used Python 3.13.11, Windows and CPU-based PyTorch. The provided requirements retain the original recorded pins; install them in an isolated environment. Compatibility with every newer platform is not verified.

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Open the notebook from `notebooks/`, restart the kernel and run cells in order. Input files are discovered in the project's `data/` directory, and regenerated outputs are written under `local_outputs/` (ignored by Git).

## Reproducibility and limitations

These are recorded results from the original course research experiments. Running the notebooks repeats an already evaluated partition and does not create a new independent test. The portfolio preparation did not retrain the models or re-run the entire benchmark. This is an educational research project, not a clinically validated decision system.

The saved notebook outputs were cleared to avoid distributing raw data, identifiers, article text, predictions and transient execution logs. The `results/` directory contains selected original aggregate results and figures; generated outputs are kept separate. Do not commit locally generated row-level data, raw model responses, or credentials.

## AI assistance disclosure

ChatGPT Plus (OpenAI) and OpenCode (Big Pickle) were used in the original work for code development, debugging, experimental workflow organization, and report drafting/editing. Numerical results came from the recorded experiments on real datasets. AI assistance was also used to prepare this portfolio edition.

## References

- Alharbi (2021). [Processed METABRIC data](https://doi.org/10.5281/zenodo.4768795).
- Curtis et al. (2012). The genomic and transcriptomic architecture of 2,000 breast tumours reveals novel subgroups. [Nature](https://doi.org/10.1038/nature10983).
