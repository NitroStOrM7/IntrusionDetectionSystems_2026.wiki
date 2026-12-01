Claim #1: We are reproducing xNIDS's Area-Under-Curve fidelity score of 0.316 on the Average Descriptive Accuracy test, run against the Kitsune autoencoder-based intrusion detector on the Kitsune dataset (Table 3), using whichever capture and train/test split the paper's own released code uses.

Claim #2: We establish environment and model-compatibility readiness for xNIDS on NSL-KDD in Google Colab (Python 3.13, TensorFlow 2.21.0, Keras 3.13.2) by patching Scripts/kdd.py, verifying the shipped Data and Models files, and saving/reloading a Keras 3 sequential (1, 122) LSTM model (lstm_model.keras) with mismatched LSTM weights skipped (skip_mismatch=True), without yet computing NSL-KDD AUC-ADA fidelity scores.

Claim #3: We are reproducing xNIDS’s explanation sparsity metric, targeting a Most Absolute Zero (MAZ) AUC score of 0.774 for Kitsune (Table 5) and verifying that xNIDS outperforms standard baselines (LIME, SHAP, LEMNA) in identifying minimal feature subsets.
