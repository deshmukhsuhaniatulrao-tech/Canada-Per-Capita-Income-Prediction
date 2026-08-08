Canada Per Capita Income Prediction

A simple machine learning project that uses Linear Regression to predict Canada's per capita income for the year 2020 using historical data from 1970 to 2016.

🎯 Objective

The goal of this project is to understand how a basic regression model can learn the relationship between year and per capita income, and then use that relationship to make a prediction for a future year.

📊 Dataset

The dataset contains Canada's per capita income from 1970 to 2016.

Column	Description
year	Year of the observation
per_capita_income	Per capita income in US dollars

The original column per capita income (US$) was renamed to per_capita_income for easier use in Python. 

🧠 Approach

The project follows these steps:

Load the CSV dataset using Pandas.
Inspect the data and column names.
Rename the income column.
Visualize the relationship between year and income.
Create a Linear Regression model.
Train the model using year as the input feature and per_capita_income as the target.
Predict the per capita income for 2020.
📈 Visualization

A scatter plot was created using Matplotlib to observe the relationship between year and per capita income.

🤖 Model
Linear Regression from Scikit-learn was used for the prediction.
Input feature: year
Target: per_capita_income

The trained model predicted the following value for 2020:
Predicted Per Capita Income (2020): $41,288.69

🛠️ Tools & Technologies
Python 3.11
Pandas
Matplotlib
Scikit-learn
Jupyter Notebook
Anaconda / Conda
Git & GitHub

📁 Project Structure
Canada-Per-Capita-Income-Prediction/
│
├── canada_income_prediction.ipynb
├── canada_per_capita_income.csv
├── README.md
└── .gitignore


🚀 Running the Project
Clone the repository
git clone https://github.com/deshmukhsuhaniatulrao-tech/Canada-Per-Capita-Income-Prediction.git
cd Canada-Per-Capita-Income-Prediction
Create and activate the Conda environment
conda create -n canada-income python=3.11
conda activate canada-income
Install the required packages
conda install pandas matplotlib scikit-learn jupyter
Launch Jupyter Notebook
jupyter notebook

Open canada_income_prediction.ipynb and run the cells.

📚 What I Learned

This project helped me practice:

Working with CSV data using Pandas
Cleaning and renaming DataFrame columns
Creating basic data visualizations
Understanding features and targets
Training a Linear Regression model
Making predictions with Scikit-learn
Using Conda environments
Managing a project with Git and GitHub
🔮 Possible Improvements

Some things I would like to explore in a future version:

Train/test split
Regression evaluation using R², MAE, and MSE
Plotting the fitted regression line
Trying other regression algorithms
Using additional economic features for prediction

👩‍💻 Author
Suhani Deshmukh
Computer Science & Engineering Student

