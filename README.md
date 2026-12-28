<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:065F46,100:14B8A6&height=170&section=header&text=Banking%20Data%20Analysis&fontSize=38&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Term%20Deposit%20Subscription%20Prediction%20and%20Imbalanced%20Classification&descAlignY=62&descSize=16" width="100%" alt="Banking Data Analysis Banner" />

<a href="https://github.com/Ayushkumr1/Banking-data-analysis">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=1000&color=2DD4BF&center=true&vCenter=true&width=640&lines=90.67%25+Accuracy+with+Tuned+Random+Forest;SMOTETomek+Resampling+for+89%3A11+Class+Imbalance;Portuguese+Bank+Marketing+EDA+%26+Classification" alt="Typing SVG" />
</a>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Best%20Accuracy-90.67%25-238636?style=flat-square" alt="90.67% Accuracy" />
  <img src="https://img.shields.io/badge/Macro%20F1-0.90-14B8A6?style=flat-square" alt="0.90 Macro F1" />
  <img src="https://img.shields.io/badge/Resampling-SMOTETomek-0F766E?style=flat-square" alt="SMOTETomek" />
  <a href="https://ayushkumr1.github.io/Banking-data-analysis/"><img src="https://img.shields.io/badge/Live%20Interactive%20Demo-GitHub%20Pages-238636?style=flat-square&logo=githubpages&logoColor=white" alt="Live Interactive Demo" /></a>
</p>

</div>

---

## Project Overview

End-to-end exploratory data analysis and binary classification predicting whether a Portuguese bank customer will subscribe to a **long-term deposit** (`y`), addressing severe **`~89:11` class imbalance** using **`SMOTETomek`**, IQR outlier capping, and cross-validated hyperparameter tuning.

---

## Model Benchmark Results

Evaluated on an 80/20 split after `SMOTETomek(0.75)` resampling (`28,992` class 0 · `21,682` class 1; `50,674` total rows):

| Model | Tuning | Accuracy | Macro F1 | Weighted F1 | Class 0 F1 | Class 1 F1 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** 🏆 | `RandomizedSearchCV` (5-fold) | **`90.67%`** | **`0.90`** | **`0.91`** | **`0.92`** | **`0.89`** |
| **Logistic Regression** | `GridSearchCV` (`StratifiedKFold(5)`) | `80.37%` | `0.80` | `0.80` | `0.83` | `0.76` |

---

## Dataset & Preprocessing

- **Source:** Banking Dataset Classification (`new_train.csv`: `32,950` rows; generates predictions on `new_test.csv`)
- **Features:** Categorical (`job`, `marital`, `education`, `default`, `housing`, `loan`, `contact`, `month`, `day_of_week`, `poutcome`) & numerical (`age`, `duration`, `campaign`, `pdays`, `previous`)
- **Key Cleaning Steps:**
  - Inspected `unknown` values and performed univariate/bivariate EDA + correlation heatmap
  - Dropped low-variance columns (`pdays`, `previous`)
  - Capped right-skewed outliers using IQR upper fences: `age` (`69.5`), `duration` (`643.0`), `campaign` (`6.0`)
  - Applied `LabelEncoder` for categoricals and **`SMOTETomek(0.75)`** to balance classes before training

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![imbalanced-learn](https://img.shields.io/badge/imbalanced--learn-0F766E?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## Running the Notebook

```bash
git clone https://github.com/Ayushkumr1/Banking-data-analysis.git
cd Banking-data-analysis
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
jupyter notebook
```

Open `Banking EDA` (note: stored as a Jupyter notebook JSON file without a `.ipynb` extension — rename locally to `Banking EDA.ipynb` if opening directly in Jupyter).

Built by **[Ayush Kumar](https://github.com/Ayushkumr1)**.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:14B8A6,100:0D1117&height=100&section=footer" width="100%" alt="Footer Wave" />
