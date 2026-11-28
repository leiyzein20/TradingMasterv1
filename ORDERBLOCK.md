# XAU Order Block — HTF zones, LTF entries

A TradingView **Pine Script v6 indicator** for XAUUSD. It marks order blocks,
fair value gaps and market structure on a **higher timeframe** (default 15
minutes), then looks for entries on your **chart timeframe** (default 1 minute
or lower).

**Script:** [`xau_order_block.pine`](xau_order_block.pine)

> Everything this script draws is a **study and backtesting aid**. It is not a
> recommendation, not financial advice, and no win rate is claimed anywhere.
> See [Honest limits](#honest-limits) before you risk money on it.

---

## Quick start

1. Paste the script into the Pine Editor and add it to an **XAUUSD** chart.
2. Set the chart to **1 minute**. Zones are drawn on every timeframe, but the
   BUY/SELL arrows only appear at or below the limit in *Entry Signals*.
3. Open settings and check three things:
   - **Sessions (PHT)** — the killzones are set for **winter** (US standard
     time). During US daylight saving, move both **one hour earlier**.
   - **Risk & Targets** — your real account size and risk %.
   - **Higher Timeframe** — 15 minutes is the course's core model
     (H4/H1 for bias, M15 for the zone, M1 for the trigger).
4. Hover anything on the chart. Every box, line and arrow carries a tooltip
   that explains itself in plain English.

---

## What gets drawn

| Drawing | Meaning |
|---|---|
| **Light gray box** | Order block: the last opposite-close HTF candle before a move that left a gap **and** broke structure. Drawn wick to wick. |
| **Dashed line inside it** | The 50% "mean threshold" of the box. |
| **Pink box** | Fair value gap: candle 1's high below candle 3's low (or the mirror), at least 0.25 × ATR(14) tall. |
| **Dotted line + "BOS"** | A body close beyond a swing **with** the trend — continuation. |
| **Dotted line + "MSS"** | A body close beyond a swing **against** the trend — the trend may be turning. |
| **Green "BUY" / red "SELL"** | A signal. The tooltip holds the whole trade plan. |
| **White / red / green lines** | Entry, stop and targets, ~20 candles wide. They disappear when price reaches the stop or the furthest target. |
| **Top-right table** | HTF trend, current session, number of live order blocks, whether signals are active. |

### How a zone dies

| State | Trigger | What you see |
|---|---|---|
| **Mitigated** | First touch, by wick or body | Stops extending, fades. Used up — one trade per zone. |
| **Invalidated** | A **body** close beyond the far edge | Outline only, or deleted (your choice). |
| **Expired** | Never touched, and the trading day ended (06:00 PHT) | Stops extending at the day boundary. |

---

## The rule set

The source videos contradict each other on nearly every detail, so this script
fixes **one** explicit set of rules, which is what makes it testable:

- **A break is a body close.** A wick through a swing is a *liquidity sweep*,
  not a break. Without this, "break" and "sweep" mean the same thing.
- **Swings are fractals.** A swing high is strictly above *N* candles on both
  sides (default 5). Confirmed *N* candles late, which is why it cannot repaint.
- **A gap must be at least 0.25 × ATR(14)** of its own timeframe. On gold a
  $0.20 gap on the 1-minute chart is smaller than a news spread spike.
- **An order block needs all three:** an opposite-close candle, displacement
  that leaves a qualifying gap, and a body-close BOS or MSS.
- **Order blocks are drawn wick to wick**, and the mean threshold is 50% of
  that full range (not 50% of the body).
- **First tap only**, one signal per zone.
- **Stops are measured in dollars**, never "pips" — brokers disagree on what a
  gold pip is. Default buffer $0.40, about two raw spreads.
- **Lots = (equity × risk %) ÷ (stop in $ × 100)**, always rounded **down**.
  One lot is 100 oz, so $1 of price is $100 per lot.

### Where the script deliberately offers a choice

| Setting | Why it is a switch, not a rule |
|---|---|
| **Merge the OB candle up to the gap ("B-case")** | Two schools of thought draw the box differently when small candles sit between the opposite-close candle and the gap. Off by default; test both. |
| **Invalidated by HTF or chart close** | A 15-minute zone killed by a 15-minute body close is the faithful reading. Chart closes react sooner and kill more zones. |
| **Any one / Both confirmations** | Whether an inversion gap alone is enough, or it must come with a structure shift. |

---

## Sessions, in Philippine Time

The Philippines is UTC+8 with no daylight saving, so it is the London and New
York clocks that move.

| Window | PHT winter | PHT summer (US DST) |
|---|---|---|
| Asian range | 09:00–13:00 | 08:00–12:00 |
| **London killzone** | **15:00–18:00** | **14:00–17:00** |
| **New York AM killzone** | **20:00–23:00** | **19:00–22:00** |
| Rollover — no signals | 06:00–07:00 | 05:00–06:00 |

US data at 8:30am New York lands at **21:30 PHT in winter**, inside the New
York AM window. The LBMA auctions are at 18:30 and 23:00 PHT in winter.

---

## Non-repainting

Every higher-timeframe value is read as `expr[1]` through `request.security`
with `barmerge.lookahead_off`. `lookahead_off` alone still lets the *developing*
HTF candle update while it forms; the `[1]` is what makes it safe, because it
returns only the **last closed** HTF candle. Signals additionally require
`barstate.isconfirmed`, so an arrow is printed on a closed candle and never
flickers intrabar.

The one deliberate exception is the **first-touch** test, which uses the live
candle's high and low. That cannot repaint: a high only rises and a low only
falls, so once a zone is touched it stays touched.

---

## Honest limits

- **No peer-reviewed study** tests order blocks or fair value gaps.
- The best self-published **placebo tests** — real zones against random zones
  of the same size, direction and distance — found no edge: about **−0.87
  percentage points** across 23 order-block estimates, and **−0.04** pooled
  across 14 fair-value-gap measurements. Gold was not among the instruments.
- A widely-cited **100-order-block backtest** (43% wins at 1:2) is **not
  statistically distinguishable from breakeven** before costs (one-sided
  p ≈ 0.054).
- Support and resistance is the best-supported chart concept, and that support
  is modest: about a **4–5 percentage point** edge over arbitrary levels in
  Osler's 1996–98 FX data, profitability untested. **96%** of those levels
  ended in 0 or 5, so any real effect at a zone may come from round numbers
  rather than from the zone candle.
- What *is* well supported: **stop orders cluster** around round numbers and
  accelerate price when triggered (Osler, NY Fed), and stop-triggering by banks
  has been **fined** — £1.1bn by the FCA in 2014, $920m from JPMorgan over
  precious-metals spoofing in 2020.
- About **7 in 10** retail CFD accounts lose money, and only about **7%** of
  prop-challenge buyers ever receive a payout.

So the definition alone is not an edge. Any edge has to come from the context
filters, the execution and the risk control — and you have to verify that
yourself, on gold, with your own costs, out of sample, at small size.

**Breakeven win rates, before costs:** 50% at 1R, 33.3% at 2R, 25% at 3R.
On a $2 stop, $0.21 per ounce of spread plus commission is already 0.10R.

---

## Testing it properly

1. Log **every valid setup, including the ones you did not get filled on**, and
   compare entry models by expectancy **per setup**, not per fill. Trades that
   never retrace to the 50% line are often the strongest reactions.
2. Record **MFE and MAE** on every trade so you can test other exits later
   without re-running the sample.
3. 100 trades is a **floor**, not a sample size. At a 43% win rate the
   confidence interval still straddles breakeven.
4. Change **one** rule per test period. The "Any one / Both" and "B-case"
   switches exist so you can do exactly that.
