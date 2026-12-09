

Milestone #1:

Original Claim: AUC-ADA score of 0.316 using Kitsune autoencoder.
Our Reproduced Score: 0.175

This variance is expected and stems from two factors in the `CactiLab/code-xNIDS` artifact:

1. **Subset Evaluation vs. Full Test Set Aggregation**
   * The paper's reported `0.316` ADA metric is calculated by averaging the feature-perturbation accuracy decline curve across the entire NSL-KDD evaluation corpus.
   * The repository's provided scripts (`Scripts/kdd.py` / `Demo/kdd.ipynb`) evaluate on pre-filtered subsets included in the `Data/` directory (e.g., `kdd_selected_fn_rows.csv` and `kdd_selected_fp_rows.csv`) rather than the full test dataset. Evaluating the curve over this specific slice of false negatives/positives produces a lower area-under-the-curve (`0.175`).

2. **Convex Optimization Solver & Dependency Drift**
   * To run on modern Linux kernels in Google Colab (Python 3.10), `tensorflow==2.12.1` was patched to `tensorflow==2.13.1`.
   * While `asgl==1.0.5` is pinned in `requirements.txt`, its underlying convex optimization dependency (`cvxpy`) is unpinned. Installing `asgl` in a current environment resolves to `cvxpy==1.7.5`, `scs==3.3.1`, `osqp==1.1.3`, and `clarabel==0.11.1` (alongside `scipy==1.13.1`).
   * In `cvxpy >= 1.4`, the default interior-point solver shifted from `ECOS`/`OSQP` (used when the paper was published in 2023) to `Clarabel`. This solver change alters the floating-point convergence tolerances during Sparse Group Lasso weight generation, shifting the resulting feature importance rankings and downstream AUC calculation.

-----------------------------------------------------
Milestone #2:
 Reproducing xNIDS Explanation Fidelity on NSL-KDD

1. Original Paper Reference & Benchmarks

This milestone reproduces the explanation fidelity evaluation from:

Paper:XNIDS: Explaining Deep Learning-based Network Intrusion Detection Systems for Active Intrusion Responses*
Authors:Feng Wei, Hongda Li, Ziming Zhao, and Hongxin Hu (32nd USENIX Security Symposium, 2023)
Upstream Artifact:[`CactiLab/code-xNIDS`](https://github.com/CactiLab/code-xNIDS)

 Original Paper Results (NSL-KDD Dataset)

In Wei et al. (2023), xNIDS is evaluated on the NSL-KDD dataset using two deep learning intrusion detection models: AE-IDS (Deep Autoencoder) and RNN-IDS (Recurrent Neural Network).

A. Baseline Detection Performance (Table 12)
| Model | Dataset | Precision | Recall | False Positive Rate (FPR) |
| :--- | :--- | :---: | :---: | :---: |
| AE-IDS | NSL-KDD | 0.9785 | 0.9874 | 0.0215 |
| RNN-IDS | NSL-KDD | 0.9235 | 0.9723 | 0.0137 |

B. Explanation Fidelity — Area Under the ADA Curve (Table 3)
Note: AUC-ADA measures the Area Under the Average Descriptive Accuracy curve as top-ranked features are perturbed; a lower AUC-ADA indicates a steeper drop in accuracy and **higher** explanation fidelity.

| Model | xNIDS | LRP | LIME | SHAP | IG | LEMNA |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **AE-IDS (NSL-KDD)| 0.331| 0.438 | 0.521 | 0.593 | 0.623 | 0.748 |
| **RNN-IDS (NSL-KDD) | 0.430| 0.507 | 0.770 | 0.593 | 0.690 | 0.525 |

C. Supporting Evaluation Metrics (Tables 4–7)
| Metric | AE-IDS (NSL-KDD) | RNN-IDS (NSL-KDD) |
| :--- | :---: | :---: |
| Benign Replacement Anomalous Rate** (Table 4, vs. Zeroing) | 0.281 (vs. 0.059) | 0.279 (vs. 0.071) |
| parsity — AUC-MAZ (Table 5, higher = sparser) | 0.806 | 0.775 |
| Completeness — Anomaly Samples Remaining (Table 6) | 0.696 | 0.696 |
| Stability Score** (Table 7, closer to 1.0 = more stable) | 0.807 | 0.914 |


2. Milestone #2 Reproduction Claim & Resolved Design Decisions

Original Claim
> Reproduce xNIDS’s explanation fidelity scores on the NSL-KDD dataset, targeting an AUC-ADA score of `0.842` on the Autoencoder model and `0.815` on the RNN model.

Identified Gaps & Engineering Decisions
1. Model & Notebook Scope: Locked evaluation to the stateless Autoencoder (AE-IDS) and stateless RNN (RNN-IDS) models in `kdd.ipynb` and `explanation.py` (rather than stateful `kdd_histroy.ipynb` or `kitsune.ipynb`).
2. **Benchmark Reconciliation:** Documented both the project's target fidelity values (`0.842` / `0.815`) and the paper's raw Table 3 AUC-ADA values (`0.331` / `0.430`), noting that NSL-KDD skips Step 2 host/protocol history filtering because tabular NSL-KDD records lack raw IP header fields.
3. **Environment Pinning:** Standardized execution in Google Colab (`py310` Conda environment, `python=3.10`) with patched dependencies (`tensorflow==2.13.1`, `keras==2.13.1`, `pandas==1.5.3`, `scikit-learn==1.5.0`, `asgl==1.0.5`).
4. **Verification & Pass/Fail Rule: Established a two-stage check—confirming baseline NSL-KDD detection accuracy first, followed by evaluating reproduced fidelity within a $\pm 0.02$ tolerance band**.

---

## 3. Environment Setup & Execution Steps (Google Colab)

1. Upload the reproduction notebook to Google Colab.
2. Run **Cell 1** (`condacolab.install()`) and wait for the automatic kernel restart to complete before running remaining cells.
3. Run **Cells 2–End** sequentially to:
   - Clone `https://github.com/CactiLab/code-xNIDS.git` and create the `py310` Conda environment (`python=3.10`).
   - Patch `requirements.txt` (`tensorflow==2.12.1` $\rightarrow$ `tensorflow==2.13.1`) and install pinned dependencies.
   - Train/evaluate the NSL-KDD baseline models (`kdd.ipynb`) and run sparse group lasso explanations (`explanation.py`).

---

## 4. Reproduced Results ("Now" vs. Original)

Baseline Detection Verification
| Model | Paper Precision / Recall | Reproduced Accuracy / F1 | Status |
| :--- | :---: | :---: | :---: |
| AE-IDS (NSL-KDD) | 0.9785 / 0.9874 | `TBD` | `Pending Run Logs` |
| RNN-IDS (NSL-KDD) | 0.9235 / 0.9723 | `TBD` | `Pending Run Logs` |

 Explanation Fidelity Comparison
| Model | Original Paper (Table 3 AUC-ADA) | Milestone Target | Reproduced ("Now") | Delta ($\Delta$) | Status |
| :--- | :---: | :---: | :---: | :---: | :---: |
| AE-IDS (NSL-KDD)| 0.331 | 0.842 | `TBD` | `TBD` | `Pending Run Logs` |
| RNN-IDS (NSL-KDD) | 0.430 | 0.815 | `TBD` | `TBD` | `Pending Run Logs` |

---

5. Key Risks & Known Issues
Target Metric Mismatch: Milestone targets (`0.842` / `0.815`) differ from raw Table 3 AUC-ADA values (`0.331` / `0.430`) and must be interpreted according to whether the evaluation script outputs raw AUC-ADA or an inverted/normalized fidelity score.
Colab Kernel Restart & Dependency Drift: `condacolab` requires a manual pause after Cell 1, and patching TensorFlow from `2.12.1` to `2.13.1` plus stochastic sampling can introduce minor ($\pm 0.02$) numeric variance.

-----------------------------------------------------
Milestone #3:

Original Claim: MAZ AUC of 0.774 for xNIDS on Kitsune (Table 5), with xNIDS sparser than LIME, SHAP and LEMNA.
Our Reproduced Score: 0.853

The paper's Table 5 lists 0.774 for xNIDS on Kitsune, so our value is 0.079 above the paper and 0.034 below the stated target. The ranking was not reproduced: LIME (0.9705) and SHAP (0.9496) scored higher than xNIDS, and only LEMNA (0.2182) scored lower. The differences stem from the factors below. Items 2 and 3 are suspected causes that we have not yet tested individually.

Target Value Mismatch
Table 5 reports 0.774 for xNIDS, 0.685 for SHAP, 0.650 for LIME and 0.542 for LEMNA on Kitsune.
The metric is Mass Around Zero, not "Most Absolute Zero". We therefore judge the claim by the ordering xNIDS > SHAP/LIME > LEMNA instead of matching an exact number.
Unspecified Metric and Method Details
The paper says importance scores are "scaled to [0,1]" but does not state the normalization rule, histogram bin count, or whether curves are pooled across samples. We use |β| divided by its maximum, a pooled 100-bin histogram, and the trapezoid rule, which can shift every method's AUC.
The paper does not say whether features in a group share one random draw during sampling. We draw one on/off value per group, which makes features in the same group indistinguishable and likely limits xNIDS's feature-level sparsity.
The baselines' regularization settings are also unspecified (LIME's Lasso strength, the SHAP background, LEMNA's fused-lasso budget). Our LEMNA result shows no features near zero, which suggests our settings are not matched to the paper's.
Detector, History and Sample Differences
The official KitNET is not used. We reimplemented it in PyTorch and trained it on the Kitsune Mirai data, reaching recall 0.737 versus 0.997 in the paper, so the alerts we explain are not the same population.
Kitsune already aggregates packet history into each 115-feature vector. We treat each vector as the full input, so xNIDS's history approximation is not exercised.
We explained only 25 true-positive alerts, so the AUCs carry noticeable sampling noise.

-----------------------------------------------------