

Claim #1:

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
Claim #2:

-----------------------------------------------------
Claim #3:

-----------------------------------------------------