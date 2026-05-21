# Instacart Machine Learning Notebooks

This project contains two Google Colab notebooks built from the Instacart machine learning workflow. Both notebooks use the Instacart order-history tables and present the project in a notebook format for experimentation, analysis, and reporting.

## Dataset

Both notebooks use the Instacart CSV tables:
- `aisles`
- `departments`
- `orders`
- `products`
- `order_products_prior`
- `order_products_train`

The notebooks work with user-based samples of the dataset to keep the workflow practical in Google Colab.

## Notebook 1: `instacart_ml_project_colab.ipynb`

This notebook combines the broader machine learning project into one workflow with two tasks:
- classification: predict whether a user will reorder a product
- regression: predict basket size

### Main workflow

The notebook covers:
- loading the Instacart tables with defined dtypes
- data cleaning and missing-value checks
- exploratory data analysis
- feature engineering for classification and regression
- model training and comparison
- feature importance for the selected models
- saving experiment artifacts

### Models compared

For classification, the notebook compares:
- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier
- XGBoost Classifier
- LightGBM Classifier

For regression, the notebook compares:
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor
- LightGBM Regressor

### Best model selection

- The best classification model is selected by the highest validation F1-score.
- The best regression model is selected by the lowest validation RMSE.

### Key visible results

From the notebook output shown in the current file:
- Best classification model: `xgboost_classifier`
- Classification metrics: F1-score `0.4243`, ROC AUC `0.8222`, average precision `0.3989`
- Best regression model: `gradient_boosting_regressor`
- Regression metrics: MAE `4.0172`, RMSE `5.5084`, R² `0.4971`

## Notebook 2: `instacart_grocery_recommendation_classification.ipynb`

This notebook focuses on grocery recommendation as a classification problem. It predicts the probability that a previously purchased product will be reordered and then ranks products for each user.

### Main workflow

The notebook covers:
- loading and cleaning the Instacart tables
- quick exploratory analysis
- feature engineering for user-product reorder prediction
- training multiple classification models
- selecting the best classifier
- generating ranked recommendations
- displaying feature importance for the selected model
- saving recommendation artifacts

### Models compared

The notebook compares:
- Logistic Regression
- Random Forest Classifier
- Gradient Boosting Classifier
- XGBoost Classifier
- LightGBM Classifier

### Best model selection

- The best recommendation model is selected by the highest validation F1-score.

### Key visible results

From the notebook output shown in the current file:
- Best model: `lightgbm_classifier`
- Metrics: accuracy `0.8692`, precision `0.3655`, recall `0.5020`, F1-score `0.4230`, ROC AUC `0.8269`, average precision `0.3959`
- The feature importance method shown for the selected model is `native_feature_importance`

## How to Run the Notebooks

1. Open the notebook in Google Colab.
2. Mount Google Drive when prompted in the notebook.
3. Place the Instacart CSV files in the folder referenced by the notebook `DATA_DIR`.
4. Run the notebook cells from top to bottom.
5. Review the saved outputs in the configured `OUTPUT_DIR`.

## Notes

- The notebooks save metrics, configuration, feature lists, model comparison tables, trained models, and related outputs.
- The exact EDA observations are shown as notebook plots and tables; they are not summarized numerically in a separate final report cell.
