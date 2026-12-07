# 🟡 GOLD FLOWMAP PRO
### Bookmap-Style Volume & Order Flow Heatmap for TradingView

<p align="center">

**A Professional Gold Market Analysis Indicator Built with Pine Script v6**

Visualize estimated buying pressure, selling pressure, volume concentration, delta, and critical market profile levels — all within TradingView.

</p>

---

## ◈ Overview

**Gold FlowMap Pro** is an advanced TradingView indicator designed to bring a Bookmap-inspired heatmap experience directly to your charts.

Developed using **Pine Script v6**, this indicator analyzes price action, volume distribution, and lower-timeframe intrabar activity to estimate buying and selling pressure across different price levels.

It combines volume profiling, directional pressure analysis, absorption-style signals, and market activity visualization into one integrated charting tool.

> **Important:** This indicator uses chart-based order-flow approximations. It does not access the complete historical Level-2 order book and should not be considered a replacement for genuine order-book or footprint data.

---

## ◈ Key Features

| Feature | Description |
|---|---|
| 🔥 Volume Heatmap | Visualizes estimated volume concentration across price levels. |
| 🟢 Buy Pressure | Estimates buying activity using candle and intrabar data. |
| 🔴 Sell Pressure | Estimates selling activity using candle and intrabar data. |
| 📊 Delta Analysis | Measures the difference between estimated buying and selling volume. |
| 🎯 Point of Control | Identifies the highest-volume price bin. |
| 📈 Value Area | Calculates Value Area High (VAH) and Value Area Low (VAL). |
| ⚡ Absorption Proxies | Highlights high-activity candles with directional pressure and wick conditions. |
| 🔵 HVN/LVN Proxies | Marks unusually high or low activity relative to rolling average volume. |
| 🕯️ Pressure Candles | Colors candles according to estimated directional pressure. |
| 📉 Delta Ribbon | Displays normalized delta as a histogram in a separate pane. |
| 📋 Statistics Panel | Displays live pressure, buy volume, sell volume, delta, and activity information. |
| 🔔 Custom Alerts | Provides alerts for pressure, absorption-style signals, and high-activity conditions. |

---

## ◈ Technical Specifications

| Specification | Details |
|---|---|
| Indicator Name | Gold FlowMap Pro |
| Short Title | Gold FlowMap Pro |
| Language | Pine Script |
| Version | Pine Script v6 |
| Platform | TradingView |
| Indicator Type | Overlay Indicator |
| Primary Market | Gold |
| Supported Symbols | XAUUSD, GC, MGC (subject to available chart data) |
| Maximum Heatmap Boxes | 500 |
| Maximum Lines | 100 |
| Maximum Labels | 100 |

---

## ◈ Core Modules

### 01. Volume Heatmap Engine

The heatmap engine distributes estimated buying and selling volume across multiple price bins.

Instead of assigning an entire candle's volume to its closing price, the script distributes the estimated volume evenly across the price bins intersecting the candle's range.

**Available Heatmap Modes:**

- Total Volume
- Buy Volume
- Sell Volume
- Delta Magnitude

Additional intensity control:

- Linear Intensity
- Logarithmic Intensity

The heatmap uses a configurable lookback period, number of price bins, and visual width.

### 02. Buying & Selling Pressure

The indicator estimates directional pressure using candle structure.

It combines:

- Close-location pressure (65%)
- Candle-body pressure (35%)

The estimated pressure is normalized between -1 and +1.

The resulting calculations provide:

- Estimated Buy Volume
- Estimated Sell Volume
- Estimated Delta Volume

When lower-timeframe data is available, the indicator can aggregate intrabar pressure instead of relying solely on the chart candle estimate.

### 03. Delta Analysis

Delta represents the difference between estimated buying and selling volume.

**Formula:**

`Delta = Buy Volume - Sell Volume`

Normalized Delta:

`Delta Ratio = Delta / Total Volume`

The delta ribbon displays positive and negative pressure using separate histogram colors.

Strong pressure thresholds can also be configured.

### 04. Volume Profile Levels

Gold FlowMap Pro identifies three important volume-profile reference levels.

| Level | Meaning |
|---|---|
| POC | Point of Control — highest-volume price bin. |
| VAH | Value Area High — upper boundary of the calculated value area. |
| VAL | Value Area Low — lower boundary of the calculated value area. |

The default value area is 70% of the estimated profile volume.

These levels help visualize areas of concentrated trading activity.

### 05. Absorption-Style Zones

The indicator identifies potential absorption-style conditions by combining:

- Above-average volume activity.
- Strong directional delta.
- Candle wick-to-range ratio.

**Buy Absorption Proxy:**

High activity + positive delta + sufficiently large lower wick.

**Sell Absorption Proxy:**

High activity + negative delta + sufficiently large upper wick.

The indicator highlights these conditions using chart backgrounds and ABS markers.

These are analytical proxies, not confirmation of actual institutional absorption or guaranteed reversals.

### 06. HVN / LVN Activity Proxies

The script includes high- and low-activity markers.

- HVN Proxy: Current volume exceeds the rolling average multiplied by the configured HVN threshold.
- LVN Proxy: Current volume falls below the rolling average multiplied by the configured LVN threshold.

These markers are rolling bar-volume comparisons, not actual high-volume or low-volume nodes calculated from individual profile bins.

---

## ◈ Configuration & Settings

The indicator provides four main configuration groups.

### 1. Core Heatmap

| Parameter | Default | Range |
|---|---:|---|
| Profile Lookback Bars | 120 | 20–500 |
| Price Bins | 48 | 12–120 |
| Heatmap Width | 36 | 10–100 |
| Pressure Source | Intrabar when available | Two modes |
| Lower Timeframe | 1 Minute | User configurable |
| Heatmap Intensity | Total Volume | Four modes |
| Logarithmic Intensity | Disabled | On / Off |

### 2. Profile Levels

| Parameter | Default |
|---|---:|
| Show POC | Enabled |
| Show Value Area | Enabled |
| Value Area Percentage | 70% |
| Show HVN/LVN Markers | Enabled |
| HVN Threshold | 1.50× |
| LVN Threshold | 0.35× |

### 3. Flow Signals

| Parameter | Default |
|---|---:|
| Show Absorption-Style Zones | Enabled |
| Zone Reference Lookback | 30 |
| Absorption Volume Factor | 1.80× |
| Wick/Range Factor | 0.45 |
| Strong Delta Threshold | 0.60 |
| Show Pressure Markers | Enabled |

### 4. Display

| Parameter | Default |
|---|---|
| Candle Pressure Tint | Enabled |
| Delta Ribbon | Enabled |
| Profile Labels | Enabled |
| Statistics Table | Enabled |
| Color Theme | Professional Dark |

**Available Themes:**
- Professional Dark
- Classic Green/Red

---

## ◈ Statistics Dashboard

The built-in statistics panel displays eight rows of information:

| Metric | Description |
|---|---|
| Pressure | Normalized directional pressure in percentage. |
| Buy Volume | Estimated buying volume. |
| Sell Volume | Estimated selling volume. |
| Delta | Estimated net volume difference. |
| Activity | High or Normal activity status. |
| Source | Selected pressure source. |
| Warning | Indicates that the indicator does not use true Level-2 data. |

---

## ◈ TradingView Alerts

Gold FlowMap Pro includes five alert conditions.

| Alert | Trigger |
|---|---|
| Strong Buying Pressure | Delta crosses above the positive threshold. |
| Strong Selling Pressure | Delta crosses below the negative threshold. |
| Buy Absorption Proxy | Buy absorption-style condition is detected. |
| Sell Absorption Proxy | Sell absorption-style condition is detected. |
| High Activity Node Proxy | Volume exceeds the configured rolling threshold. |

Alerts can be configured through TradingView's alert interface.

---

## ◈ Installation Guide

Follow these steps to install Gold FlowMap Pro.

**Step 1 — Open TradingView**

Visit [TradingView](https://www.tradingview.com/) and open your preferred gold chart.

**Step 2 — Open Pine Editor**

Navigate to the Pine Editor at the bottom of the chart.

**Step 3 — Import the Script**

Open the `gold_bookmap_style_heatmap.pine` file and copy its complete source code.

**Step 4 — Paste the Code**

Paste the code into TradingView's Pine Editor.

**Step 5 — Save the Indicator**

Save the script using the name:

`Gold FlowMap Pro`

**Step 6 — Add to Chart**

Click **Add to chart** to display the indicator.

**Step 7 — Configure Settings**

Adjust the lookback, price bins, lower timeframe, heatmap mode, and visual settings according to your analysis requirements.

---

## ◈ Recommended Starting Configuration

The following configuration reflects the indicator's built-in defaults.

| Setting | Suggested Starting Value |
|---|---|
| Market | COMEX Gold Futures (GC) |
| Lower Timeframe | 1 Minute |
| Lookback | 120 Bars |
| Price Bins | 48 |
| Heatmap Width | 36 Bars |
| Heatmap Mode | Total Volume |
| Value Area | 70% |
| Color Theme | Professional Dark |
| Delta Threshold | 0.60 |

**Data Quality Recommendation:**

For more meaningful volume analysis, use COMEX GC or MGC futures data with reliable exchange volume.

Spot XAUUSD volume is generally broker-specific tick volume and may not represent consolidated market-wide trading volume.

---

## ◈ Important Limitations

Gold FlowMap Pro is a chart-based estimation tool, not a genuine order-book data visualization system.

Pine Script indicators do not receive the complete historical Level-2 order book.

Consequently, this indicator cannot directly identify:

- Actual resting limit orders.
- Historical order-book depth.
- Queue positions.
- Order cancellations.
- Spoofing activity.
- Verified institutional order execution.
- Genuine bid/ask traded-volume footprint.

Its buying and selling pressure calculations are estimated from OHLCV candle structure and lower-timeframe intrabars.

**Always interpret the heatmap, delta, absorption-style zones, and activity markers as analytical approximations rather than verified order-flow events.**

---

## ◈ Project Structure

```text
GOLD-FLOWMAP-PRO/
│
├── gold_bookmap_style_heatmap.pine
│
└── README.md
```

---

## ◈ Development & Technology

**Built With:**

- Pine Script v6
- TradingView Charting Platform
- Pine Script Arrays
- Lower-Timeframe Data Requests
- Volume Profile Calculations
- Chart Drawing Objects
- Technical Analysis Functions

**Core Programming Concepts:**

- Custom Functions
- Array Management
- Conditional Logic
- Loop-Based Calculations
- Mathematical Normalization
- Dynamic Chart Visualization
- Alert Conditions

---

## ◈ Disclaimer

Gold FlowMap Pro is an educational and technical market-analysis indicator.

It does not provide financial advice, investment recommendations, or guaranteed trading signals.

The indicator does not guarantee market direction, profitability, or reversal identification.

Trading gold and other financial instruments involves substantial risk. Always perform independent analysis, validate indicator behavior using historical replay, and practice with a demo account before considering live execution.

---

## ◈ License & Usage

This project contains a Pine Script v6 indicator developed for TradingView chart analysis.

No specific open-source license is declared in the supplied source file. Usage, modification, and redistribution permissions should therefore be established by the project owner before publishing or distributing the code.

---

<p align="center">

### GOLD FLOWMAP PRO

**READ THE FLOW. UNDERSTAND THE PRESSURE. ANALYZE THE MARKET.**

Built for advanced gold-market visualization.

**Powered by Pine Script v6**

</p>
