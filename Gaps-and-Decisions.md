Track ambiguities in the original paper and the practical choices we made to resolve them.

Claim #1:

Missing Dataset Splits: "The original paper does not explicitly state the train/test split ratio or specific capture indices used for the Kitsune dataset evaluation. Decision: We are using the default capture sequence provided in the repository's data preprocessing scripts."

Environment Dependency Mismatch: "Original code relies on legacy library versions. Decision: We locked dependencies to Python 3.8 and specific PyTorch/scikit-learn versions to avoid breaking changes during model evaluation."

----------------------------------------------------------------------------------
Claim #2:

----------------------------------------------------------------------------------
Claim #3: