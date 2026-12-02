# Akerke Yessirkepova

Student at SDU University, Almaty, Kazakhstan.
I am a student learning to answer questions with data. I enjoy regression models and public datasets, and I try to explain results in plain words, including what a model cannot tell us.

Contact: Yerkelife@gmail.com

## Skills
- **Programming:** Python, pandas, NumPy
- **Modelling:** statsmodels, scikit-learn; linear regression, logistic regression, regularization
- **Evaluation:** train/test split, accuracy, confusion matrix, R², RMSE, residual diagnostics
- **Visualization:** matplotlib, seaborn
- **Data work:** data cleaning, exploratory analysis, reshaping tables

## Education
SDU University, Kaskelen, Almaty, Kazakhstan. Bachelor's programme. Course: SDS 307 Modern Regression Analysis (Fall 2026).

## Projects
1. [Is overtime persistent?](#project-1-is-overtime-persistent) - predicting high overtime among Chicago city employees.
2. [Can we predict a coffee shop's daily sales?](#project-2-can-we-predict-a-coffee-shops-daily-sales) - linear regression on one year of daily data.
3. [Which students drop out?](#project-3-which-students-drop-out) - predicting university dropout from first-semester results.

## Project 1: Is overtime persistent?
Logistic regression, Chicago Data Portal.
- **Question:** Do employees with a lot of overtime in January-June keep it up in July-December? Do the latest months (May-June) predict better than earlier ones?
- **Data:** "Employee Overtime and Supplemental Earnings - 2017" from the City of Chicago. One row is one employee: 25,891 rows, 16 columns (department, job title, monthly overtime pay in dollars, yearly total). Target I created: 1 if July-December overtime is above the median ($2,561), otherwise 0.
- **Method:** Logistic regression, a model that estimates the probability of "high overtime". Trained on 70% of employees and tested on 30%. I compared three strengths of the penalty that keeps the model simple (C = 0.01, 1, 100) and tested which months carry the most information.
- **Main result:** The full model classifies 80.5% of test employees correctly (random guessing: 50%). January-April alone give 77.4% and May-June alone 77.5%, so the latest months are not special; several months together matter more. Police employees have about 4.8 times higher odds of high overtime than the baseline department.
- **What I learned:** High overtime looks like a stable part of a job, not just a busy period. A stronger penalty barely changed accuracy but made coefficients smaller, and the result shows a link, not a cause.
- Code: [Google Colab notebook](https://colab.research.google.com/drive/1ozHRW-THO0D_AYoN2XLOZ8lkEMvaK_Eu) | Data: [Chicago Data Portal](https://data.cityofchicago.org/Administration-Finance/Employee-Overtime-and-Supplemental-Earnings-2017/3tp3-hef9/about_data)

## Project 2: Can we predict a coffee shop's daily sales?
Linear regression, Kaggle (mock data).
- **Question:** How well does the shop's own forecast predict actual daily coffee sales, and do food sales or the day of the week add anything?
- **Data:** "Roast Coffee Shop - 2023 Financials" from Kaggle. It is mock data, so results show how methods work, not facts about a real shop. After reshaping, one row is one day: 365 rows, 11 columns.
- **Method:** Linear regression (ordinary least squares). I measured fit with R² and prediction errors, checked assumptions with residual plots, and added the weekday as a category (Friday as the reference day).
- **Main result:** The forecast alone explains 98.2% of the variation in actual sales, with a typical error of about 31 units. Food sales and the weekday add nothing measurable (all p-values above 0.05). Errors are larger when sales are high, so the forecast is less precise on busy days.
- **What I learned:** A very high R² can come from one strong variable, so check whether others add anything. Diagnostic plots show where a model is less reliable.
- Data: [Kaggle](https://www.kaggle.com/datasets/alejandromendozaarv/roast-coffee-shop-2023-financials) | Code: add link to notebook

## Project 3: Which students drop out?
Logistic regression, UCI Machine Learning Repository.
- **Question:** Can a student's first-semester results predict whether they drop out or graduate?
- **Data:** "Predict Students' Dropout and Academic Success" (UCI). One row is one student. I kept only students who dropped out or graduated: 3,630 students (2,209 graduated, 1,421 or 39% dropped out).
- **Method:** Logistic regression, first with one variable (approved course units in the first semester), then with four (adding admission grade, age, and whether tuition fees are paid). Results are shown as odds ratios and compared with the simplest guess, "everyone graduates" (60.9% correct).
- **Main result:** (fill in after running the notebook: odds ratio, test accuracy)
- **What I learned:** Early academic results are strongly linked to dropout, but the model cannot see outside pressures such as money problems, and a link is not proof of a cause.
- Data: [UCI](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) | Code: add link to notebook
