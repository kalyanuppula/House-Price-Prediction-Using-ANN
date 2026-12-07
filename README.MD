
# 🏠 ANN House Price Prediction

## 📌 Project Overview

This project uses an Artificial Neural Network (ANN) to predict median house prices using the California Housing Dataset.

It is an end-to-end Deep Learning Regression project that covers data preprocessing, exploratory data analysis, feature scaling, ANN model building, training, prediction, and evaluation.

## 🎯 Project Objective

The objective is to build an ANN regression model that predicts median house values based on housing-related features such as median income, house age, average rooms, population, and geographical location.

## 📂 Dataset

**California Housing Dataset**

Dataset Source: [Kaggle - California Housing Prices](https://www.kaggle.com/datasets/camnugent/california-housing-prices)

Alternatively, the dataset can be loaded directly using Scikit-Learn:

```python
from sklearn.datasets import fetch_california_housing

housing = fetch_california_housing(as_frame=True)
df = housing.frame
```

### Features

| Feature | Description |
|---|---|
| MedInc | Median Income |
| HouseAge | House Age |
| AveRooms | Average Rooms |
| AveBedrms | Average Bedrooms |
| Population | Population |
| AveOccup | Average Occupancy |
| Latitude | Latitude |
| Longitude | Longitude |

### Target Variable

- `MedHouseVal` – Median House Value

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- TensorFlow
- Keras

## 📊 Project Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning and Preprocessing
4. Feature and Target Separation
5. Train-Test Split (80:20)
6. Feature Scaling using StandardScaler
7. ANN Model Building
8. Model Compilation
9. Model Training
10. House Price Prediction
11. Model Evaluation
12. Data Visualization

## 🧠 ANN Architecture

The ANN regression model consists of the following layers:

```text
Input Layer (8 Features)
        |
Dense Layer (64 Neurons, ReLU)
        |
Dense Layer (32 Neurons, ReLU)
        |
Dense Layer (16 Neurons, ReLU)
        |
Output Layer (1 Neuron, Linear Activation)
```

### Model Configuration

- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Evaluation Metric: Mean Absolute Error (MAE)
- Epochs: 100
- Batch Size: 32

## 📈 Model Evaluation Metrics

The model is evaluated using the following regression metrics:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **MSE (Mean Squared Error):** Measures the average squared difference between actual and predicted values.
- **RMSE (Root Mean Squared Error):** Measures prediction error in the same unit as the target.
- **R² Score:** Measures how well the model explains the variation in the target variable.

## 📉 Visualizations

The project includes the following visualizations:

- Correlation Heatmap
- Training and Validation Loss Curve
- Actual vs Predicted Values Plot
- Residual Plot

## 📁 Project Structure

```text
ANN-House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
├── README.md
├── requirements.txt
│
├── images/
│   ├── correlation_heatmap.png
│   ├── loss_curve.png
│   ├── actual_vs_predicted.png
│   └── residual_plot.png
│
└── saved_model/
```

## 🚀 Learning Outcomes

- Understanding ANN Regression
- Understanding Regression vs Classification
- Data Preprocessing and Feature Scaling
- Building Neural Networks using TensorFlow/Keras
- Understanding ReLU and Linear Activation Functions
- Understanding MSE and MAE Loss
- Model Training and Prediction
- Regression Model Evaluation
- Overfitting Prevention using EarlyStopping

## 🔮 Future Improvements

- Hyperparameter Tuning
- Dropout Regularization
- Batch Normalization
- Cross-Validation
- Model Deployment using FastAPI
- Interactive Web Application using Streamlit

## 👨‍💻 Author

**Uppula Kalyan**

GitHub: [kalyanuppula](https://github.com/kalyanuppula)

---

⭐ If you find this project useful, feel free to star the repository.
