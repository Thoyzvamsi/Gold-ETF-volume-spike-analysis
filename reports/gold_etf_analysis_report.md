## Key Findings :

• Volume spike events are relatively rare in the dataset.

• Recovery time following spikes varies considerably, indicating that market reactions to abnormal activity are not uniform.

• The distribution of spike events across time suggests occasional clustering, but no strong long-term increase in spike frequency was observed.

Due to the limited historical data available for the ETF, these findings should be interpreted as exploratory rather than statistically conclusive.

## Project Objectives :

The analysis focuses on the following questions:

• How frequently do abnormal volume spikes occur?
• How long does price typically take to recover after a spike?
• How do prices behave in the days following spike events?
• Does spike frequency change over time?

## Methodology :

Volume spike events were identified using a volatility threshold.

Steps performed in the analysis:

1. Download historical price and volume data using `yfinance`
2. Calculate **True Range (TR)** and **ATR(14)**
3. Define spike events using the condition:
TR > 2 × ATR(14)

4. Analyze spike behavior through:
• Event frequency analysis
• Recovery time calculation
• Time evolution of spike frequency

## Limitations :

The Gold ETF analyzed in this study has a relatively short trading history (~4 years), which limits the number of observable spike events.

Because of this limited sample size, the statistical power of the analysis is constrained and strong conclusions cannot be drawn.

The findings presented in this project should therefore be interpreted as exploratory observations rather than definitive market relationships.
