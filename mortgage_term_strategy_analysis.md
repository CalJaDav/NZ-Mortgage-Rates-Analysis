## Executive Summary

A previous redditor did a similar study, but only included data since 2017 (see here [Analysis of Mortgage Term Strategy : r/PersonalFinanceNZ](https://www.reddit.com/r/PersonalFinanceNZ/comments/1pegwg8/analysis_of_mortgage_term_strategy/)).

In this study, I extend the analysis window to the full 20-ish years of mortgage data [provided by RBNZ](https://www.rbnz.govt.nz/statistics/series/exchange-and-interest-rates/new-residential-mortgage-standard-interest-rates). I use a Monte Carlo simulation with a fixed 10-year horizon to test mortgage term selection strategies while avoiding end-of-sample bias. The analysis finds that fixed-term strategies, particularly 12-month and 6-month terms, substantially outperform. While not tested directly in this study, the evidence that lay persons will be able to effectively anticipate and swtich to longer terms to effectively avoid interest rate hikes is relatively weak. Our findings suggest that suggests that mortgage pricing incorporates economically meaningful term premia that reflect the true cost of sequential rate-setting risk.

All code for this study can be found on my [github](https://github.com/CalJaDav/NZ-Mortgage-Rates-Analysis.git). It is licensed under the MIT license. This means you are free to re-use, adapt, and publish this material however you see fit, provided proper attribution is given to me. 

## Method

### Data and Setup

The analysis uses monthly RBNZ mortgage rate data for floating and fixed terms spanning approximately 20 years. The data were converted into a monthly panel of available rates by term, then ranked by rate within each month to identify the cheapest and most expensive available terms.

### Simulation Framework

The key innovation in this study is the use of a fixed 10-year horizon to avoid end-of-sample bias. Previous analyses that ran strategies from each start date until the end of the available data necessarily resampled the same terminal period repeatedly, creating a systematic bias toward strategies that happen to benefit from that particular rate environment.

The approach operates as follows:
1. Define eligible start dates as all months from the first observation through 10 years before the last observation.
2. For each eligible start date, simulate a 10-year mortgage term by making monthly rate-setting decisions.
3. At each decision point, the strategy selects a mortgage rate according to its rule (e.g., cheapest available, 12-month fixed, etc.).
4. After the rate is selected, the simulation advances by the number of months in the term (e.g., 12 months for a 12-month fixed rate).
5. The process repeats monthly until 10 years have elapsed.

This ensures that all simulations stay within the known data range and avoids any terminal-date artifacts.

### Refixing as Sequential Decision Risk

Mortgage term selection is fundamentally a sequential decision problem. When a borrower chooses a 12-month fixed rate, they are locking in that rate for 12 months, after which they must make another choice when they refix their mortgage. The outcome of the next choice is unknown at the time the current choice is made. This sequential risk is central to understanding mortgage pricing.

Lenders price mortgages according to expected future rate paths, term premia, funding and hedging costs, credit risk and operational margins. They set term-specific quotes to compensate for the cost of providing certainty over a given horizon and for the risk that borrowers will need to re-fix under adverse conditions. As a result, the advertised monthly minimum is a snapshot price; it may not deliver the lowest long-run cost once the full sequence of refixings, switching costs and borrower constraints are taken into account.

In practice, lenders embed term premia into prices for two related reasons:

- Longer fixed terms expose the bank to more duration, credit and model risk, so longer horizons typically carry higher premia.
- Very short-duration products (e.g., floating) expose banks to operational, repricing and liquidity risks, which can also result in relatively higher quoted rates.

The takeaway is that term-specific pricing reflects bank incentives and costs, not just a snapshot of which rate happens to be lowest today. Borrowers who mechanically chase the sticker "cheapest" rate can therefore be exposed to the sequential refixing risk that lenders anticipate and price into their term structures. 


### Strategies Evaluated

- **12, 6, 24, 36, 60 Month Fixed**: Lock in a fixed rate for the specified term and refix at that same term at each decision point. 
- **Best Rates Strategy**: Choose the lowest available rate at each decision point, optimizing over all available terms.
- **Worst Rates Strategy**: Choose the highest available rate, simulating poor decision-making.
- **Random Choice**: Pick one available term at random at each decision point.
- **Floating**: Choose the floating rate every month, never locking in a term.

### Outcome Metrics

For each decision point, the annualized interest paid is calculated using the formula: $(1 + r)^{m/12} - 1$, where $r$ is the rate and $m$ is the term length in months. These periodic returns are compounded across the 10-year simulation and then annualized to provide a comparable metric across strategies.

## Results

| Strategy | Mean_Annualized_Interest_Paid | Std_Annualized_Interest_Paid | Min_Annualized_Interest_Paid | Max_Annualized_Interest_Paid | 5th_Percentile | 25th_Percentile | 50th_Percentile | 75th_Percentile | 95th_Percentile |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 12 Month | 0.055591 | 0.006315 | 0.048411 | 0.069141 | 0.048747 | 0.050989 | 0.052545 | 0.061094 | 0.067782 |
| 6 Month | 0.056753 | 0.005542 | 0.050537 | 0.068943 | 0.050712 | 0.052701 | 0.054587 | 0.060799 | 0.067811 |
| Best Rates Strategy | 0.057013 | 0.007592 | 0.047453 | 0.074157 | 0.048327 | 0.050663 | 0.053384 | 0.065399 | 0.069643 |
| 24 Month | 0.058088 | 0.006015 | 0.051327 | 0.070003 | 0.052001 | 0.053192 | 0.055193 | 0.06375 | 0.068663 |
| 36 Month | 0.061003 | 0.007464 | 0.050526 | 0.077562 | 0.052054 | 0.054806 | 0.058504 | 0.068078 | 0.075484 |
| Floating | 0.062231 | 0.005497 | 0.056086 | 0.074967 | 0.056259 | 0.058228 | 0.060593 | 0.065244 | 0.073618 |
| Random Choice | 0.063088 | 0.008311 | 0.047581 | 0.079702 | 0.049889 | 0.056864 | 0.062432 | 0.070097 | 0.076272 |
| 60 Month | 0.064925 | 0.006318 | 0.050163 | 0.077207 | 0.052387 | 0.060376 | 0.065574 | 0.070319 | 0.072381 |
| Worst Rates Strategy | 0.068304 | 0.008811 | 0.055423 | 0.079861 | 0.055699 | 0.061423 | 0.066553 | 0.077153 | 0.079506 |

### Selection Proportions and Strategy Behavior

The Best Rates Strategy's selection mix is dominated by short fixed terms: about 53.33% 12-month, 28.13% 6-month, and 12.24% 18-month, with small shares allocated to 60-, 36-, floating- and 48-month terms.

The Worst Rates Strategy overwhelmingly selects floating rates (≈88.90%) and the 60-month term (≈11.10%), explaining its poor performance.

![selection plot](type_distribution.png)

## Discussion

### Key Findings

The 12-month fixed strategy achieves the lowest annualized cost at 5.5591%, followed by the 6-month fixed strategy at 5.6753%. The Best Rates Strategy records a mean annualized cost of 5.7013%. In other words, the 12-month fixed strategy outperforms the Best Rates Strategy by about 14 basis points, and the 6-month strategy is marginally better than the Best Rates Strategy by roughly 2.6 basis points. The 24-month fixed strategy performs worse than the Best Rates Strategy (about 10.8 basis points higher).

These results continue to point to an important role for sequential decision risk: committing to a term (particularly 12 months) reduces exposure to the uncertainty of repeated refixing and appears, historically, to have delivered lower realized costs than myopic month-by-month optimization.

### The Sequential Risk Premium

The key to understanding this result lies in recognizing that mortgage term selection is not a static choice but rather a repeated sequential decision. When a borrower selects a 6-month fixed rate, they obtain certainty for 6 months; at the end of that period, they must make another choice. The rate environment 6 months hence is unknown.

An agent using the Best Rates Strategy is forced to make optimal decisions at every decision point, but those decisions are made under uncertainty. Because the strategy does not commit to any term, it implicitly assumes that future rate choices will be favorable relative to expectations. In other words, it optimizes assuming future rates will be drawn from a distribution that turns out to be less favorable in expectation than locked-in rates.

In contrast, borrowers using a fixed-term strategy (e.g., 12-month) reduce their exposure to this sequential decision risk. They trade the possibility of being able to optimize each month for the certainty of not having to re-optimize if rate conditions deteriorate. The data suggest this is a favorable trade.

The empirical predominance of 6–12 month fixes as historically advantageous is consistent with banks preferring to lend at that horizon and pricing accordingly. Put simply: banks appear willing to offer comparatively attractive rates around the 6–12 month horizon because it aligns with their funding, hedging and customer-management models. Longer terms carry greater term risk and therefore higher premia; very short (floating) terms carry different risks from the bank perspective and are often priced at a premium for that reason as well.

### Contrarian Strategies, Timing the Market and Investor's Interest Rate Expectations

A variant of the Worst Rates Strategy was trialled where the mortgagor would select from among the worst rates provided for the 6 & 12 month, and 6, 12, 18, 24 month terms respectively. The logic was that if these were priced higher, there might reasonably be expectations of long-term interest rate hikes. However, this failed to perform better across our sample than the 12 Month fixed strategy, indicating that contrarian strategies do not reliably outperform simple fixed-term rules; instead, higher quoted rates appear to reflect genuine term premia.

A common reason for investors to select longer terms (even when they are relatively more expensive) is the expectation of higher future interest rates. This study does not build a formal model of interest-rate expectations; anecdotal and empirical evidence suggest lay investors are generally poor at timing rate cycles. Banks, with access to richer funding and market information, will typically be better informed, so much of the expected benefit from locking into a longer term is likely already reflected in quoted loan rates. A future extension could explicitly test this by incorporating market-implied signals (for example, the swap curve, government bond yields, OIS/forward rates or money-market futures) or by estimating forecasting models to see whether observable expectations systematically explain term premia. 

However, our study does appear to show that banks are willing to offer mortgagees a substantial discount for fixing their loan terms around the bank's preferred horizon (~12 months). The fact that the Best Rates Strategy most frequently selects 6 and 12-month fixed terms (together accounting for over 81% of selections) and performs similarly to those strategies reinforces that these terms are indeed competitively priced. This suggests that banks have deliberately structured their pricing to make medium-term fixes (6–12 months) attractive at the margin, recognizing that borrowers locking in at these horizons reduce the bank's sequential refixing and adverse-selection risks. 

## Conclusion

This analysis demonstrates that fixed-term mortgage strategies, particularly 12-month and 6-month terms, substantially outperform a myriad of other strategies over the last 20 years. The 12-month fixed strategy achieves an annualized cost of 5.56%, compared to 5.70% for the Best Rates Strategy—a meaningful 14 basis point advantage.

This finding has practical implications: New Zealand borrowers seeking to minimize long-term mortgage costs should seriously consider mechanical term selection rules, particularly 12-month fixed terms, rather than attempting to time the market or always refinance to the cheapest available rate. The term premia embedded in bank pricing reflect genuine economic risks that term-locking strategies help mitigate.

Further research might explore whether borrowers exhibit behavioral biases that prevent them from recognizing these sequential risks, and whether dynamic strategies that occasionally break from a fixed term (e.g., refinancing only when the advantage exceeds switching costs) could perform even better. A more detailed analysis might also include macroeconomic indicators or mortgage splitting approaches. With enough community interest and input, I might investigate that in the future.
