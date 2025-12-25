# 📊 Statistical Analysis of Body Weights & Customer Arrival Times

This project performs a statistical analysis on two distinct real-world datasets to determine if they adhere to specific probability distributions. The study involves descriptive statistics, frequency distribution analysis, and Hypothesis Testing using the **Chi-Square Goodness of Fit Test**.

## 📂 Project Overview

The primary objective is to validate statistical assumptions about the nature of the data:
1.  **Dataset 1 (Body Weights)**: Determining if the weights of 150 adult males follow a **Normal Distribution**.
2.  **Dataset 2 (Customer Arrival Times)**: Determining if the inter-arrival times of fans at a concert follow an **Exponential Distribution**.

## 📄 Datasets

The project analyzes two raw datasets and their processed versions:

### 1. Body Weights (Set 1)
* **Description**: Continuous random variable representing the weights (in kg) of 150 adult males.
* **Files**:
    * `01_Task 1 Data Sets 1 & 2.xlsx - Set 1 Body Weights.csv`: Raw weight data.
    * `02_Part 2 Datasets 1 and 2.xlsx - Set 1 Body Weights.csv`: Processed data including binning, class probabilities, and Expected Frequencies ($e_i$).

### 2. Inter-Arrival Times (Set 2)
* **Description**: Time duration (in seconds) between consecutive arrivals of fans at a concert. Exponential distributions are often used to model such events occurring at a fixed average rate.
* **Files**:
    * `01_Task 1 Data Sets 1 & 2.xlsx - Set 2 Inter Arrival Times.csv`: Raw timestamp and interval data.
    * `02_Part 2 Datasets 1 and 2.xlsx - Set 2 Customer Arrival Times.csv`: Processed data including binning and Chi-Square components.

## 🧠 Methodology

The analysis is divided into two parts:

### Part 1: Descriptive Statistics
* Calculation of **Mean** and **Standard Deviation** to estimate population parameters.
* Construction of **Frequency Distribution Tables** and **Histograms** to visualize the shape of the data.
* **Binning Strategy**:
    * Body Weights grouped into 10kg intervals (e.g., 60-70kg).
    * Arrival Times grouped into 40-second intervals (e.g., 1-41s), with low-frequency tails merged to ensure valid statistical testing.

### Part 2: Hypothesis Testing (Goodness of Fit)
* **Test Used**: **Chi-Square Goodness of Fit Test** ($\chi^2$).
* **Significance Level ($\alpha$)**: 0.05 (95% Confidence Level).
* **Process**:
    1.  Define **Null Hypothesis ($H_0$)**: The data *follows* the theoretical distribution.
    2.  Define **Alternative Hypothesis ($H_a$)**: The data *does not follow* the theoretical distribution.
    3.  Calculate **Class Probabilities** using the probability density functions (PDF) of Normal and Exponential distributions.
    4.  Compute **Expected Frequencies ($E_i$)** based on sample size.
    5.  Compare the **Calculated $\chi^2$** statistic against the **Critical $\chi^2$** value.

## 📈 Key Results

### Dataset 1: Body Weights
* **Hypothesis**: Data follows a Normal Distribution.
* **Result**: The Calculated $\chi^2$ value (**0.8585**) was significantly lower than the Critical Value (**5.991**).
* **Conclusion**: We **failed to reject the Null Hypothesis**. There is sufficient evidence to state that the body weights of the 150 adult males follow a **Normal Distribution**.

### Dataset 2: Customer Arrival Times
* **Hypothesis**: Data follows an Exponential Distribution.
* **Result**: The Calculated $\chi^2$ value (**0.7400**) was significantly lower than the Critical Value (**7.815**).
* **Conclusion**: We **failed to reject the Null Hypothesis**. There is sufficient evidence to state that the inter-arrival times follow an **Exponential Distribution**.

## 📝 Project Reports
Detailed analysis and calculations can be found in the attached reports:
* `03_Project Report Part 1.pdf`: Covers data collection and descriptive statistics.
* `04_Project Report Part 2.pdf`: Covers hypothesis testing, Chi-Square calculations, and final conclusions.
