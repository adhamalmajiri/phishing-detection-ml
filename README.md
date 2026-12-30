# Phishing email detection with machine learning and NLP

A Year 2 group project at LJMU. We set out to answer a simple question: can machine learning catch phishing emails better than hand-written rules, and where does it fall down?

## Approach

- **Data:** the CEAS_08 dataset of **39,154 emails**.
- **Features:** text turned into numbers with TF-IDF.
- **Models:** Logistic Regression, Naive Bayes, Linear SVM and Random Forest.
- **Baseline:** a rule-based detector built from common phishing signs, so we had something honest to beat.
- **Evaluation:** accuracy, precision, recall and F1, confusion matrices, ROC/AUC, cross-validation, threshold tuning, feature importance and error analysis.

## Results

| Approach | Outcome |
| --- | --- |
| Logistic Regression and Linear SVM | Best performers, over 99% accuracy, precision, recall and F1 |
| Naive Bayes and Random Forest | Also far ahead of the baseline |
| Rule-based baseline | 41.7% accuracy |

## The honest part

Near-perfect scores on one dataset don't mean a model is ready for real inboxes. The models learned patterns specific to CEAS_08, and modern phishing is far more varied. The report covers these limits, plus the ethical, legal and data protection side of training on email data.

**Skills:** Python · scikit-learn · TF-IDF · model evaluation · teamwork · research ethics
