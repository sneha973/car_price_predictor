🚗 Car Price Prediction using SVR
This project predicts car prices using Support Vector Regression (SVR) with a dataset of car specifications and prices.

📁 Dataset
The dataset (car.zip) contains various attributes of cars, including:

Car name

Fuel type

Aspiration

Number of doors

Car body

Drive wheel type

Engine location and type

Number of cylinders

Fuel system

Other numerical features like horsepower, curb weight, and engine size

Target: price

🧪 Workflow
1. Data Preprocessing
Encoding: Label encoding for categorical variables using LabelEncoder.

Splitting: Dataset split into training and testing sets (80/20).

Scaling: Standardization of input features and target variable using StandardScaler.

2. Modeling
Algorithm: Support Vector Regression (with RBF kernel)

Training on scaled training data.

3. Evaluation
R² Score: Used to evaluate model accuracy.

Visualization: Scatter plot of Actual vs Predicted prices.

📊 Results
R² Score: Measures how well the predicted prices approximate the real car prices.

Visualization clearly shows model performance with a line representing perfect prediction.