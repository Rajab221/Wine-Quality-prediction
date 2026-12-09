# Wine Quality Prediction Using Machine Learning

## Project Overview

This project develops a machine-learning classification system that
predicts whether a wine sample belongs to the **higher-quality** or
**lower-quality** category using its physicochemical laboratory
measurements.

The system is intended as an educational prototype and a
decision-support aid for an initial assessment. It does not replace
professional sensory evaluation or laboratory quality and safety checks.

## Practical AI Problem

Wine quality assessment can involve expert evaluation and may be
time-consuming or subjective. This project explores whether a
machine-learning model can learn patterns between measurable chemical
properties and recorded quality scores, then use those patterns to
classify previously unseen samples.

### Objective

Build and evaluate a classification model that:

-   Takes physicochemical measurements as input.
-   Predicts a wine quality category.
-   Reports measurable performance on unseen test data.
-   Provides reproducible results and documents model limitations.

## Intended Users

-   Wine quality analysts and quality-control teams.
-   Wine producers interested in exploratory data analysis.
-   Students and learners studying machine learning and predictive
    analytics.

## Dataset and Data Source

**Dataset:** Wine Quality (red and white Vinho Verde wine samples)\
**Provider:** UCI Machine Learning Repository\
**Dataset URL:** https://archive.ics.uci.edu/dataset/186/wine+quality

The dataset includes measurements such as:

-   Fixed acidity and volatile acidity
-   Citric acid
-   Residual sugar
-   Chlorides
-   Free and total sulfur dioxide
-   Density
-   pH
-   Sulphates
-   Alcohol

The original quality score is used to create the classification target.

## Target Definition

For this project, convert the original quality score into two categories
using this predefined rule:

-   **Higher quality:** quality score is 6 or above.
-   **Lower quality:** quality score is below 6.

This threshold is a project convention for binary classification, not an
official industry standard. Keep the threshold fixed when comparing
models and reporting results.

## Proposed Workflow

1.  Load the Wine Quality dataset.
2.  Inspect the data types, class distribution, missing values, and
    duplicate rows.
3.  Clean the data and define the binary target.
4.  Separate predictor features (`X`) from the target (`y`).
5.  Split the data into training and testing sets, using an 80:20 split
    and stratification.
6.  Fit preprocessing steps using the training data only. Standardize
    numerical features when required by the selected algorithm.
7.  Train a baseline classifier, such as Logistic Regression.
8.  Optionally compare it with a model such as Random Forest.
9.  Evaluate the final model on the held-out test set.
10. Record the experiment settings, results, and limitations.

## Success Criteria

The prototype will be considered successful if it:

  -----------------------------------------------------------------------
  Measure                                                 Proposed target
  ------------------------------ ----------------------------------------
  Test accuracy                                              At least 85%

  Precision                                                  At least 80%

  Recall                                                     At least 80%

  F1-score                                                   At least 80%

  Prediction time                          Less than 2 seconds per sample

  Generalization                    Performs better than a majority-class
                                             baseline on unseen test data

  Reproducibility                    Uses documented preprocessing, split
                                                settings, and random seed
  -----------------------------------------------------------------------

**Important:** These are proposed project targets, not measured results
or guaranteed performance. Actual values must be calculated after
training and testing. Report precision, recall, and F1-score for each
class where possible, especially if the classes are imbalanced.

## Evaluation Approach

Evaluate the model using a held-out test set that was not used for
training or model selection. Report:

-   **Accuracy:** proportion of all test predictions that are correct.
-   **Precision:** proportion of positive predictions that are correct.
-   **Recall:** proportion of actual positive cases correctly
    identified.
-   **F1-score:** harmonic mean of precision and recall.
-   **Confusion matrix:** breakdown of correct and incorrect predictions
    by class.
-   **ROC-AUC:** optional, when the model provides probability scores.

Use stratified cross-validation on the training data for model
selection. Compare the final model with a majority-class baseline.
Record the random seed, target threshold, split ratio, preprocessing
steps, and model parameters so the experiment can be reproduced.

## Constraints and Limitations

-   The dataset may not represent every wine variety, region, producer,
    or vintage.
-   Recorded quality scores may include subjective variation.
-   Class imbalance can affect accuracy; therefore, class-wise metrics
    are important.
-   The model learns associations in the dataset and does not establish
    that a chemical property causes a particular quality rating.
-   Predictions may be unreliable for samples outside the training
    data's feature ranges or distribution.
-   Do not use the model as the sole basis for purchasing, pricing,
    regulatory, production, or food-safety decisions.

## Expected Output

For a supplied wine sample, the trained model returns:

-   A predicted category: **Higher quality** or **Lower quality**.
-   Estimated class probabilities, if supported by the model.

The output is an initial data-driven indication, not a definitive
judgement of wine quality.

## Suggested Repository Structure

``` text
wine-quality-prediction/
├── data/
│   └── README.md              # Dataset instructions; do not commit restricted data
├── notebooks/
│   └── wine_quality_analysis.ipynb
├── models/                    # Saved model files, if generated
├── README.md
└── requirements.txt
```

Adjust this structure to match the files in your actual repository. Do
not list files that are not included.

## Technologies

The project can be implemented using:

-   Python
-   Pandas and NumPy for data handling
-   Matplotlib and Seaborn for visualization
-   Scikit-learn for preprocessing, classification, and evaluation
-   Jupyter Notebook or Google Colab for development

## Running the Project

1.  Download the dataset from the UCI link above.

2.  Open the notebook in Jupyter or Google Colab.

3.  Install the required Python packages, if they are not already
    available:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```

4.  Update the dataset file path in the notebook, if necessary.

5.  Run the notebook cells in order to preprocess the data, train the
    model, and evaluate its performance.

## Reference

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009).
*Modeling wine preferences by data mining from physicochemical
properties*. Decision Support Systems, 47(4), 547--553.

Dataset: https://archive.ics.uci.edu/dataset/186/wine+quality
