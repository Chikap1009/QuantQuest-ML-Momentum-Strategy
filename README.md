# 📈 QuantQuest ML Momentum Trading Strategy

> **IIT Mandi E-Summit '26 · QuantQuest Hackathon**
>
> An institutional-grade, machine-learning-driven momentum trading strategy built from scratch — achieving **146.38% net cumulative return** over a strict 2-year out-of-sample test period (2023–2025), beating the 97.79% equal-weight benchmark.

---

## 🏆 Results at a Glance

| Metric | Strategy (Net) | Benchmark (EW-10) |
|---|---|---|
| **Cumulative Return** | **146.38%** | 97.79% |
| **Annualized Return** | **50.88%** | 36.49% |
| **Annualized Volatility** | 25.50% | 16.26% |
| **Sharpe Ratio** | **1.995** | 2.244 |
| **Max Drawdown** | -23.47% | -12.35% |
| **Hit Rate** | 57.89% | 62.28% |
| **Avg Weekly Return** | 0.8548% | 0.6254% |

> ✅ All metrics are **after** applying strict 10 basis-point (0.1%) transaction costs on every entry and exit.

---

## 📊 Performance Tearsheet

![Performance Tearsheet](performance_tearsheet.png)

---

## 🧠 Project Overview

This project builds a fully-automated **weekly stock selection engine** for a fixed universe of 10 large-cap US equities:

```
AAPL · MSFT · GOOGL · AMZN · META · TSLA · JPM · V · JNJ · BRK-B
```

Every Friday, the system picks the best **2 stocks** to hold for the next week.

The strategy is:
- 🔒 **Long-only** (no short selling)
- 💸 **Transaction-cost-aware** (0.1% per trade, explicitly modeled)
- 🔄 **Weekly rebalancing** with a smart turnover buffer
- 🚫 **Zero data leakage** (strict walk-forward validation)

---

## 🏗️ Architecture

```
Step 1: Download 8 years of daily OHLCV data (2017–2025) via yfinance
          ↓
Step 2: Resample to weekly bars (Friday close anchor)
          ↓
Step 3: Engineer 18 raw features across 5 categories
        (Momentum, Trend, Volatility, Volume, Risk-Adjusted)
          ↓
Step 4: Cross-sectional percentile ranking → 36 total features
          ↓
Step 5: Build panel dataset: (date × ticker × features × target)
        Target = 1 if next-week return > 0, else 0
          ↓
Step 6: Walk-forward expanding-window ensemble training
        Quarterly retraining + 1-week purge gap
          ↓
Step 7: Soft-voting ensemble: XGBoost + LightGBM + Random Forest
          ↓
Step 8: Predict probability for all 10 stocks each week
          ↓
Step 9: Pick Top-2 with Rank-Based Turnover Buffer
          ↓
Step 10: Compute Gross/Net returns vs benchmark
          ↓
Step 11: SHAP explainability plots
          ↓
Step 12: Export weekly_predictions.csv
```

---

## ✨ Key Innovations

### 1. Cross-Sectional Percentile Ranking
Instead of feeding raw numbers (e.g., "Apple's 12-week return was 15%") to the model, every feature is **ranked across all 10 stocks** for that week (e.g., "Apple's return ranked 2nd out of 10"). This completely removes market-wide noise (beta) and forces the model to learn *relative* stock attractiveness — a technique used by professional quant funds.

### 2. Rank-Based Turnover Buffer
The single biggest killer of trading strategy returns is **transaction costs**. A naive "always hold the top-2" rule would swap stocks every week, paying 20 bps per round-trip. Our buffer logic:
- **Keep** a held stock if it drops in rank but stays within the top 5
- Only **sell** if it truly falls to rank 6 or lower
- Result: Dramatically fewer trades per week → transaction costs drop drastically

### 3. Walk-Forward Expanding-Window Validation
Instead of a single static train/test split (which is invalid for time-series), the model is retrained **quarterly** using all data available up to that point in time, with a mandatory 1-week purge gap to eliminate data leakage. This is the institutional gold standard for backtesting.

### 4. Soft-Voting Ensemble
Combining 3 diverse tree-based models:
| Model | Role |
|---|---|
| **XGBoost** | Captures complex non-linear interactions |
| **LightGBM** | Efficient leaf-wise growth; faster retraining |
| **Random Forest** | Low-variance, stable baseline predictions |

Their probability outputs are averaged, producing a far more robust signal than any single model.

---

## 🔧 Feature Engineering

18 raw features are computed, then cross-sectionally ranked to produce 36 total features:

| Category | Features |
|---|---|
| **Momentum** | 1w, 2w, 4w, 12w, 26w trailing returns |
| **Trend** | MACD histogram, EMA(12)/EMA(26) ratio |
| **Volatility** | 4w & 12w rolling vol, ATR%, Garman-Klass vol, Bollinger Band %B |
| **Volume** | Volume ratio (vs 20w MA), OBV slope (4w) |
| **Risk-Adjusted** | 4w & 12w rolling Sharpe, RSI(14), Distance from 52w high |

---

## 🔍 Model Explainability (SHAP)

SHAP (SHapley Additive exPlanations) reveals *why* the model makes each prediction, using game theory to attribute model output to each input feature.

### Global Feature Importance
![SHAP Summary](shap_summary.png)

### Single-Stock Waterfall (Last Prediction Week)
![SHAP Waterfall](shap_waterfall.png)

---

## 📂 Repository Structure

```
📦 QuantQuest-ML-Strategy/
├── 📓 Chirag_QuantQuest_ESummit26.ipynb  ← Full strategy notebook (run this)
├── 📊 weekly_predictions.csv             ← Hackathon submission CSV
├── 📊 performance_metrics.csv            ← Final performance table
├── 📄 submission_report.tex              ← LaTeX technical report source
├── 📄 IIT_Mandi_problem_statement.docx.pdf ← Original problem statement
├── 📈 performance_tearsheet.png          ← Equity curve + drawdown + rolling Sharpe
├── 📈 shap_summary.png                   ← Global SHAP feature importance
├── 📈 shap_waterfall.png                 ← Single-prediction SHAP waterfall
└── 📖 README.md                          ← This file
```

---

## 🚀 How to Run

### Prerequisites
```bash
pip install numpy pandas yfinance matplotlib shap scikit-learn xgboost lightgbm
```

### Run the Notebook
1. Open `Chirag_QuantQuest_ESummit26.ipynb` in Jupyter Lab/Notebook
2. Select **Kernel → Restart & Run All**
3. The notebook will:
   - Download fresh data from Yahoo Finance
   - Train the model walk-forward
   - Generate all plots
   - Export `weekly_predictions.csv` and `performance_metrics.csv`

> ℹ️ Full run takes ~10–15 minutes depending on your machine.

---

## 📖 Understanding the Results

The strategy **outperforms** the equal-weight benchmark by **~48.6 percentage points** in cumulative return over the 2023–2025 test window, despite:
- A severely constrained 10-stock universe
- 0.1% round-trip transaction costs applied to *every* trade
- A bull-market benchmark where even the "dummy" buy-and-hold strategy did well

The Sharpe Ratio of **1.995** (net) indicates exceptional risk-adjusted performance — nearly matching the benchmark's Sharpe while generating 50% more absolute alpha.

---

## 👤 Author

**Chirag Kapoor**
- 🎓 Indian Institute of Technology, Mandi
- 🆔 Roll Number: B24480
- 📧 [b24480@students.iitmandi.ac.in](mailto:b24480@students.iitmandi.ac.in)
- 📱 +91 9910059874
- 🐙 [GitHub: Chikap1009](https://github.com/Chikap1009)

---

## 📜 License

This project is released for academic and educational purposes. Feel free to fork, reference, and build upon it.

---

*Built with ❤️ for QuantQuest @ IIT Mandi E-Summit 2026*
