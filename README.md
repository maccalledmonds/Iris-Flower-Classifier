# Iris Flower Classifier

A comprehensive machine learning project that classifies iris flowers into three species (setosa, versicolor, and virginica) based on their sepal and petal measurements.

## Overview

This project demonstrates a complete machine learning pipeline for flower classification, including data exploration, visualization, model training, evaluation, and prediction. The project uses the well-known Iris dataset and compares multiple classification algorithms to find the best performing model.

## Features

- **Data Exploration**: Comprehensive analysis of the Iris dataset with statistical summaries
- **Data Visualization**: Multiple plots including scatter plots, box plots, and correlation heatmaps
- **Model Comparison**: Evaluation of three different algorithms:
  - Logistic Regression
  - Support Vector Machine (SVM)
  - Random Forest Classifier
- **Cross-Validation**: 5-fold cross-validation for robust model evaluation
- **Interactive Prediction**: Function to make predictions on new iris measurements
- **Detailed Evaluation**: Classification reports, confusion matrices, and feature importance analysis

## Dataset

The project uses the classic Iris dataset which contains:
- **150 samples** of iris flowers
- **4 features**: sepal length, sepal width, petal length, petal width (all in centimeters)
- **3 classes**: setosa, versicolor, virginica (50 samples each)

## Requirements

Install the required dependencies using:

```bash
pip install -r requirements.txt
```

### Dependencies

- `numpy>=1.21.0` - Numerical computing
- `pandas>=1.3.0` - Data manipulation and analysis
- `matplotlib>=3.4.0` - Plotting and visualization
- `seaborn>=0.11.0` - Statistical data visualization
- `scikit-learn>=1.0.0` - Machine learning algorithms
- `jupyter>=1.0.0` - Jupyter notebook environment
- `plotly>=5.0.0` - Interactive plotting

## Usage

### Running the Complete Pipeline

1. Open the Jupyter notebook:
   ```bash
   jupyter notebook iris_classifier_day1.ipynb
   ```

2. Run all cells to execute the complete machine learning pipeline:
   - Data loading and exploration
   - Data visualization
   - Model training and evaluation
   - Model comparison
   - Detailed evaluation of the best model

### Making Predictions

The notebook includes a function to make predictions on new iris measurements. You can use it by calling:

```python
make_prediction(best_model, feature_names)
```

Then enter the measurements when prompted:
- Sepal length (cm)
- Sepal width (cm) 
- Petal length (cm)
- Petal width (cm)

## Key Functions That I Made

- `load_and_explore_data()`: Loads the Iris dataset and provides initial exploration
- `visualize_data(df)`: Creates comprehensive visualizations of the dataset
- `train_and_evaluate_models(X, y)`: Trains multiple models and evaluates their performance
- `compare_models(results)`: Compares model performance and selects the best one
- `detailed_evaluation()`: Provides detailed evaluation including confusion matrix and feature importance
- `make_prediction()`: Interactive function to predict species for new measurements

## Results/Findings

The project typically achieves high accuracy (often 95%+) on the Iris dataset, with Logisitc Regression performing best overall due to its ability to capture non-linear relationships in the data.

## Learning Objectives

This project helped me learn about:
- Data preprocessing and exploration
- Feature visualization and correlation analysis
- Multiple machine learning algorithm implementation
- Model evaluation and comparison techniques
- Cross-validation for robust performance estimation
- Classification metrics and confusion matrices
- Feature importance analysis
- Interactive prediction systems

## License

This project is open source and available under the MIT License.
