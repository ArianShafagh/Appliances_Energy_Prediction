# 🏠 Appliances Energy Prediction

### A Machine Learning Approach to Predicting Household Appliance Energy Consumption

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Domain-Machine%20Learning-orange)
![Regression](https://img.shields.io/badge/Task-Regression-green)
![Dataset](https://img.shields.io/badge/Dataset-UCI%20Repository-yellow)

---

## 📌 1. Project Overview

Energy consumption is an important aspect of modern households. Understanding how and when electrical appliances consume energy can help improve energy efficiency, reduce electricity costs, and support the development of intelligent energy-management systems.

**Appliances Energy Prediction** is a machine learning project focused on analyzing household energy consumption and investigating the possibility of predicting appliance electricity usage based on environmental conditions, weather information, and time-related measurements.

The project uses historical sensor measurements collected from a residential building. By analyzing relationships between indoor temperature, humidity, outdoor weather conditions, and appliance energy consumption, machine learning models can learn patterns in household energy usage.

The ultimate objective is to develop predictive models capable of estimating appliance energy consumption from available environmental measurements.

### What does this project actually do?

Imagine being able to estimate how much electricity your household appliances will consume based on the temperature, humidity, weather, and other environmental conditions.

For example:

- Does higher indoor temperature correspond to different appliance consumption patterns?
- Is there a relationship between outdoor weather and household energy usage?
- Can environmental measurements help estimate electricity consumption?
- Which machine learning approach provides the most accurate predictions?

These are some of the questions investigated through this project.

---

## 🎯 2. Project Objectives

The main objectives are:

1. **Exploratory Data Analysis (EDA):** Understand the dataset, identify patterns, investigate distributions, and discover relationships between variables.

2. **Data Preprocessing:** Prepare the dataset for machine learning by handling timestamps, selecting relevant features, and transforming data when necessary.

3. **Feature Analysis:** Investigate how indoor and outdoor environmental conditions relate to appliance energy consumption.

4. **Machine Learning Implementation:** Apply regression techniques to estimate appliance energy consumption.

5. **Model Evaluation:** Evaluate predictive performance using appropriate regression metrics.

6. **Model Comparison:** Compare different approaches to understand their strengths, weaknesses, and predictive capabilities.

7. **Interpretation:** Understand which variables contribute to prediction and what the results reveal about household energy consumption.

---

## 📊 3. Dataset Description

The project is based on the **Appliances Energy Prediction Dataset**, available through the UCI Machine Learning Repository.

The dataset was collected from a low-energy residential building and contains measurements of indoor environmental conditions, outdoor weather conditions, and household energy consumption.

### Dataset Information

| Property | Description |
|---|---|
| Dataset Name | Appliances Energy Prediction |
| Source | UCI Machine Learning Repository |
| Original Author | Luis M. Candanedo |
| Number of Observations | 19,735 |
| Number of Features | 28 |
| Sampling Frequency | Every 10 minutes |
| Collection Period | Approximately 4.5 months |
| Data Type | Multivariate Time Series |
| Machine Learning Task | Supervised Regression |
| Target Variable | Appliances |
| Target Unit | Watt-hours (Wh) |

### How was the dataset collected?

The original dataset combines information from several measurement sources:

- Wireless sensors installed in different areas of a residential building.
- Energy meters measuring appliance and lighting consumption.
- Weather observations obtained from a nearby meteorological station.

Measurements were synchronized and recorded at 10-minute intervals.

This combination makes it possible to investigate relationships between household environmental conditions and electricity consumption.

---

## 🔍 4. Understanding the Dataset Features

The dataset contains 28 columns, each representing a different measurement or variable.

Understanding these variables is essential before applying machine learning algorithms.

### 4.1 Energy Consumption Variables

| Feature | Description | Unit |
|---|---|---|
| Appliances | Energy consumed by household appliances | Wh |
| lights | Energy consumed by lighting fixtures | Wh |

**Appliances** is the target variable that the machine learning models aim to predict.

### 4.2 Indoor Temperature and Humidity

The dataset contains temperature and relative humidity measurements from different rooms and areas.

| Feature | Description |
|---|---|
| T1 | Kitchen temperature |
| RH_1 | Kitchen relative humidity |
| T2 | Living room temperature |
| RH_2 | Living room relative humidity |
| T3 | Laundry room temperature |
| RH_3 | Laundry room relative humidity |
| T4 | Office temperature |
| RH_4 | Office relative humidity |
| T5 | Bathroom temperature |
| RH_5 | Bathroom relative humidity |
| T6 | Temperature outside the building (north side) |
| RH_6 | Relative humidity outside the building (north side) |
| T7 | Ironing room temperature |
| RH_7 | Ironing room relative humidity |
| T8 | Teenager's room temperature |
| RH_8 | Teenager's room relative humidity |
| T9 | Parents' room temperature |
| RH_9 | Parents' room relative humidity |

**Units:**
- Temperature: Celsius (°C)
- Relative Humidity: Percentage (%)

These variables provide information about the environmental conditions inside the building.

### 4.3 Outdoor Weather Variables

| Feature | Description | Unit |
|---|---|---|
| T_out | Outdoor temperature | °C |
| Press_mm_hg | Atmospheric pressure | mm Hg |
| RH_out | Outdoor relative humidity | % |
| Windspeed | Wind speed | m/s |
| Visibility | Atmospheric visibility | km |
| Tdewpoint | Outdoor dew point temperature | °C |

These measurements help investigate whether external weather conditions are associated with household energy consumption.

### 4.4 Additional Variables

| Feature | Description |
|---|---|
| date | Timestamp of each observation |
| rv1 | Random variable included in the original dataset |
| rv2 | Random variable included in the original dataset |

The timestamp can be particularly useful for identifying temporal patterns, such as differences between morning, afternoon, and evening consumption.

---

## 🧠 5. Understanding the Machine Learning Problem

This project addresses a **Supervised Learning Regression Problem**.

But what does that mean?

### Supervised Learning

In supervised learning, a machine learning algorithm learns from historical examples.

Each example contains:
- Input variables (features).
- An associated correct output (target).

The algorithm attempts to learn the relationship between the inputs and the target.

In this project:

**Input (X):**
- Indoor temperatures.
- Indoor humidity.
- Outdoor weather conditions.
- Other available measurements.

**Output (y):**
- Appliance energy consumption (Wh).

### Regression

Regression is a machine learning technique used to predict continuous numerical values.

For example, instead of predicting whether energy consumption is high or low, a regression model estimates an actual numerical value.

Conceptually:

\[
f(X) \rightarrow \hat{y}
\]

Where:

- \(X\) represents the input features.
- \(f\) represents the trained machine learning model.
- \(\hat{y}\) represents the predicted appliance energy consumption.

The predicted value can then be compared with the actual measurement to evaluate model performance.

---

## ⚙️ 6. Project Methodology

The general workflow of an appliance energy prediction project consists of several stages.

### Step 1: Data Loading and Inspection

The dataset is loaded into the Python environment.

Initial inspection helps identify:

- Dataset dimensions.
- Data types.
- Missing values.
- Duplicate observations.
- Statistical distributions.
- Unusual values.

### Step 2: Exploratory Data Analysis (EDA)

Exploratory Data Analysis helps understand the dataset before building predictive models.

Typical investigations include:

- Distribution of appliance energy consumption.
- Temperature and humidity distributions.
- Correlation between numerical variables.
- Relationship between environmental conditions and energy consumption.
- Temporal patterns in appliance usage.

Visualizations such as histograms, scatter plots, and correlation heatmaps can help identify important patterns.

### Step 3: Data Preprocessing

Before training machine learning algorithms, the data must be prepared.

Depending on the selected models and experiments, this may include:

- Processing timestamp information.
- Selecting relevant features.
- Removing irrelevant columns when justified.
- Scaling numerical variables when required.
- Separating input features from the target variable.
- Splitting the dataset into training and testing subsets.

### Step 4: Model Training

The prepared training data is used to teach regression algorithms how to estimate appliance energy consumption.

The objective is to identify relationships between the input measurements and the target variable.

### Step 5: Model Evaluation

After training, the models are evaluated using previously unseen test observations.

This helps determine whether the models have learned meaningful patterns rather than simply memorizing the training data.

### Step 6: Model Comparison

The performance of different models can be compared using regression evaluation metrics.

The best-performing model should be selected based on its performance on appropriate test data, not merely its training accuracy.

---

## 📈 7. Model Evaluation Metrics

Regression problems require evaluation metrics that measure the difference between predicted and actual numerical values.

The following metrics are particularly useful.

### Mean Absolute Error (MAE)

MAE measures the average absolute difference between actual and predicted values.

\[
MAE = \frac{1}{n}\sum_{i=1}^{n}|y_i-\hat{y}_i|
\]

A lower MAE indicates that predictions are, on average, closer to the actual measurements.

### Mean Squared Error (MSE)

MSE calculates the average squared difference between actual and predicted values.

\[
MSE = \frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2
\]

Large prediction errors receive greater penalties because the differences are squared.

### Root Mean Squared Error (RMSE)

RMSE is the square root of MSE.

\[
RMSE = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}
\]

It expresses prediction error in the same unit as the target variable (Wh).

### R-squared (R²)

R² measures how well the model explains the variation in the target variable compared with a baseline that predicts the mean.

\[
R^2 = 1-\frac{\sum_{i=1}^{n}(y_i-\hat{y}_i)^2}{\sum_{i=1}^{n}(y_i-\bar{y})^2}
\]

Interpretation:

- R² = 1: Perfect predictions.
- R² = 0: No improvement over predicting the mean.
- R² < 0: Worse than the mean-prediction baseline.

---

## 🛠️ 8. Technologies and Libraries

The project uses the Python data science ecosystem.

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| NumPy | Numerical computations |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Interactive development and experimentation |

---

## 🚀 9. Installation and Execution

### Prerequisites

Make sure Python 3 and Git are installed.

### Clone the Repository

```bash
git clone https://github.com/ArianShafagh/Appliances_Energy_Prediction.git
```

Navigate to the project directory:

```bash
cd Appliances_Energy_Prediction
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it.

**macOS / Linux:**

```bash
source .venv/bin/activate
```

**Windows:**

```bash
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

Open the relevant project notebook and execute the cells sequentially.

**Note:** These are general installation instructions. Additional dependencies may be required depending on the implementation.

---

## ⚠️ 10. Limitations and Considerations

Although the dataset provides valuable information, several limitations should be considered.

1. **Limited observation period:** The measurements cover approximately 4.5 months and may not capture every seasonal pattern.

2. **Single residential building:** The dataset represents one monitored building, so its patterns may not generalize to all households.

3. **Time dependency:** Energy consumption observations are temporally related. Randomly splitting observations can result in overly optimistic evaluation.

4. **Feature relationships:** Correlation between environmental measurements and appliance consumption does not necessarily imply causation.

5. **Prediction uncertainty:** Machine learning models provide estimates, not guaranteed future consumption values.

These considerations are important when interpreting model performance and drawing conclusions.

---

## 📚 11. References

### Original Dataset

Candanedo, L. M. (2017).

**Appliances Energy Prediction.**

UCI Machine Learning Repository.

https://doi.org/10.24432/C5VC8G

Dataset:
https://archive.ics.uci.edu/dataset/374/appliancesenergyprediction

### Research Paper

Candanedo, L. M., Feldheim, V., & Deramaix, D. (2017).

*Data driven prediction models of energy use of appliances in a low-energy house.*

Energy and Buildings, 140, 81–97.

---

## 👨‍💻 12. Author

**Arian Shafagh**

GitHub: [@ArianShafagh](https://github.com/ArianShafagh)

Repository: [Appliances Energy Prediction](https://github.com/ArianShafagh/Appliances_Energy_Prediction)

---

⭐ If you find this project interesting, consider giving the repository a star!

---
