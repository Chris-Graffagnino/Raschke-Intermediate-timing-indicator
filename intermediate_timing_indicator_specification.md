# Specification: Intermediate Timing Indicator (NYSE TICK High/Low Band Model)

## 1. Purpose & Scope
* **Objective:** Provide an intermediate-term (multi-week to multi-month) market regime filter for portfolio-level risk posture and capital deployment.
* **Role in Decision Process:** Contextual overlay—not a standalone mechanical entry or exit system. Designed to be evaluated alongside weekly/daily price structure, momentum (e.g., 3/10 oscillator), breadth, and sentiment before drilling down to shorter-term trade triggers.
* **Update Cadence:** Calculated on daily regular-session data; reviewed periodically (weekly or monthly) to track regime shifts rather than day-to-day swings.

---

## 2. Data Inputs & Feed Considerations
* **Primary Series:** Daily Regular Trading Hours (9:30 AM – 4:00 PM ET) **NYSE TICK** (`High`, `Low`, and `Close`).
* **Vendor Normalization Note:** Because NYSE TICK is computed by each data provider rather than transmitted directly by the exchange, absolute daily high/low values vary across platforms (e.g., TradeStation vs. CQG vs. retail feeds). Accordingly, zone thresholds should either be calibrated to a single consistent data vendor or expressed in relative terms (such as rolling lookback percentiles) rather than hard-coded universal TICK integers.
* **Data Hygiene:** Exclude shortened holiday sessions or corrupted prints (e.g., zero-value bars or unadjusted opening-bell auction spikes if the vendor feed includes them).
* **Optional Confirmation Series:** Daily NYSE Advance/Decline (net advancing minus declining issues or A/D ratio) tracked alongside the TICK model to confirm major washout lows.

---

## 3. Core Components

| Component | Definition | Role |
| :--- | :--- | :--- |
| **Upper Band** | 10-day Simple Moving Average of Daily NYSE TICK **Highs** | Tracks rolling upside intraday buying extremes |
| **Lower Band** | 10-day Simple Moving Average of Daily NYSE TICK **Lows** | Tracks rolling downside intraday selling extremes *(also usable standalone as an oscillator)* |
| **Closing TICK Line** | 5-day Simple Moving Average of Daily NYSE TICK **Closes** | Tracks short-term overbought/oversold tone and breadth thrusts; closely mirrors a short-term breadth oscillator |
| **Band Spread (Width)** | Upper Band minus Lower Band | Primary regime gauge measuring contraction (complacency) vs. expansion (fear/volatility washout) |

---

## 4. Regime Logic (Red vs. Green Zones)

### Red Zone — Market Vulnerable / Cautionary Regime
* **Condition:** The **Band Spread** compresses into a historically narrow range (the Upper Band and Lower Band squish together).
* **Market Meaning:** Volatility contraction and complacency typical of maturing advances and vulnerable market tops. Signals a cautionary, risk-reduction, or short-side bias for portfolio management.
* **Key Rule:** Triggering a vulnerable/red regime does **not** require deeply oversold momentum or a breakdown in the 5-day Closing TICK line.

### Green Zone — Intermediate Portfolio Buying Opportunity
* **Condition:** The **Band Spread** expands dramatically into a historically wide extreme, reflecting severe two-sided intraday TICK swings (fear and forced liquidation paired with sharp reflex bounces).
* **High-Conviction Confluence:** Strongest intermediate buying signals occur when wide band expansion aligns with:
  1. The **5-day Closing TICK Line** pulling down to an oversold extreme, and
  2. Washed-out **Advance/Decline** breadth extremes.
* **Market Meaning:** Rare, multi-week to multi-month portfolio accumulation window historically associated with major intermediate bottoms.

### Neutral / Transitional Regime
* **Condition:** The Band Spread sits between the Red contraction threshold and the Green expansion threshold.
* **Market Meaning:** No extreme intermediate timing edge from the TICK envelope; rely on primary price structure and shorter-term momentum setups.

### Proposed Threshold Calibration *(Pending Review)*
Because visual chart zoom can distort how "narrow" or "wide" the bands appear, the proposed implementation quantifies the Red and Green thresholds using one of two methods:
* **Option A (Adaptive / Vendor-Agnostic):** Rolling percentile rank of the Band Spread over a 252-day to 504-day (1- to 2-year) lookback—for example, **Red Zone** at or below the 15th–20th percentile, and **Green Zone** at or above the 90th–95th percentile.
* **Option B (Fixed Vendor Calibration):** Fixed spread levels calibrated directly to a specific historical TICK feed (e.g., identifying the exact historical spread values corresponding to prior major tops and bottoms on that feed).

---

## 5. Chart Presentation
* **Main Indicator Sub-Panel:**
  * Plot the **Upper Band** (blue) and **Lower Band** (red) around a zero reference line, with the **5-day Closing TICK Line** plotted inside the envelope.
  * Optional background plot of daily NYSE TICK High/Low bars.
  * Apply **Red shading** between the bands (or on the panel background) during Red Zone contraction periods and **Green shading** during Green Zone expansion extremes.
* **Companion Spread Panel (Optional):**
  * Plot **Band Spread** as a single line or histogram with horizontal reference lines marking the Red (narrow) and Green (wide) thresholds so regime distance is readable at a glance regardless of chart scaling.

---

## 6. Review Questions to Confirm Before Implementation
1. **Moving Average Type & Lengths:** Does your current version still use a **10-period moving average** for TICK highs/lows and a **5-period moving average** for closing TICK, and are they **Simple (SMA)** or **Exponential (EMA)**?
2. **Red/Green Zone Measurement:** Are your Red and Green zones strictly visual/discretionary based on band width, calibrated to fixed spread numbers on your data feed, or computed via a rolling lookback/percentile?
3. **Green Zone Requirement:** To qualify as a true Green "portfolio buying opportunity," must the **5-day Closing TICK** (or the **Lower Band** alone) also hit a specific downside threshold, or is extreme total spread expansion enough?
4. **Regime Persistence:** Once a Red (vulnerable) signal triggers, do you treat the portfolio regime as remaining cautionary/vulnerable until a genuine Green washout occurs, or does it reset to neutral as soon as the bands widen out of the narrowest zone?
5. **Advance/Decline Role:** Is Advance/Decline breadth calculated directly inside the indicator formula, or reviewed on a separate chart for manual confirmation?
6. **Intraday Print Filtering:** Does your daily NYSE TICK series use the full 9:30 AM – 4:00 PM regular session including the opening/closing minutes, or do you trim opening/closing spikes?