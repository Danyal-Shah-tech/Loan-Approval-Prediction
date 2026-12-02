# Predicting historical loan approval decisions

Compare four classifiers on a tabular dataset of 4,269 loan applications. [Open the notebook](Loan%20Approval%20Predictive%20Modeling/Loan_Approval_Models_Comparison.ipynb) · [Dataset source](https://www.kaggle.com/datasets/pravinmaurya69/loan-approval-prediction-dataset)

## Approach and saved results

The notebook explores applicant and loan attributes, prepares features and compares predictions against recorded approval labels. These percentages are rounded from the saved notebook outputs.

| Model | Training accuracy | Test accuracy |
|---|---:|---:|
| Logistic regression | 92.00% | 91.26% |
| Random forest | 100.00% | 98.05% |
| Gaussian naïve Bayes | 93.54% | 92.58% |
| Support vector classifier | 93.07% | 91.80% |

The random forest has the largest training accuracy and the highest reported test accuracy. Accuracy alone leaves open how often each class is missed or how well estimated probabilities match observed frequencies. The target is the historical approval decision. Repayment, fairness and lending outcomes require separate evidence.

## Run the analysis

Open the linked notebook in Google Colab. Upload `loan_approval_dataset.csv` from the same repository folder to `/content/`, then run the cells from the top. For local Jupyter, change the CSV path to the downloaded file. The notebook uses pandas, NumPy, SciPy, matplotlib, seaborn and scikit-learn.

## Next experiment

Repeat the comparison with one fixed stratified split, a majority-class baseline, per-class recall and a calibration plot. Keep fitted transformations within the training partition. The project folder also contains the presentation and proposal.

Dataset attribution and reuse terms are available from the linked dataset publisher.
