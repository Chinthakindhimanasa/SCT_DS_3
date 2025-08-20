{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 1,
   "id": "e0dbb35b",
   "metadata": {},
   "outputs": [
    {
     "ename": "SyntaxError",
     "evalue": "invalid syntax (1501953759.py, line 3)",
     "output_type": "error",
     "traceback": [
      "  \u001b[36mCell\u001b[39m\u001b[36m \u001b[39m\u001b[32mIn[1]\u001b[39m\u001b[32m, line 3\u001b[39m\n\u001b[31m    \u001b[39m\u001b[31mThis project applies machine learning models to predict whether a customer will subscribe to a term deposit based on their demographic and behavioral attributes. The dataset used is the **Bank Marketing dataset** from the UCI Machine Learning Repository.\u001b[39m\n         ^\n\u001b[31mSyntaxError\u001b[39m\u001b[31m:\u001b[39m invalid syntax\n"
     ]
    }
   ],
   "source": [
    "# 💼 Bank Marketing Machine Learning Project\n",
    "\n",
    "This project applies machine learning models to predict whether a customer will subscribe to a term deposit based on their demographic and behavioral attributes. The dataset used is the **Bank Marketing dataset** from the UCI Machine Learning Repository.\n",
    "\n",
    "---\n",
    "\n",
    "## 📂 Dataset\n",
    "\n",
    "- **Source:** [UCI Machine Learning Repository - Bank Marketing](https://archive.ics.uci.edu/ml/datasets/bank+marketing)\n",
    "- **File:** `bank.csv`\n",
    "- **Separator:** `;` (semicolon)\n",
    "\n",
    "### 🎯 Target Variable\n",
    "- `y`: Whether the client subscribed to a term deposit (`yes` or `no`)\n",
    "\n",
    "---\n",
    "\n",
    "## 🔍 Features\n",
    "\n",
    "The dataset includes the following types of features:\n",
    "\n",
    "- **Demographic:** age, job, marital status, education, etc.\n",
    "- **Behavioral:** default history, housing loan, personal loan, etc.\n",
    "- **Campaign-related:** number of contacts, previous outcomes, etc.\n",
    "- **Economic indicators:** employment variation rate, consumer confidence index, etc.\n",
    "\n",
    "---\n",
    "\n",
    "## 🧠 Models Implemented\n",
    "\n",
    "| Model               | Description                                 |\n",
    "|--------------------|---------------------------------------------|\n",
    "| Decision Tree       | Interpretable model with visualization      |\n",
    "| Logistic Regression | Linear classifier for binary outcome        |\n",
    "| Random Forest       | Ensemble method for better accuracy         |\n",
    "| K-Nearest Neighbors | Instance-based learner                      |\n",
    "| Cross-Validation    | To validate model performance               |\n",
    "\n",
    "---\n",
    "\n",
    "## 📊 Visualizations\n",
    "\n",
    "- Decision Tree Plot\n",
    "- Feature Importance (Random Forest)\n",
    "- Correlation Matrix Heatmap\n",
    "\n",
    "---\n",
    "\n",
    "## 📁 File Structure\n",
    "\n"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.12.4"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
# 💼 Bank Marketing Machine Learning Project

This project applies machine learning models to predict whether a customer will subscribe to a term deposit based on their demographic and behavioral attributes. The dataset used is the **Bank Marketing dataset** from the UCI Machine Learning Repository.

---

## 📂 Dataset

- **Source:** [UCI Machine Learning Repository - Bank Marketing](https://archive.ics.uci.edu/ml/datasets/bank+marketing)
- **File:** `bank.csv`
- **Separator:** `;` (semicolon)

### 🎯 Target Variable
- `y`: Whether the client subscribed to a term deposit (`yes` or `no`)

---

## 🔍 Features

The dataset includes the following types of features:

- **Demographic:** age, job, marital status, education, etc.
- **Behavioral:** default history, housing loan, personal loan, etc.
- **Campaign-related:** number of contacts, previous outcomes, etc.
- **Economic indicators:** employment variation rate, consumer confidence index, etc.

---

## 🧠 Models Implemented

| Model               | Description                                 |
|--------------------|---------------------------------------------|
| Decision Tree       | Interpretable model with visualization      |
| Logistic Regression | Linear classifier for binary outcome        |
| Random Forest       | Ensemble method for better accuracy         |
| K-Nearest Neighbors | Instance-based learner                      |
| Cross-Validation    | To validate model performance               |

---

## 📊 Visualizations

- Decision Tree Plot
- Feature Importance (Random Forest)
- Correlation Matrix Heatmap

---

## 📁 File Structure


---

## ⚙️ Installation & Setup

1. Clone the repo or download the files.
2. Ensure Python 3.7+ is installed.
3. Install required packages:

```bash
pip install pandas scikit-learn matplotlib seaborn

