# Heart Disease Prediction

A complete machine learning project for predicting the presence of heart disease from clinical patient data. The repository includes a reproducible training pipeline, model comparison and tuning, saved model artifacts, exploratory visualizations, and an interactive Streamlit interface.

> [!IMPORTANT]
> This project is for learning and demonstration only. It is not a medical diagnosis tool and must not replace advice from a qualified healthcare professional.

## Overview

The system learns a binary classification task:

- `0` - no heart disease detected
- `1` - heart disease detected

The training pipeline loads `heart.csv`, splits the data into training and test sets, compares three classifiers, evaluates the candidates, identifies the selected Random Forest model, and saves it to `best_model.joblib`. The Streamlit app loads that artifact and creates predictions from an interactive form.

## Features

- End-to-end training pipeline
- 80/20 stratified train-test split
- Logistic Regression, Random Forest, and KNN models
- Hyperparameter tuning
- Classification metrics and confusion matrices
- Random Forest feature-importance visualization
- Serialized model and feature metadata
- Interactive browser-based prediction interface

## Dataset

The project uses the Heart Disease dataset available on [Kaggle](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset). It contains 1,025 records and 14 columns, with the `target` column as the class label.

| Feature | Description |
|---|---|
| `age` | Age in years |
| `sex` | Sex (`0` = female, `1` = male) |
| `cp` | Chest pain type |
| `trestbps` | Resting blood pressure |
| `chol` | Serum cholesterol |
| `fbs` | Fasting blood sugar above 120 mg/dl |
| `restecg` | Resting ECG result |
| `thalach` | Maximum heart rate achieved |
| `exang` | Exercise-induced angina |
| `oldpeak` | ST depression induced by exercise |
| `slope` | Slope of the peak exercise ST segment |
| `ca` | Number of major vessels |
| `thal` | Thalassemia category |
| `target` | Heart disease label |

## Project Structure

```text
Heart Disease Prediction/
├── src/
│   ├── data_ingestion.py        # CSV loading
│   ├── data_preprocessing.py    # Feature/target split and train-test split
│   ├── eda.py                   # Exploratory data analysis
│   ├── hyperparameter.py        # Model tuning
│   ├── model_training.py        # Training helpers
│   ├── model_evaluation.py      # Metrics and evaluation
│   ├── feature_importance.py    # Feature-importance plot
│   ├── model_saving.py          # Artifact serialization
│   └── pipeline.py              # Full training workflow
├── heart.csv                    # Dataset
├── main.py                      # Streamlit application
├── best_model.joblib            # Saved model package
├── requirements.txt             # Python dependencies
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.9 or newer
- `pip`

### Installation

Clone the repository and enter the project folder:

```bash
git clone <your-repository-url>
cd "Heart Disease Prediction"
```

Create and activate a virtual environment.

**Windows:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install streamlit
```

## Train the Models

Run the complete pipeline from the project root:

```bash
python -m src.pipeline
```

The pipeline prints the data shape and model metrics to the terminal. It also generates exploratory plots and updates `best_model.joblib`.

## Launch the App

Start the Streamlit interface:

```bash
streamlit run main.py
```

Open the local URL displayed in the terminal, enter the patient measurements, and select **Predict**.

## Model Workflow

```text
heart.csv
    |
    v
Data loading
    |
    v
80% training / 20% testing
    |
    +--> Logistic Regression
    +--> Random Forest
    +--> K-Nearest Neighbors
    |
    v
Evaluation and hyperparameter tuning
    |
    v
Random Forest artifact saved to best_model.joblib
    |
    v
Streamlit prediction interface
```

## Evaluation Metrics

Model quality can be assessed using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

Use the held-out test set for an unbiased estimate of performance. Running the pipeline again should produce repeatable data splits because the project uses `random_state=42`.

## Notes

- Input ranges and categorical values should be interpreted according to the source dataset and the patient's clinical context.
- Probabilities returned by the app are model estimates, not clinical probabilities or diagnoses.
- Keep `heart.csv` and `best_model.joblib` in the project root when running the provided scripts.
