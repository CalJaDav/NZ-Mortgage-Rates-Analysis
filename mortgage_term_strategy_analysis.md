## Executive Summary
A previous redditor did a similar study, but only included data since 2017 (see here [Analysis of Mortgage Term Strategy : r/PersonalFinanceNZ](https://www.reddit.com/r/PersonalFinanceNZ/comments/1pegwg8/analysis_of_mortgage_term_strategy/)). Credit to [u/kinnadian](https://www.reddit.com/user/kinnadian/) for beating me to it.

TLDR: 12 Month terms appear to be the most competitively priced across the sample.

In this study, I extend the analysis window to the full 20-ish years of mortgage data [provided by RBNZ](https://www.rbnz.govt.nz/statistics/series/exchange-and-interest-rates/new-residential-mortgage-standard-interest-rates). I use a Monte Carlo simulation with a fixed 10-year horizon to test mortgage term selection strategies while avoiding end-of-sample bias. The analysis finds that fixed-term strategies, particularly 12-month and 6-month terms, substantially outperform. While not tested directly in this study, the evidence that lay persons will be able to effectively anticipate and tactically switch to longer terms to avoid interest rate hikes is weak. My findings suggest that mortgage pricing incorporates economically meaningful term premia that reflect the true cost of sequential rate-setting risk.

All code for this study can be found on my [github](https://github.com/CalJaDav/NZ-Mortgage-Rates-Analysis.git). It is licensed under the MIT license. This means you are free to re-use, adapt, and publish this material however you see fit, provided proper attribution is given to me. It is provided "as is" and you are responsible for ensuring its correctness and for the consequences of any decisions made based on it. This is not financial advice.

If would like to use my work commercial purposes, you are free to do so. I only humbly suggest visiting my "buy me a coffee" [here](https://buymeacoffee.com/creykish). 

## Method
**Data and Setup**

The analysis uses monthly RBNZ mortgage rate data for floating and fixed terms spanning approximately 20 years. The data were converted into a monthly panel of available rates by term, then ranked by rate within each month to identify the cheapest and most expensive available terms.

**Simulation Framework**

The approach operates as follows:

1. Define eligible start dates as all months from the first observation through 10 years before the last observation.
2. For each eligible start date, simulate a 10-year mortgage term by making monthly rate-setting decisions.
3. At each decision point, the strategy selects a mortgage rate according to its rule (e.g., cheapest available, 12-month fixed, etc.).
4. After the rate is selected, the simulation advances by the number of months in the term (e.g., 12 months for a 12-month fixed rate).
5. The process repeats monthly until 10 years have elapsed.

This ensures that all simulations stay within the known data range and avoids any terminal-date artifacts.

**Refixing as Sequential Decision Risk**

Mortgage term selection is fundamentally a sequential decision problem. When a borrower chooses a 12-month fixed rate, they are locking in that rate for 12 months, after which they must make another choice when they refix their mortgage. The outcome of the next choice is unknown at the time the current choice is made. This sequential risk is central to understanding mortgage pricing.

Lenders price mortgages according to expected future rate paths, term premia, funding and hedging costs, credit risk and operational margins. They set term-specific quotes to compensate for the cost of providing certainty over a given horizon and for the risk that borrowers will need to re-fix under adverse conditions. As a result, the cheapest option may not deliver the lowest long-run cost once the full sequence of refixings, switching costs and borrower constraints are taken into account.

In practice, lenders embed term premia into prices for two related reasons:

- Longer fixed terms expose the bank to more duration, credit and model risk, so longer horizons typically carry higher premia.
- Very short-duration products (e.g., floating) expose banks to operational, repricing and liquidity risks, which can also result in relatively higher quoted rates.

Term-specific pricing reflects bank incentives and costs, not just a snapshot of which rate happens to be lowest today. Therefore, borrowers who mechanically chase the sticker "cheapest" rate might be exposed to the sequential refixing risk that lenders anticipate and price into their term structures.

**Strategies Tested**

- **12, 6, 24, 36, 60 Month Fixed**: Lock in a fixed rate for the specified term and refix at that same term at each decision point.
- **Best Rates Strategy**: Choose the lowest available rate at each decision point, optimizing over all available terms.
- **Worst Rates Strategy**: Choose the highest available rate, simulating poor decision-making.
- **Random Choice**: Pick one available term at random at each decision point.
- **Floating**: Choose the floating rate every month, never locking in a term.

**Outcome Metrics**

For each decision point, the annualized interest paid is calculated using the formula: (1 + r)m/12 - 1, where r is the rate and m is the term length in months. These periodic returns are compounded across the 10-year simulation and then annualized to provide a comparable metric across strategies.

# Results

| Strategy | Mean | Std | Min | Max | 5th % | 25th % | 50th % | 75th % | 95th % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 12 Month | 0.0556 | 0.0063 | 0.0484 | 0.0691 | 0.0487 | 0.0510 | 0.0525 | 0.0610 | 0.0678 |
| 6 Month | 0.0568 | 0.0055 | 0.0505 | 0.0689 | 0.0507 | 0.0527 | 0.0546 | 0.0608 | 0.0678 |
| Best Rates Strategy | 0.0570 | 0.0076 | 0.0475 | 0.0742 | 0.0483 | 0.0507 | 0.0534 | 0.0654 | 0.0696 |
| 24 Month | 0.0581 | 0.0060 | 0.0513 | 0.0700 | 0.0520 | 0.0532 | 0.0552 | 0.0638 | 0.0687 |
| 36 Month | 0.0610 | 0.0075 | 0.0505 | 0.0776 | 0.0521 | 0.0548 | 0.0585 | 0.0681 | 0.0755 |
| Floating | 0.0622 | 0.0055 | 0.0561 | 0.0750 | 0.0563 | 0.0582 | 0.0606 | 0.0652 | 0.0736 |
| Random Choice | 0.0631 | 0.0083 | 0.0476 | 0.0797 | 0.0499 | 0.0569 | 0.0624 | 0.0701 | 0.0763 |
| 60 Month | 0.0649 | 0.0063 | 0.0502 | 0.0772 | 0.0524 | 0.0604 | 0.0656 | 0.0703 | 0.0724 |
| Worst Rates Strategy | 0.0683 | 0.0088 | 0.0554 | 0.0799 | 0.0557 | 0.0614 | 0.0667 | 0.0772 | 0.0795 |

**Selection Proportions and Strategy Behavior**

The Best Rates Strategy's selection mix is dominated by short fixed terms: about 53.33% 12-month, 28.13% 6-month, and 12.24% 18-month, with small shares allocated to 60-, 36-, floating- and 48-month terms.

The Worst Rates Strategy overwhelmingly selects floating rates (≈88.90%) and the 60-month term (≈11.10%), explaining its poor performance.

![selection plot](type_distribution.png)

# Discussion
The 12-month fixed strategy achieves the lowest annualized cost at 5.5591%, followed by the 6-month fixed strategy at 5.6753%. The Best Rates Strategy records a mean annualized cost of 5.7013%. In other words, the 12-month fixed strategy outperforms the Best Rates Strategy by about 14 basis points, and the 6-month strategy is marginally better than the Best Rates Strategy by roughly 2.6 basis points. The 24-month fixed strategy performs worse than the Best Rates Strategy (about 10.8 basis points higher).

### Contrarian Strategies, Timing the Market and Investor's Interest Rate Expectations

A variant of the Worst Rates Strategy was trialled where the mortgagor would select from among the worst rates provided for the 6 & 12 month, and 6, 12, 18, 24 month terms respectively. The logic was that if these were priced higher, there might reasonably be expectations of long-term interest rate hikes. However, this failed to perform better across our sample than the 12 Month fixed strategy, indicating that contrarian strategies do not reliably outperform simple fixed-term rules; instead, higher quoted rates appear to reflect genuine term premia.

A common reason for investors to select longer terms (even when they are relatively more expensive) is the expectation of higher future interest rates. This study does not build a formal model of interest-rate expectations; anecdotal and empirical evidence suggest lay investors are generally poor at timing rate cycles. Banks, with access to richer funding and market information, will typically be better informed, so much of the expected benefit from locking into a longer term is likely already reflected in quoted loan rates. A future extension could explicitly test this by incorporating market-implied signals (for example, the swap curve, government bond yields, OIS/forward rates or money-market futures) or by estimating forecasting models to see whether observable expectations systematically explain term premia. 

However, our study does appear to show that banks are willing to offer mortgagees a substantial discount for fixing their loan terms around the bank's preferred horizon (~12 months). The fact that the Best Rates Strategy most frequently selects 6 and 12-month fixed terms (together accounting for over 81% of selections) and performs similarly to those strategies reinforces that these terms are indeed competitively priced. This suggests that banks have deliberately structured their pricing to make medium-term fixes (6–12 months) attractive at the margin, recognizing that borrowers locking in at these horizons reduce the bank's sequential refixing and adverse-selection risks. 

# Conclusion
This analysis demonstrates that fixed-term mortgage strategies, particularly 12-month and 6-month terms, substantially outperform a myriad of other strategies over the last 20 years. The 12-month fixed strategy achieves an annualized cost of 5.56%, compared to 5.70% for the Best Rates Strategy, a 14-basis point advantage.

Borrowers seeking to minimize long-term mortgage costs might consider simply selecting 12-month fixed terms, rather than attempting to time the market or always refinance to the cheapest available rate. A more detailed analysis might also include decisions driven by macroeconomic indicators or mortgage splitting approaches. With enough community interest and input, I might investigate that in the future.
