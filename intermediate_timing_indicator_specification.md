# Specification: Intermediate Timing Indicator (NYSE TICK High/Low Band Model)

## 1. Purpose & Scope

* **Objective:** Provide an intermediate-term (multi-week to multi-month) market regime filter for portfolio-level risk posture and capital deployment.

* **Role in Decision Process:** Contextual overlay—not a standalone mechanical entry or exit system. Designed to be evaluated alongside weekly/daily price structure, momentum (e.g., 3/10 oscillator), breadth, and sentiment before drilling down to shorter-term trade triggers.

* **Update Cadence:** Calculated on daily regular-session data; reviewed periodically (weekly or monthly) to track regime shifts rather than day-to-day swings.

## 2. Data Inputs & Normalization Considerations

* **Primary Series:** Daily Regular Trading Hours (9:30 AM – 4:00 PM ET) **NYSE TICK** (`High`, `Low`, and `Close`).

* **Vendor & Structural Era Drift:**
  * *Vendor Variance:* Because NYSE TICK is computed by each data provider rather than transmitted directly by the exchange, absolute daily high/low values vary across platforms (e.g., TradeStation vs. CQG vs. retail feeds).
  * *Multi-Year Regime Drift:* Raw NYSE TICK ranges also expand structurally over decades due to changing listed-issue counts, ETFs, and algorithmic program baskets (e.g., $\pm 400$ extremes in the mid-1990s vs. $\pm 1{,}000+$ swings in modern markets).
  * *Implication:* Fixed integer spread thresholds do not hold universally across different vendors or multi-year eras. Any quantified thresholds should either be calibrated to a single consistent feed and periodically reviewed, or expressed in relative terms (such as rolling lookbacks).

* **Data Hygiene:** Exclude shortened holiday sessions or corrupted prints (e.g., zero-value bars or unadjusted opening-bell auction spikes if the vendor feed includes them).

## 3. Confirmed Core Construction

*(Derived directly from LBRGroup's 2009 LA Traders Expo slide deck and 2019 StockCharts presentations)*

| Component | Definition | Role |
| :--- | :--- | :--- |
| **Upper Band** | 10-day Simple Moving Average of Daily NYSE TICK **Highs** | Tracks rolling upside intraday buying extremes |
| **Lower Band** | 10-day Simple Moving Average of Daily NYSE TICK **Lows** | Tracks rolling downside intraday selling extremes *(noted as usable standalone as an oscillator)* |
| **Closing TICK Line** | 5-day Simple Moving Average of Daily NYSE TICK **Closes** | Tracks short-term overbought/oversold tone and breadth thrusts; closely mirrors a short-term breadth oscillator |

## 4. Proposed Red/Green Regime Logic *(To Be Confirmed)*

*(Derived from periodic chart commentary; exact shading mechanics to be validated)*

* **Primary Gauge — Band Spread (Width):** `Upper Band minus Lower Band`, measuring volatility contraction (complacency) vs. expansion (fear/washout).

### Red Zone — Market Vulnerable / Cautionary Regime
* **Condition:** The **Band Spread** compresses into a historically narrow range (the Upper Band and Lower Band squish together).
* **Market Meaning:** Volatility contraction and complacency typical of maturing advances and vulnerable market tops. Signals a cautionary, risk-reduction, or short-side bias for portfolio management.
* **Key Rule:** Triggering a vulnerable/red regime does **not** require deeply oversold momentum or a breakdown in the 5-day Closing TICK line.

### Green Zone — Intermediate Portfolio Buying Opportunity
* **Condition:** The **Band Spread** expands dramatically into a historically wide extreme, reflecting severe two-sided intraday TICK swings (fear and forced liquidation paired with sharp reflex bounces).
* **Lower-Band Asymmetry Note:** Because major intermediate bottoms are heavily driven by downside washouts—and because the **Lower Band (TICK lows)** has been highlighted as the single most informative envelope line on its own—it is worth confirming whether a true Green Zone depends purely on total symmetric band width or requires the **Lower Band** specifically to breach an extreme downside level.
* **High-Conviction Confluence:** Strongest intermediate buying signals occur when wide band expansion aligns with the **5-day Closing TICK Line** pulling down to an oversold extreme and washed-out breadth.
* **Market Meaning:** Rare, multi-week to multi-month portfolio accumulation window historically associated with major intermediate bottoms.

### Neutral / Transitional Regime
* **Condition:** The Band Spread sits between the narrow Red contraction area and the wide Green expansion area.
* **Market Meaning:** No extreme intermediate timing edge from the TICK envelope; rely on primary price structure and shorter-term momentum setups.

### Calibration Options
* **Option A (Visual / Discretionary):** Plot the bands cleanly without hard-coded shading triggers, reading contraction and expansion visually as an environmental backdrop.
* **Option B (Adaptive Relative Thresholds):** Apply a rolling lookback (e.g., 1- to 2-year percentile rank of the Band Spread) to shade extreme narrow (Red) and extreme wide (Green) regimes consistently across data vendors.
* **Option C (Fixed Vendor Calibration):** Use fixed spread levels calibrated directly to a specific historical TICK feed.

## 5. Documented Companion Filters

Rather than operating in isolation, this TICK model is designed to be reviewed alongside the broader intermediate-term checklist documented across your talks and articles:

* **Breadth:** 10-day SMA of NYSE closing breadth (Advance/Decline) to confirm washout lows and breadth thrusts.
* **Sentiment:** 5-day SMA of the CBOE equity put/call ratio, alongside AAII and Investors Intelligence sentiment readings.
* **Internal Volume/Pressure:** Nasdaq TRIN *(using Nasdaq rather than NYSE TRIN to avoid distortion from single high-volume NYSE issues)*.

## 6. Chart Presentation

* **Main Indicator Sub-Panel:**
  * Plot the **Upper Band** (blue) and **Lower Band** (red) around a zero reference line, with the **5-day Closing TICK Line** plotted inside the envelope.
  * Optional background plot of daily NYSE TICK High/Low bars.
  * Apply **Red shading** during narrow-band contraction periods and **Green shading** during wide-band expansion extremes (if using automated zone shading).
* **Companion Spread Panel (Optional):**
  * Plot **Band Spread** as a single line or histogram so regime compression and expansion are readable at a glance regardless of chart scaling.

## 7. Quick Review Questions

1. **Core Parameters:** Are you still using a **10-day MA of TICK highs/lows** and a **5-day MA of closing TICK**—and are they **Simple (SMA)** or **Exponential (EMA)**?
2. **Red/Green Zones:** Are your **Red (vulnerable)** and **Green (buy)** zones driven by a specific spread formula on your chart, or are they a visual read of band contraction vs. expansion?
3. **Green Zone Confirmation:** Does a true **Green buy zone** require the **5-day closing TICK** or the **lower TICK-lows band** specifically to hit an oversold extreme, or is extreme band widening alone sufficient?