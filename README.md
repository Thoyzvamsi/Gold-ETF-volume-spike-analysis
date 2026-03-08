# Gold ETF Volume Spike Analysis

This project explores abnormal volume spike events in the Gold ETF **GOLDETF.NS** and studies how price behaves after these anomalies.

The goal is to understand whether sudden spikes in trading activity contain useful information about short-term price behaviour.


## Project Objectives

The analysis focuses on the following questions:

• How frequently do abnormal volume spikes occur?
• How long does price take to recover after a spike?
• Are spikes becoming more frequent over time?


## Dataset

Asset: **GOLDETF.NS (Gold ETF)**
Source: Yahoo Finance using the `yfinance` library
Frequency: Daily price and volume data
Period: ~4 years of historical data

Due to the relatively recent launch of the ETF, the available dataset contains a limited number of anomaly events.


## Methodology

Volume spike events were identified using a volatility threshold.

Steps performed in the analysis:

1. Download historical price and volume data using `yfinance`
2. Calculate **True Range (TR)** and **ATR(14)**
3. Define spike events using the condition:

TR > 2 × ATR(14)

4. Perform event-based analysis including:

• Spike frequency analysis
• Recovery time calculation
• Time evolution of spike frequency


## Key Findings

• Volume spikes are relatively rare events in the dataset.

• Recovery time after spikes varies significantly, indicating heterogeneous market reactions.

• Spike frequency does not show a clear increasing trend over time.

Because the ETF has limited historical data and only a small number of anomaly events, these findings should be interpreted as exploratory rather than statistically conclusive.


## Tools Used

Python
Pandas
NumPy
Matplotlib
yfinance

## Repository Structure

data/
notebooks/
figures/
report/

Example files:

notebooks/volume_spike_analysis.ipynb
figures/spike_distribution.png
figures/spike_frequency.png

## Future Work

Future extensions of this research may include:

• Expanding the analysis to multiple assets
• Increasing the sample size of anomaly events
• Testing alternative spike detection methods
• Evaluating potential trading strategies based on spike signals


## Author

Thoyz vamsi Rangineni
Quantitative Finance & Data Analysis Enthusiast
