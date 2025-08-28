# Polynomial Regression with Experience Feature  

This project demonstrates the use of **Polynomial Regression** on salary data, with an additional **synthetic feature – Years of Experience**.  
The goal is to analyze how polynomial degrees and regularization impact model performance, and to visualize the trade-off between underfitting and overfitting.  

---

## 🚀 Features  
- Clean dataset preparation with renamed columns.  
- Synthetic feature generation: *Years of Experience*.  
- Polynomial regression with varying degrees (1, 2, 3).  
- Cross-validation for reliable performance evaluation.  
- Ridge regularization to reduce overfitting.  
- Visualizations of:  
  - Actual vs Predicted Salary curves  
  - Bias–Variance tradeoff  

---

## 🛠️ Technologies Used  
- Python  
- pandas  
- numpy  
- scikit-learn  
- matplotlib / seaborn  
- Jupyter Notebook  

---

## 📊 Results  
- Higher-degree polynomials perfectly fit training data but **overfit**.  
- Degree 2 polynomial with **Ridge regularization** gave the best tradeoff.  
- Synthetic feature did not significantly improve generalization due to correlation with existing features.  

---

## 📌 How to Run  
1. Clone the repository  
   ```bash
   git clone https://github.com/<your-username>/Polynomial-Regression-Experience-Feature.git
   cd Polynomial-Regression-Experience-Feature
