**\# Air Quality Index (AQI) Prediction**



**\## Overview**

This project uses machine learning to predict the Air Quality Index (AQI) based on air pollutant concentrations in Indian cities.



Two regression algorithms are implemented and compared:

\- Linear Regression

\- Decision Tree Regressor



**\## Dataset**

The project uses the Air Quality Data in India dataset from Kaggle.



\*\*Dataset:\*\* \[Air Quality Data in India – Kaggle](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india)



The dataset file used is `city\_day.csv`.



\*\*Note:\*\* The dataset is not included in this repository. Download it separately and place it inside the `data` folder.



**\## Technologies Used**

\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook



**\## Project Workflow**

1\. Load and explore the air quality dataset.

2\. Select relevant pollutant features and AQI as the target.

3\. Split the data into training and testing sets.

4\. Handle missing values using training-set means.

5\. Train Linear Regression and Decision Tree models.

6\. Evaluate model performance using R² score and RMSE.

7\. Visualize and compare model performance.



**\## Features Used**

\- PM2.5

\- PM10

\- NO2

\- CO

\- SO2

\- O3



\*\*Target Variable:\*\* AQI



**\## Model Performance**

\------------------------------------------------------

| Model                       | Testing R² | RMSE    |

\------------------------------------------------------

| Linear Regression           | 0.8050     | 54.2237 |

| Decision Tree Regressor     | 0.7741     | 58.3582 |

\------------------------------------------------------

Based on these results, Linear Regression performed better on the test dataset.



****\## Future Improvements**
\- Experiment with additional machine learning algorithms.

\- Perform hyperparameter tuning.

\- Improve feature selection and preprocessing.

\- Explore time-series forecasting techniques.



