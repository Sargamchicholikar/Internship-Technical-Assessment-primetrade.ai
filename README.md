# Hyperliquid Sentiment Analysis
**Internship Technical Assessment - PrimeTrade.ai**

Analysis of 211,224 trades showing Fear periods outperform Greed by 25%.

---

## 🚀 Setup & How to Run

### Prerequisites
- Python 3.8+
- Jupyter Notebook

### Installation Steps
```bash
# 1. Clone the repository
git clone https://github.com/Sargamchicholikar/Internship-Technical-Assessment-primetrade.ai.git
cd Internship-Technical-Assessment-primetrade.ai

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter Notebook
jupyter notebook sentiment_analysis.ipynb

# 4. Run all cells
# In Jupyter: Cell → Run All
# Or press Shift+Enter on each cell sequentially
```

### Expected Runtime
- Data loading: ~5 seconds
- Analysis: ~30 seconds
- Total: ~1 minute

### Output Files Generated
- `daily_metrics_final.csv` - Daily aggregated metrics
- `trader_profiles_segmented.csv` - Trader characteristics
- Performance charts (PNG files)
- Behavior analysis charts

---

## 📊 Output Charts & Tables

### Chart 1: Performance Comparison
<img width="1026" height="662" alt="image" src="https://github.com/user-attachments/assets/a240e6ed-bb55-4512-adf0-41d43fc83bf5" />


**Key Metrics:**

| Metric | Fear | Greed | Neutral |
|--------|------|-------|---------|
| Avg Daily PnL | $5,185 | $4,144 | $3,439 |
| Total PnL | $4.1M | $4.9M | $1.3M |
| Win Rate | 35.7% | 36.3% | 36.0% |
| Trades/Day | 105.4 | 76.9 | 100.2 |

### Chart 2: Behavior Analysis
<img width="1010" height="638" alt="image" src="https://github.com/user-attachments/assets/44cc58d1-dd56-444b-b19e-22be8a77fca7" />


**Behavioral Patterns:**

| Behavior | Fear | Greed | Change |
|----------|------|-------|--------|
| Trade Frequency | 105.4/day | 76.9/day | +37% |
| Long Ratio | 52.2% | 47.2% | +5pp |
| Avg Trade Size | $8,530 | $5,955 | +43% |
| Total Volume | $598M | $413M | +45% |

### Chart 3: Trader Segmentation
<img width="1014" height="307" alt="image" src="https://github.com/user-attachments/assets/6c5d723d-c9ed-4ec6-bbbf-b104d77dd7f2" />


**Trader Segments:**
- High Volume Traders: 16 traders
- Low Volume Traders: 16 traders
- Frequent Traders: 16 traders
- Infrequent Traders: 16 traders
- Winners: 8 traders | Losers: 12 traders | Moderate: 12 traders

---

## 📝 Analysis Summary

### Methodology

**Data Sources:**
- Bitcoin Fear/Greed Index (2,644 days: 2018-2025)
- Hyperliquid trading data (211,224 trades: May 2023 - May 2025)

**Approach:**
1. Aligned trading data with daily sentiment classifications
2. Engineered features: PnL, win rate, frequency, long/short ratio, position size
3. Compared performance across Fear, Greed, and Neutral periods
4. Segmented traders by volume, frequency, and performance
5. Identified behavioral patterns and statistical differences

**Tools:** Python (Pandas, NumPy, Matplotlib), Jupyter Notebook

---

### Key Insights

**1. Fear Outperforms Greed by 25%**
- Fear generates $5,185 avg daily PnL vs $4,144 during Greed
- Counter-intuitive finding challenges "greed is good" belief
- Market overreaction during Fear creates profitable opportunities

**2. Higher Activity During Fear**
- 37% more trades executed during Fear periods (105.4 vs 76.9/day)
- Demonstrates "buy the dip" mentality among profitable traders
- Fear seen as opportunity, not risk

**3. Larger Positions During Fear**
- Average position size 43% bigger during Fear ($8,530 vs $5,955)
- Shows conviction-based trading during downturns
- Lower prices enable larger positions with same capital

**4. Contrarian Strategy Works**
- 52.2% long bias during Fear vs 47.2% during Greed
- Going long against Fear sentiment is profitable
- Validates Warren Buffett's "be greedy when others are fearful"

---

### Strategy Recommendations

**Strategy 1: Sentiment-Based Position Sizing**

Rule: Increase position size during Fear, reduce during Greed

Implementation:
- Fear days: Increase position by 40-50%
- Neutral days: Normal sizing (100%)
- Greed days: Reduce position by 20-30%

Segment-specific:
- High-volume traders: Scale more aggressively (up to 200% during Fear)
- Low-volume traders: Conservative scaling (130-150% during Fear)

Expected impact: 20-30% improvement in returns

---

**Strategy 2: Activity-Based Frequency Adjustment**

Rule: Trade more frequently during Fear periods

Implementation:
- Fear days: Increase frequency by 35-40%
- Greed days: Reduce frequency by 25-30%
- Focus on quality setups during Greed

Segment-specific:
- Frequent traders: Exploit Fear volatility with scalping
- Infrequent traders: High-conviction Fear setups only

Expected impact: 15-25% more profitable opportunities

---

**Strategy 3: Directional Bias Optimization**

Rule: Long-biased during Fear, balanced during Greed

Implementation:
- Fear periods: Target 55-65% long allocation
- Greed periods: Target 40-50% long allocation
- Actively rebalance as sentiment shifts

Universal application: Applies to all trader segments

Expected impact: Better entry/exit timing, reduced drawdowns

---

## 📧 Contact

**Author:** Sargam Chicholikar  
**GitHub:** [@Sargamchicholikar](https://github.com/Sargamchicholikar)  
**Project:** [Internship Technical Assessment](https://github.com/Sargamchicholikar/Internship-Technical-Assessment-primetrade.ai)
