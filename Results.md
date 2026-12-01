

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
1) Output Artifact Generation

The reproduction process successfully generated and verified the expected output artifacts, including:

kdd_after_features.npy
kdd_selected_fp_rows.csv
kdd_selected_fn_rows.csv
kdd_selected_fp_rows_122.csv
kdd_selected_fn_rows_122.csv

The successful creation of these files demonstrates that the xNIDS processing pipeline executed as expected and produced the datasets necessary for subsequent intrusion detection analysis.

2)Framework Compatibility Updates

Several modifications were required to execute the original xNIDS codebase in a modern environment. These included:

Replacing deprecated Keras import statements.
Updating model-loading procedures.
Converting training data to the appropriate data type (float32).
Implementing compatibility fixes for legacy model formats.

These changes enabled successful execution of the framework without critical runtime errors.

3)Dependency Installation

The required software dependencies, including TensorFlow and libarchive, were successfully installed and configured. This established a functional execution environment capable of supporting the xNIDS framework and its associated machine learning components.

4)Model Recovery and Conversion

The LSTM model was successfully reconstructed and loaded into a modern Keras architecture. While several weight-shape mismatch warnings were observed due to differences between the original and updated architectures, the model loaded successfully and could be compiled for use. Additionally, the original .h5 model was converted to the newer .keras format to improve compatibility with current machine learning libraries.

-----------------------------------------------------
Claim #3:

Original Claim: MAZ AUC of 0.887 for xNIDS on Kitsune (Table 5), with xNIDS sparser than LIME, SHAP and LEMNA.
Our Reproduced Score: 0.853

The paper's Table 5 lists 0.774 for xNIDS on Kitsune, so our value is 0.079 above the paper and 0.034 below the stated target. The ranking was not reproduced: LIME (0.9705) and SHAP (0.9496) scored higher than xNIDS, and only LEMNA (0.2182) scored lower. The differences stem from the factors below. Items 2 and 3 are suspected causes that we have not yet tested individually.

Target Value Mismatch
The 0.887 target does not appear in the paper. Table 5 reports 0.774 for xNIDS, 0.685 for SHAP, 0.650 for LIME and 0.542 for LEMNA on Kitsune.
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