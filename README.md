# California Housing Price Prediction 🏠

A Machine Learning project that predicts California housing prices using
a **Random Forest Regressor**. The project demonstrates an end-to-end ML
workflow, including data preprocessing, stratified train-test splitting,
model training, model persistence with Joblib, and inference on new
data.

## 🚀 Features

-   Stratified train-test split based on median income
-   Handles missing numerical values using median imputation
-   Standardizes numerical features
-   One-hot encodes categorical features
-   Uses Random Forest Regression for price prediction
-   Saves the trained model using Joblib
-   Saves the preprocessing pipeline using Joblib
-   Reuses the saved model for predictions without retraining
-   Generates predictions in `output.csv`

## 🛠️ Technologies Used

-   Python
-   Pandas
-   NumPy
-   Scikit-learn
-   Matplotlib
-   Joblib

## 📂 Project Structure

``` text
California-Housing-Price-Prediction/
│
├── housing.csv          # Training dataset
├── input.csv            # New data for prediction
├── output.csv           # Generated predictions
├── model.pkl            # Saved Random Forest model
├── pipeline.pkl         # Saved preprocessing pipeline
├── main.py              # Main Python program
└── README.md            # Project documentation
```

## ⚙️ Installation

Clone the repository:

``` bash
git clone <your-repository-url>
cd California-Housing-Price-Prediction
```

Install the required libraries:

``` bash
pip install pandas numpy scikit-learn matplotlib joblib
```

## ▶️ How to Run

Run the Python program:

``` bash
python main.py
```

### First Run

If `model.pkl` does not exist, the program:

1.  Loads `housing.csv`
2.  Creates income categories for stratified sampling
3.  Splits the dataset into training and testing sets
4.  Separates features and target values
5.  Preprocesses numerical and categorical features
6.  Trains a Random Forest Regressor
7.  Saves the model as `model.pkl`
8.  Saves the preprocessing pipeline as `pipeline.pkl`

### Later Runs

If the saved model already exists, the program:

1.  Loads `model.pkl`
2.  Loads `pipeline.pkl`
3.  Reads `input.csv`
4.  Applies the saved preprocessing pipeline
5.  Predicts house values
6.  Saves the results to `output.csv`

This avoids retraining the model every time.

## 🔄 Workflow

``` text
                 housing.csv
                      │
                      ▼
             Data Preprocessing
                      │
                      ▼
          Stratified Train/Test Split
                      │
                      ▼
             Feature Preparation
                      │
                      ▼
          Random Forest Regressor
                      │
                      ▼
               Trained Model
                 /         \
                /           \
        model.pkl       pipeline.pkl
                             │
                             ▼
                       input.csv
                             │
                             ▼
                       Prediction
                             │
                             ▼
                        output.csv
```

## 🎯 Target Variable

The model predicts:

``` text
median_house_value
```

The input features include geographical information, housing statistics,
population information, median income, and ocean proximity.

## 💾 Model Persistence

The project uses **Joblib** to save and load the trained model and
preprocessing pipeline:

``` python
joblib.dump(model, "model.pkl")
joblib.dump(pipeline, "pipeline.pkl")
```

This makes the project faster and more reusable because the model does
not need to be trained every time.

## 📌 Future Improvements

-   Evaluate the model using RMSE and MAE
-   Compare Random Forest with other regression models
-   Perform hyperparameter tuning
-   Add visualizations for predictions
-   Build a web interface using Flask
-   Deploy the model as an API

## 👨‍💻 Author

**Akshat Jain**

Integrated MCA --- Data Science
