# hearing_test-using-logistic-regression
A logistic regression model that predicts whether a patient passes or gets referred from a hearing test, using age and physical score as inputs.


What This Does
Takes patient data (age + physical score) and learns to classify hearing test outcomes. After training, the model hits 93% accuracy on unseen data — solid enough to be useful, simple enough to be understood.

Dataset
hearing_test.csv with three columns:
age
physical_score

test_result → 0 (Pass) or 1 (Refer)

How It Works
EDA first —> boxplots, scatterplots, a pairplot, correlation heatmap, and a 3D visualization to understand how age and physical score relate to outcomes before touching a model.
Preprocessing —> standard 90/10 train-test split, features scaled with StandardScaler.
Model —> plain logistic regression. Nothing fancy, but it works well here because the two classes separate reasonably cleanly in feature space.
Evaluation —> confusion matrix, classification report, ROC curve, and precision-recall curve. Not just accuracy.

Results
PrecisionRecallF1Pass (0)0.920.890.91Refer (1)0.930.950.94
Overall accuracy: 93% on 500 test samples.

Stack
Python · pandas · scikit-learn · matplotlib · seaborn
