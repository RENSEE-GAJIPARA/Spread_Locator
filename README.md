<div align="center">

# 📊 Spread Locator

### A Statistical Distribution Analysis Model

*Identifying, fitting, and validating the probability distributions that best describe e-commerce transaction behaviour.*

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge)](https://seaborn.pydata.org/)

[![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)](.)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

</div>

---

## 📌 Overview

**Spread Locator** is an end-to-end statistical analysis project that models real-world e-commerce transaction data using classical probability distributions. The project bridges **theory and application** — starting from the mathematical foundations of discrete and continuous distributions, and progressing to hands-on distribution fitting, goodness-of-fit testing, and probability estimation on a transaction dataset.

The goal is to determine **which statistical model best explains customer transaction behaviour**, and to use that model to answer real business questions — such as how likely a high-value transaction is, or how many transactions to expect on a given day.

---

## 📚 Table of Contents

- [Project Structure](#-project-structure)
- [Theoretical Foundation](#-theoretical-foundation)
- [Dataset](#-dataset)
- [Methodology](#-methodology)
- [Results & Visualizations](#-results--visualizations)
- [Key Insights](#-key-insights)
- [Getting Started](#-getting-started)
- [Tech Stack](#-tech-stack)
- [Author](#-author)

---

## 📁 Project Structure

```
Spread-Locator/
│
├── Spread_Locator.ipynb           # Main analysis notebook
├── spread_locator_dataset.csv     # E-commerce transaction dataset
├── Theory_Doc.pdf                 # Theoretical foundation write-up
├── PR__3_Spread_Locator.docx      # Formatted project report (Word)
│
├── Images/                        # Generated plots and figures
│   ├── binomial_fit.png
│   ├── poisson_fit.png
│   ├── lognormal_powerlaw.png
│   ├── qq_plot.png
│   └── boxcox.png
│
└── README.md
```

---

## 🧠 Theoretical Foundation

The project is built on a solid theoretical base covering:

| Concept | Description |
|---|---|
| **Statistical Distributions** | PMF (discrete) vs. PDF (continuous) representations of a random variable |
| **Bernoulli Distribution** | Models a single success/fail transaction trial |
| **Binomial Distribution** | Models the number of successful transactions across fixed weekly attempts |
| **Poisson Distribution** | Models the number of transactions occurring per day |
| **Log-Normal Distribution** | Models right-skewed, strictly positive transaction amounts |
| **Power Law Distribution** | Tests whether extreme transaction values follow a heavy-tailed process |
| **Box-Cox Transformation** | Stabilizes variance and reduces skewness for normality-based tests |
| **Q-Q Plots** | Visually compares sample quantiles against a theoretical distribution |
| **Z-Scores & Probability** | Quantifies how unusual a transaction amount is relative to the dataset |
| **PDF vs. CDF** | Density at a point vs. cumulative probability up to a point |

Full theoretical explanations are documented in [`Theory_Doc.pdf`](Theory_Doc.pdf).

---

## 🗃️ Dataset

The analysis is performed on `spread_locator_dataset.csv`, an e-commerce transaction dataset containing:

| Column | Description |
|---|---|
| `transaction_id` | Unique identifier for each transaction |
| `customer_id` | Unique identifier for each customer |
| `transaction_amount` | Transaction value (₹) |
| `transaction_date` | Date the transaction occurred |
| `transaction_count` | Weekly transaction count per customer |
| `region` | Geographic region of the transaction |
| `transaction_status` | Outcome of the transaction — `Success` / `Fail` |

---

## 🔬 Methodology

The notebook walks through the analysis in the following stages:

1. **Bernoulli & Binomial Modeling** — Estimating the success probability of individual transactions and modeling weekly transaction counts as a Binomial process.
2. **Poisson Modeling** — Fitting daily transaction volume to a Poisson distribution and comparing observed vs. theoretical frequencies.
3. **Log-Normal vs. Power Law Fitting** — Fitting transaction amounts to both distributions via Maximum Likelihood Estimation (MLE) to identify the better-fitting heavy-tail model.
4. **Q-Q Plot Analysis** — Testing normality of raw vs. log-transformed transaction amounts.
5. **Box-Cox Transformation** — Reducing skewness and quantifying the improvement in normality.
6. **Z-Score & Probability Estimation** — Computing the theoretical and empirical probability of a transaction exceeding ₹5,000.
7. **PDF/CDF Construction** — Building the fitted Log-Normal PDF and empirical/fitted CDF curves for transaction amounts.

---

## 📈 Results & Visualizations

<div align="center">

| Binomial Fit | Poisson Fit |
|:---:|:---:|
| ![Binomial Fit](Images/binomial_fit.png) | ![Poisson Fit](Images/poisson_fit.png) |

| Log-Normal vs. Power Law | Q-Q Plot |
|:---:|:---:|
| ![Log-Normal vs Power Law](Images/lognormal_powerlaw.png) | ![Q-Q Plot](Images/qq_plot.png) |

| Box-Cox Transformation |
|:---:|
| ![Box-Cox](Images/boxcox.png) |

</div>

> 💡 *Place the corresponding generated plots inside the `Images/` folder for these to render correctly on GitHub.*

---

## 💡 Key Insights

| Variable | Best-Fit Distribution | Key Parameter(s) |
|---|---|---|
| Transaction success / fail | Bernoulli | *p* ≈ observed success rate |
| Weekly transaction count | Binomial | *n* = max observed count, *p* = mean / *n* |
| Daily transaction volume | Poisson | *λ* = mean transactions/day |
| Transaction amount | **Log-Normal** (best overall fit vs. Power Law and Normal) | *μ*, *σ* from log-space MLE |

- Transaction amounts are **strongly right-skewed**, with a small number of high-value transactions creating a long tail — well captured by a **Log-Normal** model.
- The **Box-Cox transformation** meaningfully reduces skewness, bringing the data closer to normality for downstream statistical tests.
- The probability of a transaction exceeding ₹5,000 is **relatively low**, confirming that high-value transactions are uncommon in this dataset.
- Daily transaction volume behaves consistently with a **Poisson process**, supporting its use in staffing and capacity planning.

---

## 🚀 Getting Started

### Prerequisites
```bash
pip install numpy pandas scipy matplotlib seaborn
```

### Run the Notebook
```bash
git clone https://github.com/RENSEE-GAJIPARA/Spread-Locator.git
cd Spread-Locator
jupyter notebook Spread_Locator.ipynb
```

---

## 🛠️ Tech Stack

- **Language:** Python 3.10+
- **Environment:** Jupyter Notebook
- **Libraries:** NumPy, Pandas, SciPy, Matplotlib, Seaborn

---

## 👤 Author

**Rensee Gajipara**
B.Tech in Artificial Intelligence & Data Science

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0077B5?style=for-the-badge&logo=Linkedin&logoColor=white)](https://linkedin.com/in/rensee-gajipara/)
[![Email](https://img.shields.io/badge/-Email-D14836?style=for-the-badge&logo=Gmail&logoColor=white)](mailto:renseegajipara@gmail.com)
[![GitHub](https://img.shields.io/badge/-GitHub-181717?style=for-the-badge&logo=GitHub&logoColor=white)](https://github.com/RENSEE-GAJIPARA)

---

<div align="center">

*If you found this project insightful, consider giving it a ⭐!*

</div>
