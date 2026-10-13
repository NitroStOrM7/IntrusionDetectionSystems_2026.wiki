These could be subject to change as we have yet to confirm either these are possible for us to recreate or not.

Claim #1: We are reproducing xNIDS's Area-Under-Curve fidelity score of 0.316 on the Average Descriptive Accuracy test, run against the Kitsune autoencoder-based intrusion detector on the Kitsune dataset (Table 3), using whichever capture and train/test split the paper's own released code uses.

Claim #2: We are reproducing xNIDS’s explanation fidelity scores on the NSL-KDD dataset, targeting an AUC-ADA score of 0.842 on the Autoencoder model and 0.815 on the RNN model (Table 4).

Claim #3: We are reproducing xNIDS’s explanation sparsity metric, targeting a Most Absolute Zero (MAZ) AUC score of 0.887 for Kitsune (Table 5) and verifying that xNIDS outperforms standard baselines (LIME, SHAP, LEMNA) in identifying minimal feature subsets.

Claim #4: We are reproducing the error troubleshooting evaluation (Section 6, Table 7), verifying that xNIDS identifies feature attribution anomalies in false-positive network traffic with over 90% classification accuracy across Kitsune and NSL-KDD models.

Claim #5: We are reproducing the active defense rule generation evaluation (Section 7, Table 8), confirming that xNIDS translates explanations into iptables and OpenFlow rules with an average synthesis latency of under 1.5 seconds per attack flow.

Claim #6: We are reproducing the rule enforcement success rate reported in Table 10, verifying that generated active defense rules successfully block ongoing attack traffic with 0% packet loss on legitimate concurrent flows in a simulated middlebox environment (pfSense / Squid).