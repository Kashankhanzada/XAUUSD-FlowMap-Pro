<div align="center">

Gold FlowMap Pro

A professional, Bookmap-inspired order-flow heatmap for TradingView










































Volume concentration. Directional pressure. Delta context. Value-area structure.

Quick Start · Features · How It Works · Limitations

</div>




[!WARNING]
Data reality: Gold FlowMap Pro is a chart-based order-flow approximation. It is not a true Level-2 order-book heatmap. Pine Script indicators do not receive the complete historical order book required to reconstruct every resting bid, ask, cancellation, queue position, or liquidity movement.

Project Snapshot

Area
Details
Platform
TradingView Pine Editor
Script version
Pine Script v6
Primary market
COMEX Gold futures (GC, MGC)
Analysis
Volume-at-price, pressure, delta, value area, activity, absorption proxies
Best use
Replay, research, paper trading, market-structure study
True Level-2 data
Not available to standard Pine indicators




Table of Contents

•
Features

•
Quick Start

•
Requirements

•
Installation in TradingView

•
Recommended Starting Setup

•
How the Indicator Works

•
Input Guide

•
Reading the Display

•
Alerts

•
Performance and Tuning

•
Limitations

•
Data and Symbol Guidance

•
Validation Workflow

•
GitHub Upload Workflow

•
Disclaimer

Features

•
Bookmap-inspired price/volume heatmap

•
Rolling volume-at-price profile

•
Total-volume, buy-volume, sell-volume, and delta-magnitude display modes

•
Lower-timeframe intrabar pressure analysis when available

•
Candle-based pressure fallback

•
Estimated buy volume and sell volume

•
Normalized delta ratio

•
Point of Control (POC)

•
Value Area High (VAH)

•
Value Area Low (VAL)

•
Configurable value-area percentage

•
High-Volume Node and Low-Volume Node activity proxies

•
Absorption-style zone detection

•
Strong buying and selling pressure markers

•
Candle tinting based on directional pressure

•
Optional delta ribbon in the indicator pane

•
Logarithmic heatmap intensity scaling

•
Statistics table with current pressure and volume information

•
Alert conditions for pressure, absorption, and high activity

•
Configurable professional dark and classic green/red themes

Files

Plain Text


.
├── gold_bookmap_style_heatmap.pine
└── README.md



Quick Start

1.
Download gold_bookmap_style_heatmap.pine.

2.
Open a GC or MGC chart in TradingView.

3.
Paste the script into Pine Editor and click Add to chart.

4.
Start with a 5-minute chart, a 1-minute lower timeframe, 120 lookback bars, and 48 bins.

5.
Read the heatmap together with POC, VAH, VAL, delta, and the current candle structure.

6.
Validate every setup in Bar Replay and paper trading before considering live execution.


[!TIP]
Use exchange-traded COMEX futures when possible. Spot XAUUSD volume is often broker-specific tick volume, so the same settings may produce different results across feeds.

Requirements

•
A TradingView account with Pine Editor access

•
Pine Script version 6 support

•
Market data for the instrument being analyzed

•
Volume data

•
For intrabar analysis, access to the selected lower timeframe

For the best data quality, use exchange-traded gold futures such as:

•
COMEX Gold futures: GC

•
Micro Gold futures: MGC

Spot gold symbols such as XAUUSD may use broker-specific tick volume rather than centralized exchange volume. Results can therefore vary between brokers and data feeds.

Installation in TradingView

1.
Download gold_bookmap_style_heatmap.pine from this repository.

2.
Open 

TradingView.

3.
Open a chart, preferably a GC or MGC futures chart.

4.
Open Pine Editor at the bottom of the chart.

5.
Select Open > New blank indicator if necessary.

6.
Copy the contents of gold_bookmap_style_heatmap.pine.

7.
Paste the code into the Pine Editor.

8.
Click Save.

9.
Click Add to chart.

10.
Open the indicator settings by clicking the gear icon beside the indicator name.

Recommended starting setup

For a 5-minute gold futures chart, begin with:

Setting
Recommended value
Profile lookback bars
120
Price bins
48
Heatmap width
36 bars
Pressure source
Intrabar when available
Lower timeframe
1 minute
Heatmap intensity
Total volume
Value area
70%
Absorption volume factor
1.80
Strong delta threshold
0.60




These are starting values, not universal settings. Different instruments, sessions, chart timeframes, and volatility conditions require different calibration.

How the indicator works

1. Directional pressure estimation

The script estimates directional pressure from candle structure. It considers:

•
Where the close sits inside the candle range

•
The relationship between the open and close

•
The candle's total volume

•
Lower-timeframe intrabars when the selected mode is enabled

A close near the high with positive body movement is interpreted as stronger buying pressure. A close near the low with negative body movement is interpreted as stronger selling pressure.

This is an estimate. Standard OHLCV data does not identify the exact aggressor for every trade.

2. Lower-timeframe analysis

When Intrabar when available is selected, the script requests lower-timeframe data and aggregates the estimated pressure from those intrabars into the current chart bar.

For example:

•
Chart timeframe: 5 minutes

•
Lower timeframe: 1 minute

The script estimates pressure for each 1-minute candle and combines those estimates into the 5-minute result.

If lower-timeframe data is unavailable, the script uses the current candle's OHLCV structure as a fallback.

3. Price-bin profile

The selected lookback range is divided into configurable horizontal price bins. Each historical candle's estimated buy and sell volume is distributed across the price bins intersected by that candle's range.

This creates the horizontal heatmap visible on the right side of the chart.

The calculation is an approximation because standard Pine chart data usually does not provide exact volume traded at every individual price level.

4. Heatmap intensity

The heatmap can display four types of intensity:

•
Total volume: estimated buy volume plus estimated sell volume

•
Buy volume: estimated buying activity

•
Sell volume: estimated selling activity

•
Delta magnitude: absolute difference between estimated buy and sell volume

Brighter regions represent greater relative intensity within the current profile.

5. Point of Control

The POC is the price bin with the highest estimated volume in the selected profile lookback.

The POC is shown as a yellow horizontal line when enabled.

Potential uses include:

•
Identifying the center of recent accepted activity

•
Monitoring whether price is accepting or rejecting the current value area

•
Locating a reference level for replay and trade review

The POC is not automatically support or resistance, and it should not be used by itself as an entry signal.

6. Value Area

The value area is calculated around the POC by expanding toward neighboring bins until the selected percentage of total profile volume is included.

The default is 70%.

•
VAH: Value Area High

•
VAL: Value Area Low

Value-area behavior can be studied as follows:

•
Acceptance inside the value area may indicate balance

•
Sustained movement outside the value area may indicate directional activity

•
Rejection back inside the value area may indicate failed expansion

These are analytical ideas, not guaranteed outcomes.

7. High- and low-activity proxies

The indicator marks bars with unusually high or low activity relative to the rolling average.

•
Yellow markers indicate high-activity-node proxies

•
Blue markers indicate low-activity-node proxies

These markers are not exact historical volume-profile nodes. They are activity comparisons based on the available chart and intrabar data.

8. Absorption-style zones

The script identifies possible absorption-style conditions when all of the following are broadly present:

•
Volume is substantially above its recent average

•
Directional pressure is strong

•
A large wick appears against the pressure direction

Examples:

•
Strong estimated selling pressure plus a large upper wick can produce a sell-absorption proxy

•
Strong estimated buying pressure plus a large lower wick can produce a buy-absorption proxy

The ABS markers are hypotheses for further analysis. They do not prove that a large passive order absorbed aggressive flow.

Input guide

Core Heatmap

Profile lookback bars

Number of historical chart bars used to build the profile.

•
Lower values react faster

•
Higher values provide a broader context

•
Higher values require more calculation and may be visually denser

Price bins

Number of horizontal price levels used to divide the profile range.

•
Fewer bins create a smoother, broader profile

•
More bins create more detail

•
Excessively high values may make the display noisy

Heatmap width

Maximum horizontal width of each heatmap row in bars.

Pressure source

•
Intrabar when available: uses lower-timeframe estimates and falls back when necessary

•
Candle estimate only: uses only the current chart timeframe's OHLCV structure

Lower timeframe

The timeframe used for intrabar pressure estimation. A lower timeframe such as 1 minute can provide more detail, subject to TradingView data and plan limits.

Profile Levels

Show POC

Displays the Point of Control line and label.

Show value area

Displays VAH and VAL.

Value area percentage

The portion of total profile volume used to calculate the value area. Common research values range from 68% to 70%, but the correct setting depends on the strategy and market.

Show HVN/LVN markers

Displays high- and low-activity proxy markers.

HVN threshold

Controls how much larger activity must be than the rolling average before it is marked as high activity.

LVN threshold

Controls how far below the rolling average activity must be before it is marked as low activity.

Flow Signals

Show absorption-style zones

Enables background highlighting for possible absorption-style conditions.

Zone reference lookback

Number of bars used to calculate the recent average activity baseline.

Absorption volume × average

The multiple of average activity required for a possible absorption-style condition.

Wick/range factor

The minimum wick-to-range ratio required for the absorption-style test.

Strong delta threshold

The normalized pressure level required for strong buying or selling pressure. A value of 0.60 means estimated delta must be approximately 60% of total estimated volume in one direction.

Display

Tint candles by pressure

Colors candles according to estimated pressure:

•
Green/teal: buying pressure

•
Red: selling pressure

•
Gray/blue: neutral or moderate pressure

Show delta ribbon

Displays normalized delta and threshold lines in the indicator pane.

Show profile labels

Displays the POC, VAH, and VAL labels.

Show statistics table

Displays current pressure, estimated buy volume, estimated sell volume, delta, activity status, data source, and the Level-2 warning.

Reading the display

Heatmap colors

The exact colors depend on the selected theme and heatmap mode.

In the default professional-dark theme:

•
Teal areas generally represent buying activity

•
Red areas generally represent selling activity

•
Yellow represents POC or high-activity references

•
Blue represents value-area lines or low-activity references

The heatmap is normalized to the strongest row in the current profile. A bright row means high relative intensity within the current lookback, not necessarily a fixed absolute volume threshold.

Useful combinations

Trend continuation study

Look for:

•
Price holding above or below the value area

•
Directional delta remaining persistent

•
High activity appearing in the direction of movement

•
POC migrating with price

Rejection study

Look for:

•
Price extending beyond VAH or VAL

•
A wick against the extension

•
A strong pressure reading that fails to move price

•
An absorption-style marker

•
Return toward the value area

Balance and rotation study

Look for:

•
Price repeatedly returning to POC

•
Activity concentrated around a stable profile center

•
Delta alternating instead of remaining persistent

•
Movement between VAH and VAL

These patterns should be tested with replay and a documented trading plan.

Alerts

The script includes these alert conditions:

•
Strong buying pressure

•
Strong selling pressure

•
Buy absorption proxy

•
Sell absorption proxy

•
High activity node proxy

To create an alert:

1.
Add the indicator to the chart.

2.
Click the Alert button in TradingView.

3.
In the Condition field, select Gold FlowMap Pro.

4.
Choose the desired alert condition.

5.
Select the alert frequency.

6.
Add a message if required.

7.
Click Create.

Alerts are analytical notifications. They are not trade execution instructions.

Performance and tuning

If the indicator is slow or visually crowded:

1.
Reduce Profile lookback bars.

2.
Reduce Price bins.

3.
Reduce Heatmap width.

4.
Use a higher lower-timeframe value where appropriate.

5.
Disable the statistics table or optional markers.

6.
Avoid loading the indicator on extremely low timeframes with excessive historical data.

If the heatmap is too coarse:

1.
Increase the number of bins moderately.

2.
Use a lower chart timeframe.

3.
Reduce the lookback if the profile covers too broad a price range.

4.
Use a reliable exchange-volume symbol.

Limitations

This indicator does not provide:

•
True historical Level-2 order-book reconstruction

•
Exact resting liquidity at each price

•
Order-add, order-cancel, or order-move history

•
Queue position

•
Reliable spoofing detection

•
Full exchange order-flow classification

•
Guaranteed bid/ask aggressor labels from OHLCV alone

•
Broker-independent spot-gold liquidity

•
Guaranteed real-time execution signals

A genuine Bookmap-style heatmap normally requires a dedicated Level-2 market-data feed and an application designed to retain and render order-book events over time.

Data and symbol guidance

For centralized order-flow research, start with COMEX futures where exchange volume is available.

For spot XAUUSD:

•
Volume may be tick volume

•
The feed may be broker-specific

•
The profile may differ between brokers

•
Liquidity shown by one broker is not the complete global spot market

Always verify the exchange, contract, rollover behavior, session settings, and data subscription before comparing results.

Validation workflow

Before using the indicator for live trading:

1.
Select one instrument and one session.

2.
Record the chart timeframe and lower timeframe.

3.
Review historical behavior with TradingView Bar Replay.

4.
Record POC, VAH, VAL, pressure, and absorption-style events.

5.
Compare the signal with subsequent price behavior.

6.
Track false positives and missed moves.

7.
Test different settings without changing them mid-sample.

8.
Run the indicator in paper trading.

9.
Define risk per trade and maximum daily loss separately from the indicator.

10.
Only consider live use after sufficient out-of-sample testing.

Do not treat a heatmap color, POC, pressure estimate, or absorption marker as a complete trading system.

Suggested repository layout

Plain Text


tradingview-gold-flowmap/
├── README.md
├── gold_bookmap_style_heatmap.pine
└── LICENSE



Suggested GitHub upload workflow

Using the GitHub website:

1.
Create a new repository.

2.
Choose a descriptive name such as tradingview-gold-flowmap.

3.
Add a short description.

4.
Upload README.md.

5.
Upload gold_bookmap_style_heatmap.pine.

6.
Commit the files.

7.
Confirm that the README renders correctly on the repository home page.

Using Git from a terminal:

Bash


git init
git add README.md gold_bookmap_style_heatmap.pine
git commit -m "Add Gold FlowMap Pro TradingView indicator"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main



Replace YOUR_USERNAME and YOUR_REPOSITORY with your GitHub values.

Disclaimer

This project is provided for educational and research purposes. It is not financial advice, investment advice, or a guarantee of trading performance. Market data can be incomplete, delayed, broker-specific, or incorrectly classified. Trading futures, forex, CFDs, and other leveraged products involves substantial risk, including the possibility of losing more than the initial amount deposited. Test carefully in replay and paper trading before considering live use.

License

No license is granted unless a license file is added to the repository. If you want to allow reuse, modification, and distribution, add an appropriate open-source license such as MIT after reviewing whether it matches your intended terms.

