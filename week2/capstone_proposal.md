# Capstone Proposal: Classifying Breast Tumours (Classification track)

**Question:** How well can we tell malignant from benign tumours using measurements of cell nuclei? This is an educational project, not a diagnostic tool.

**Data:** Breast Cancer Wisconsin (Diagnostic), UCI repository, also available in scikit-learn. 569 rows, 30 numeric features, 212 malignant and 357 benign, no missing values. No names or identifying details.

**Success measure:** high recall for malignant tumours while keeping precision reasonable; also F1 and ROC-AUC.

**Method:** stratified split with a held-out test set, scaling inside a pipeline, 5-fold cross-validation.

**Baseline so far:** majority class gets 0.626 accuracy and 0 recall. Logistic regression gets cross-validation accuracy 0.974, recall 0.953, F1 0.964.

**Plan:** (1) tune logistic regression and SVM, (2) adjust the decision threshold using validation data, (3) try a small neural network (MLP), (4) error analysis and report.

**Limitations:** small, old dataset from one source.
