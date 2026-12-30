# Data Analysis and Regression 2026
**5th Year MSFM Course Materials**

Welcome to the 2026 iteration of the Data Analysis and Regression course.

## Week 1

- [Class 1 notebook](class/notebooks/class_1.ipynb)
- [Homework 1 (PDF)](homework/homework_1/questions/homework_1.pdf)
- [Homework 1 template (LaTeX)](homework/homework_1/questions/homework_1.tex)
- [Homework 1 data](homework/homework_1/questions/homework_1_data.csv)

## Week 2

- [Class 2 notebook](class/notebooks/class_2.ipynb)
- [Homework 2 (PDF)](homework/homework_2/questions/homework_2.pdf)
- [Homework 2 template (LaTeX)](homework/homework_2/questions/homework_2.tex)

Homework 2 is due Tuesday, December 15, 2026 at 6:00 p.m. Chicago time.

## Week 3

- [Class 3 notebook](class/notebooks/class_3.ipynb)
- [Homework 3 (PDF)](homework/homework_3/questions/homework_3.pdf)
- [Homework 3 template (LaTeX)](homework/homework_3/questions/homework_3.tex)

Homework 3 is due Tuesday, December 22, 2026 at 6:00 p.m. Chicago time.

## Week 4

- [Class 4 notebook](class/notebooks/class_4.ipynb)
- [Homework 4 (PDF)](homework/homework_4/questions/homework_4.pdf)
- [Homework 4 template (LaTeX)](homework/homework_4/questions/homework_4.tex)

Homework 4 is due Sunday, December 27, 2026 at 6:00 p.m. Chicago time.

## Week 5

- [Class 5 notebook](class/notebooks/class_5.ipynb)
- [Homework 5 (PDF)](homework/homework_5/questions/homework_5.pdf)
- [Homework 5 template (LaTeX)](homework/homework_5/questions/homework_5.tex)

Homework 5 is due Wednesday, January 6, 2027 at 6:00 p.m. Chicago time.

## Course Structure & Syllabus

The course is split into 5 core classes:

1. **Class 1: Introduction to Data Analysis**
   - Univariate Data Analysis (PDF/CDFs, moments, simulation)
   - Supervised Learning & Bias Variance Tradeoff
   - Geometric Interpretation of OLS

2. **Class 2: Hands-On Regression**
   - Inference and Goodness of Fit ($r^2$, F-stat, T-stat)
   - Significance Testing & Confidence Intervals
   - Diagnostics (QQ Plot, Outliers, Leverage)
   - Multicollinearity (VIF) & Residuals vs Fitted Plots
   - Generalized Least Squares (GLS) & Robust Standard Errors

3. **Class 3: Beyond OLS**
   - Regularization: Ridge, LASSO, Elastic Net
   - Robust Regression (Huber & Tukey's Biweight)
   - Bayesian Priors and Re-weighting
   - Time Series: Stationarity, AR models, ARIMA, GARCH

4. **Class 4: Curve Fitting**
   - Basis Functions (Polynomials, Splines, Gaussian RBFs)
   - Curve Fitting: In-Sample vs Out-of-Sample
   - Logistic Regression

5. **Class 5: Other Data Analysis Techniques (Machine Learning)**
   - Principal Component Analysis (PCA)
   - Linear Discriminant Analysis (LDA)
   - Principal Component Regression (PCR)
   - Trees, Bagging, Random Forests, Boosting
   - Random Forest Feature Importance (Permutation)
   - Clustering (K-means, DBSCAN)

## Getting Started

Install [Python 3.15](https://www.python.org/downloads/) and run these commands from the course repository. If you created `.env` with a different Python version, rename that directory first.

**macOS and Linux**

```bash
python3.15 -m venv .env
source .env/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

On an Intel Mac, one dependency builds from source. If you need a compiler, run `xcode-select --install` to install [Apple's Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools).

**Windows (PowerShell)**

```powershell
py -3.15 -m venv .env
.\.env\Scripts\python.exe -m pip install -r requirements.txt
.\.env\Scripts\python.exe -m notebook
```
