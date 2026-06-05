# Rock vs Mine Prediction using Machine Learning

This project uses a Logistic Regression model to classify sonar signals as either a Rock (R) or a Mine (M).

## Overview
The model is trained on the Sonar Dataset, which contains sonar signal readings reflected from underwater objects. The goal is to predict whether the object is a rock or a mine.

## Technologies Used
- Python
- NumPy
- Pandas
- Scikit-learn
- Google Colab

## Dataset
- 208 samples
- 60 numerical features
- Target classes:
  - R = Rock
  - M = Mine

## Steps Performed
1. Data Collection and Loading
2. Data Preprocessing
3. Train-Test Split
4. Model Training using Logistic Regression
5. Model Evaluation
6. Prediction on New Data

## Results
The Logistic Regression model successfully classifies sonar signals into Rock or Mine categories with good accuracy.

## Project Structure
```
rock-vs-mine-prediction/
│
├── Rock_vs_Mine_Prediction.ipynb
├── README.md
└── sonar_data.csv
```

## How to Run
1. Clone the repository.
2. Install the required libraries:
   ```
   pip install numpy pandas scikit-learn
   ```
3. Open the notebook in Google Colab or Jupyter Notebook.
4. Run all cells.

## Future Improvements
- Try different machine learning algorithms.
- Perform hyperparameter tuning.
- Build a web application for predictions.

## Author
Vipasha
