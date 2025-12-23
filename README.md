📚 Study Hours vs Exam Score PredictionThis project implements a Simple Linear Regression model to predict a student's exam score based on the number of hours they studied. It covers the entire machine learning workflow, from exploratory data analysis to model evaluation.
🚀 Project OverviewThe goal of this project is to demonstrate the fundamental concepts of machine learning, including:
Data Visualization: Understanding the correlation between study habits and academic performance.
Preprocessing: Scaling features for better model stability.
Modeling: Building a linear relationship using Scikit-Learn.
Evaluation: Measuring accuracy using statistical metrics.
🛠️ Tech Stack
Language: Python
Libraries:
Pandas: Data manipulation
Matplotlib & Seaborn: Visualization
Scikit-Learn: Machine learning algorithms
NumPy: Mathematical computations
📊 Methodology
1. Data Preparation: The dataset consists of two columns: Study Hours and Exam Score.The data was split into Training (80%) and Testing (20%) sets to ensure the model generalizes well.
2. Feature Scaling: Applied StandardScaler to normalize the input features. This ensures that the scale of "hours" does not negatively impact the training process.
3. Training the Model: The model learns the linear equation: $y = mx + b$.Coefficient ($m$): ~16.17 (Each additional hour of study increases the score by approx. 16 points).Intercept ($b$): ~76.90.
📈 Results & Evaluation
The model performed exceptionally well on the test data:R² Score: 0.919 (The model explains 91.9% of the variance in scores).Mean Absolute Error (MAE): 4.05.Mean Squared Error (MSE): 29.45.
