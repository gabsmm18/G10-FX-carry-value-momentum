# G10 FX Carry, Value and Momentum: Can Diversifying Signals Fix the Carry Trade?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabsmm18/g10-fx-carry-value-momentum/blob/main/notebooks/fx_carry_value_momentum.ipynb)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Data](https://img.shields.io/badge/data-FRED%20%7C%20OECD%20%7C%20BIS-lightgrey)

This project builds a cross-sectional **G10 currency strategy** that ranks nine currencies against the US dollar on three classic FX risk premia:

- **Carry**: the interest-rate differential.
- **Value**: deviation of the real exchange rate from its 5-year average.
- **Momentum**: the 12-month excess return.

The strategy goes long the 3 currencies with the highest composite score and short the 3 with the lowest. It is compared with plain carry and with my earlier **carry + momentum-filter** strategy.

The question is practical and comes up on every FX desk. Carry pays steadily but crashes in risk-off episodes. Does adding value and momentum diversify that crash risk away, or does it only repackage it?

---

## Key results (Jan 2000 – Nov 2026, monthly, net of 3 bp costs)

| Strategy | Ann. return | Ann. vol | Sharpe | Sortino | Max DD | Skew | Worst month | GFC 2008 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Carry | 2.75% | 7.00% | **0.39** | 0.56 | −33.0% | −0.81 | −11.2% | −26.7% |
| Value | 0.89% | 7.13% | 0.12 | 0.17 | −22.9% | −0.43 | −10.2% | −18.8% |
| Momentum (12m) | −1.01% | 7.11% | −0.14 | −0.19 | −52.6% | +0.15 | −7.9% | **+11.5%** |
| Carry + momentum filter (old) | 1.57% | 7.23% | 0.22 | 0.32 | −36.7% | −0.09 | −8.0% | **−1.2%** |
| **Carry + Value + Momentum (new)** | **2.38%** | 7.27% | **0.33** | 0.46 | −36.9% | −0.64 | −10.1% | −25.6% |

**What the numbers say**

- **The new composite beats the old strategy (Sharpe 0.33 vs 0.22), but not plain carry (0.39).** It made new highs in 2026. The old strategy has been in drawdown since 2015.
- **It does not diversify the crash.** In the 2008 carry unwind it lost 25.6%, almost as much as pure carry. The old momentum filter lost only 1.2%, because it had already closed the losing longs.
- **Value and momentum hedge each other, not carry.** Their returns have a correlation of −0.58: cheap currencies are usually the ones that have been falling. Combined, the two cancel out, and the composite inherits the carry exposure.
- **Factor regression:** R² = 0.84 and alpha ≈ 0 (0.11% a year, t = 0.21). The new strategy is a **well-diversified package of known FX risk premia, not a new source of alpha**. The old strategy had R² = 0.22: it behaves differently, but it earns less.
- **Robustness:** the result holds across variants (Sharpe 0.20–0.41). The best versions drop momentum (carry + value: 0.41) or use a 10-year value window (0.41). Momentum adds little in G10 FX after 2008, consistent with the academic evidence.

> **Bottom line.** A three-signal composite is the textbook way to diversify carry. In G10 FX over 2000–2026 it improves the risk-adjusted return of my earlier strategy, but the crash protection still has to come from a **separate risk overlay**, such as a momentum or volatility filter. It does not come from adding more signals to the ranking.

![Cumulative returns and drawdowns](figures/cumulative_returns.png)

---

## 1. Motivation

The carry trade is the best-known FX strategy and one of the most criticised. It has collected the interest-rate differential for decades, and then given back years of gains in a few weeks: 2008, 2013, March 2020. The literature proposes two remedies:

1. **Diversify the signal.** Asness, Moskowitz and Pedersen (2013, *"Value and Momentum Everywhere"*) and Kroencke, Schindler and Schrimpf (2014) show that value and momentum are negatively correlated with each other and partly with carry. In principle a composite smooths returns.
2. **Condition on trend.** Menkhoff, Sarno, Schmeling and Schrimpf (2012) and my earlier project use recent momentum to switch carry positions off when they start losing.

This project tests remedy 1 against remedy 2 on the same data, costs and evaluation period.

---

## 2. Data

| Variable | Source | Notes |
|---|---|---|
| Spot rates, 9 currencies vs USD | FRED (`DEXUSEU`, `DEXJPUS`, `DEXUSUK`, …) | Month-end, quoted as USD per unit of foreign currency |
| 3-month interbank rates | FRED / OECD MEI (`IR3TIB01…M156N`) | EUR and GBP extended with €STR and SONIA plus the average spread of the last 6 months when the 3M series stops |
| Consumer price indices | BIS long CPI series, OECD Data Explorer (`DF_PRICES_ALL`), FRED | Freshest source used; older series spliced backwards |

Currencies: EUR, JPY, GBP, CHF, AUD, NZD, CAD, NOK, SEK, all against USD. Sample: 1995–2026. Evaluation starts in **January 2000**, so the 5-year value window is fully populated.

**Avoiding look-ahead bias**

- CPI is lagged to its publication date: +1 month for monthly series. Quarterly series (AUD, NZD) are only used after the quarter's figure is released.
- Positions are decided on month-end information and earn the **next** month's return.
- Missing values are forward-filled for at most 6 months (CPI) and 4 months (rates and FX).

**A practical data note.** In 2025–26 the FRED series of the OECD Main Economic Indicators (`CPALTT01…`) were discontinued, and several country CPIs stopped updating between 2021 and 2025. A naive download silently removes the value signal for most currencies in recent years. The pipeline therefore uses a priority list of sources (BIS → OECD → FRED), splices them, and prints for each year how many currencies have all three signals (9 out of 9 from 2004 onwards).

---

## 3. Methodology

### 3.1 Excess returns

For currency $`k`$ against USD, with spot $`S_{k,t}`$ in USD per foreign unit and 3-month rates in % a year:

```math
rx_{k,t+1} = \ln S_{k,t+1} - \ln S_{k,t} + \frac{i^{*}_{k,t} - i^{US}_{t}}{1200}
```

This is the monthly return of a long position in the foreign currency, funded in dollars: the spot move plus the interest differential earned over the month (covered interest parity).

### 3.2 Signals

**Carry**: the forward discount, i.e. the interest differential.

```math
C_{k,t} = i^{*}_{k,t} - i^{US}_{t}
```

**Value**: the real exchange rate relative to its own 5-year moving average.

```math
q_{k,t} = \ln S_{k,t} + \ln P^{US}_{t} - \ln P^{*}_{k,t},
\qquad
V_{k,t} = -\left(q_{k,t} - \frac{1}{60}\sum_{j=0}^{59} q_{k,t-j}\right)
```

A high $`q`$ means the currency is expensive in real terms, so the sign is flipped: a high $`V`$ means **cheap**. Comparing each currency with its own history removes the level differences that PPP cannot explain (productivity, Balassa–Samuelson effects).

**Momentum**: the cumulative excess return over the past 12 months.

```math
M_{k,t} = \sum_{j=0}^{11} rx_{k,t-j}
```

### 3.3 Composite and portfolio

Each month each signal is standardised **across currencies**, so the three are comparable:

```math
z^{X}_{k,t} = \frac{X_{k,t} - \overline{X}_{t}}{\sigma_t(X)},
\qquad
\text{Score}_{k,t} = \tfrac{1}{3}\left(z^{C}_{k,t} + z^{V}_{k,t} + z^{M}_{k,t}\right)
```

A currency is ranked only when all three signals are available. Weights:

```math
w_{k,t} =
\begin{cases}
+\tfrac{1}{3} & \text{top 3 by Score} \\
-\tfrac{1}{3} & \text{bottom 3 by Score} \\
0 & \text{otherwise}
\end{cases}
\qquad
r^{p}_{t+1} = \sum_k w_{k,t}\, rx_{k,t+1} - c \sum_k |w_{k,t} - w_{k,t-1}|
```

with $`c = 3`$ bp per unit of turnover, a realistic cost for G10 forwards traded monthly.

The portfolio is **dollar-neutral** (the longs and shorts net to zero), so it bets on the relative ranking of currencies, not on the dollar.

### 3.4 Benchmarks

- **Carry, Value, Momentum**: the same top-3/bottom-3 portfolio built on one signal.
- **Old strategy (carry + momentum filter)**: carry ranks, but a long is kept only if its 3-month excess return is positive, and a short only if negative. Otherwise the slot is left in cash.

### 3.5 Evaluation

- Annualised Sharpe and Sortino ratios, maximum drawdown, skewness, worst month, hit rate, turnover.
- Returns in six **stress episodes**.
- **Factor regression** of the new strategy on the three single-signal portfolios, with Newey–West (HAC, 6 lags) standard errors:

```math
r^{new}_t = \alpha + \beta_C\, r^{C}_t + \beta_V\, r^{V}_t + \beta_M\, r^{M}_t + \varepsilon_t
```

- **Robustness**: number of currencies, value and momentum windows, signal weights, costs.

---

## 4. Results

### 4.1 How the signals relate

| Monthly return correlation | Carry | Value | Momentum |
|---|---:|---:|---:|
| Carry | 1.00 | 0.26 | 0.11 |
| Value | 0.26 | 1.00 | **−0.58** |
| Momentum | 0.11 | −0.58 | 1.00 |

The diversification exists, but between value and momentum: a currency that has fallen a lot is both cheap (long for value) and in a downtrend (short for momentum). The two signals largely cancel each other. Neither is negatively correlated with carry, which is what crash protection would need.

### 4.2 Stress episodes

| Episode | Carry | Old (carry + filter) | New (C + V + M) |
|---|---:|---:|---:|
| GFC carry crash (Aug–Dec 2008) | −26.7% | **−1.2%** | −25.6% |
| Euro debt crisis (May 2010–Jun 2012) | +5.1% | −5.5% | −1.3% |
| Taper tantrum (May–Aug 2013) | −9.6% | **−3.7%** | −8.7% |
| SNB floor removal / oil crash (Dec 2014–Mar 2015) | +0.9% | **+5.8%** | +4.2% |
| COVID shock (Feb–Apr 2020) | −5.5% | **+0.1%** | −6.5% |
| Fed hiking cycle (2022) | −2.2% | +1.5% | **+2.3%** |

![Stress episodes](figures/crisis_episodes.png)

The momentum **filter** protects in fast crashes because it reacts to the previous 3 months. The momentum **signal** in the composite looks back 12 months and has one third of the weight, so it reacts too late.

### 4.3 Factor exposure

| | New strategy | t-stat | Old strategy | t-stat |
|---|---:|---:|---:|---:|
| Alpha (% a year) | 0.11 | 0.21 | 0.83 | 0.65 |
| Carry beta | 0.77 | 21.5 | 0.35 | 5.1 |
| Momentum beta | 0.34 | 7.2 | 0.29 | 3.6 |
| Value beta | 0.37 | 8.7 | −0.02 | −0.3 |
| R² | **0.84** | | **0.22** | |

The new strategy is almost entirely explained by the three factor portfolios. That is not a flaw: it is the expected result for a composite of known premia, and it is cheap to run. But it should be presented as **smart beta**, not alpha.

### 4.4 Stability over time

![Rolling 36-month Sharpe](figures/rolling_sharpe.png)

- **2000–2008**: all carry-based strategies work.
- **2008–2011**: the filter (old strategy) dominates.
- **2012–2026**: the composite (new strategy) is steadier. The old strategy decays after 2015, when G10 rate differentials compressed and FX trends became choppy.

### 4.5 Robustness

| Variant | Sharpe |
|---|---:|
| Baseline (3 long/3 short, value 5y, momentum 12m, equal weights, 3 bp) | 0.33 |
| 2 long / 2 short | 0.25 |
| 4 long / 4 short | 0.40 |
| Value window 3 years | 0.32 |
| Value window 10 years | 0.41 |
| Momentum 3 months | 0.23 |
| Momentum 6 months | 0.20 |
| Weights 50% carry / 25% value / 25% momentum | 0.35 |
| Carry + value only | 0.41 |
| Costs 0 bp | 0.35 |
| Costs 10 bp | 0.28 |

The result is not a lucky parameter choice. Broader portfolios and slower value help. Momentum in the ranking does not.

---

## 5. Current positions (signals at end-November 2026, held in December)

| Currency | Carry (pp) | Value (real FX gap) | 12m momentum | Composite z | Position |
|---|---:|---:|---:|---:|---|
| AUD | +0.68 | +1.5% | +1.3% | +0.86 | **Long** |
| NOK | +0.66 | −3.1% | +3.4% | +0.74 | **Long** |
| NZD | −0.87 | +10.6% | −6.7% | +0.48 | **Long** |
| GBP | −0.23 | −1.1% | −1.7% | +0.31 | – |
| CAD | −1.67 | +3.4% | −3.8% | +0.11 | – |
| JPY | −2.44 | +7.1% | −4.7% | +0.09 | – |
| EUR | −1.57 | +0.4% | −8.2% | −0.35 | **Short** |
| SEK | −2.09 | −1.3% | −10.7% | −0.74 | **Short** |
| CHF | −4.16 | −9.6% | −8.6% | −1.50 | **Short** |

Reading: long the commodity bloc (AUD, NOK) and a cheap NZD; short the low-yielding European currencies, with CHF the strongest short (lowest rate, most expensive in real terms, weak momentum).

---

## 6. Limitations and next steps

- **3-month interbank rates** are a proxy for forward-implied carry. True forward points would include cross-currency basis.
- **CPI-based value** is a crude PPP measure. A behavioural equilibrium exchange rate (BEER), using terms of trade and productivity, would be a natural upgrade.
- **Next step**: combine both remedies, using the composite for the ranking and a 3-month momentum or volatility filter as a crash overlay. The evidence above suggests the two are complementary.

---

## 7. How to run

1. Open the notebook in Colab with the badge at the top.
2. Get a free API key from [FRED](https://fred.stlouisfed.org/docs/api/api_key.html) and add it in **Colab Secrets** as `FRED_API_KEY`. Never paste it into the notebook.
3. Run all cells. Downloads are cached in `data_cache/`.

```
├── notebooks/fx_carry_value_momentum.ipynb   # full analysis with outputs
├── src/fx_cvm.py                             # data pipeline, signals, backtest, statistics
├── figures/                                  # charts used in this README
└── requirements.txt
```

---

## References

- Asness, C., Moskowitz, T. and Pedersen, L. (2013). *Value and Momentum Everywhere*. Journal of Finance.
- Burnside, C., Eichenbaum, M. and Rebelo, S. (2011). *Carry Trade and Momentum in Currency Markets*. Annual Review of Financial Economics.
- Brunnermeier, M., Nagel, S. and Pedersen, L. (2008). *Carry Trades and Currency Crashes*. NBER Macroeconomics Annual.
- Kroencke, T., Schindler, F. and Schrimpf, A. (2014). *International Diversification Benefits with Foreign Exchange Investment Styles*. Review of Finance.
- Lustig, H., Roussanov, N. and Verdelhan, A. (2011). *Common Risk Factors in Currency Markets*. Review of Financial Studies.
- Menkhoff, L., Sarno, L., Schmeling, M. and Schrimpf, A. (2012). *Currency Momentum Strategies*. Journal of Financial Economics.

---

*Part of my portfolio of systematic macro strategies. See also the [Macro Strategy Monitor](https://gabsmm18.github.io/Macro-Strategy-Monitor/), which tracks all strategies weekly.*

Mattia Mariani · MSc Applied Economics and Finance, Copenhagen Business School · mattia.mariani02@gmail.com
