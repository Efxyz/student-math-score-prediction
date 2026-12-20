# 🎓 Student Math Score Prediction

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

Explores which background factors drive math exam scores and predicts the score, comparing an early-warning setup (background only) with one that also uses reading & writing scores.

**Topics:** regression · interpretable models · education analytics

> 🇹🇷 Türkçe açıklama için [aşağıya bakın](#-türkçe).

## 📊 Results

| Scenario | Best model | MAE | RMSE | R² |
|---|---|---|---|---|
| A — background only | Linear Regression | 11.2 | 14.1 | 0.19 |
| B — + reading & writing | **Linear Regression** | **4.2** | **5.4** | **0.88** |

## ✨ Highlights

- **Lunch type** (income proxy) is the largest gap: ≈ −11.5 points for free/reduced lunch.
- Completing the **test-prep course** adds ≈ +6 points; parental education adds ≈ +1.3 points per level.
- Background alone explains little (R² ≈ 0.19) but still flags **~half** of the students who later score below 50.
- Ordinal encoding for parental education, one-hot for the rest; linear models match tree ensembles.

<p align="center"><img src="figures/02_score_gaps.png" width="850" alt="Average math-score gaps"><br><em>Average math-score gaps</em></p>

<p align="center"><img src="figures/05_linear_effects.png" width="850" alt="Effect of each factor (points)"><br><em>Effect of each factor (points)</em></p>

## 🔍 Approach

EDA (score gaps by factor) → ordinal + one-hot encoding → Linear Regression, Random Forest, Gradient Boosting in two scenarios with 5-fold CV → MAE/RMSE/R² → interpretable linear effects → support-program recommendations.

The notebook is organized in five sections: **1. Data loading & EDA → 2. Preprocessing → 3. Modeling → 4. Evaluation → 5. Conclusions & recommendations**, with every step explained in English and Turkish.

## 📁 Project structure

```
student-math-score-prediction/
├── student_math_score_prediction.ipynb           # full analysis (executed, with outputs)
├── data/StudentsPerformance.csv                  # dataset
├── figures/                                      # charts exported by the notebook
├── requirements.txt
└── LICENSE
```

## 🚀 How to run

```bash
git clone https://github.com/Efxyz/student-math-score-prediction.git
cd student-math-score-prediction
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook student_math_score_prediction.ipynb
```

## 📦 Dataset

Students Performance in Exams — 1,000 students × 8 columns. Source: [Kaggle](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams). The data belongs to its original authors and is included here for reproducibility.

---

## 🇹🇷 Türkçe

### Student Math Score Prediction

Matematik puanını etkileyen faktörleri inceleyen ve puanı tahmin eden regresyon projesi.
- **Öğle yemeği türü** (gelir göstergesi) en büyük fark: ~11,5 puan. **Hazırlık kursu** ~+6 puan.
- Yalnızca arka plan bilgisiyle R² ≈ 0,19; okuma/yazma puanları eklenince R² ≈ 0,88.
- Erken uyarı modeli, 50'nin altında alacak öğrencilerin yaklaşık yarısını önceden işaretliyor.
- Öneriler: düşük gelirli öğrencilere etüt, ücretsiz hazırlık kursu, ebeveyn bilgilendirme.

**Çalıştırmak için:** `pip install -r requirements.txt` ardından `jupyter notebook student_math_score_prediction.ipynb`.

---

👤 **Efe Işık** · [GitHub @Efxyz](https://github.com/Efxyz)
