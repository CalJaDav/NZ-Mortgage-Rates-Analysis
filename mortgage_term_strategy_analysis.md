## Executive Summary

A previous redditor did a similar study, but only included data since 2017 (see here [Analysis of Mortgage Term Strategy : r/PersonalFinanceNZ](https://www.reddit.com/r/PersonalFinanceNZ/comments/1pegwg8/analysis_of_mortgage_term_strategy/)).

In this study, I extend the analysis window to the full 20-ish years of mortgage data [provided by RBNZ](https://www.rbnz.govt.nz/statistics/series/exchange-and-interest-rates/new-residential-mortgage-standard-interest-rates). I use a Monte Carlo simulation to simulate outcomes of investors choosing between fixed and floating rates according to different criteria. I find that simply choosing a fixed 12 month rate outperforms all other strategies or terms over the studied period.

## Method

The analysis uses monthly RBNZ mortgage rate data for floating and fixed terms. The data were converted into a panel of available rates by month, then ranked by rate within each month.

For each possible start date, the simulation constructs a strategy path by choosing a rate and holding it for the relevant term length. The chosen rate is then applied for that term, and the path moves forward by the same number of months. Returns are computed for each holding period, compounded across the strategy path, and then annualized.

The strategies included are:

- Best Rates Strategy: choose the lowest available rate each month.
- Worst Rates Strategy: choose the highest available rate each month.
- Random Choice: pick one available rate at random each decision point.
- Floating: use the floating rate every month.
- Fixed terms of 6, 12, 24, 36, and 60 months.

A Monte Carlo sampling approach is used for the random strategy and the term-specific fixed-rate strategies when multiple options exist for a given month.

## Results

| Strategy | Mean | Std | Min | Max | 5th | 25th | 50th | 75th | 95th |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 12 Month | 0.055654 | 0.004127 | 0.051 | 0.068328 | 0.051641 | 0.052557 | 0.053826 | 0.058191 | 0.064409 |
| 24 Month | 0.057131 | 0.00419 | 0.0518 | 0.0736 | 0.052527 | 0.053997 | 0.055588 | 0.0603 | 0.064549 |
| Best Rates Strategy | 0.057642 | 0.005196 | 0.0492 | 0.072 | 0.051623 | 0.053438 | 0.056713 | 0.060998 | 0.0696 |
| 6 Month | 0.05771 | 0.003841 | 0.0514 | 0.068531 | 0.054427 | 0.054967 | 0.055767 | 0.059723 | 0.066449 |
| 36 Month | 0.057961 | 0.004941 | 0.050218 | 0.0725 | 0.052129 | 0.054147 | 0.056915 | 0.060519 | 0.067 |
| Random Choice | 0.058984 | 0.005981 | 0.041018 | 0.0736 | 0.048967 | 0.0554 | 0.059084 | 0.063299 | 0.068582 |
| Worst Rates Strategy | 0.060378 | 0.00674 | 0.046267 | 0.068619 | 0.046383 | 0.05601 | 0.062605 | 0.064881 | 0.067998 |
| 60 Month | 0.061648 | 0.006628 | 0.0402 | 0.0732 | 0.049256 | 0.057883 | 0.062875 | 0.066127 | 0.071 |
| Floating | 0.064953 | 0.004462 | 0.0611 | 0.076806 | 0.06129 | 0.061694 | 0.063006 | 0.066863 | 0.075724 |

## Discussion

The table shows the annualized rate distribution for each strategy. Floating has the highest average annualized rate, followed by 60 Month and Worst Rates Strategy. 12 Month fixed was the lowest in terms of average rates and across all percentiles.

The selection proportions show how the Best Rates and Worst Rates strategies allocate across available terms:

![selection plot](type_distribution.png)

This reveals how the ranked strategies use term structure:

- Best Rates Strategy chooses 12-month terms most often, with more than 46% of picks.
- 6-month and 18-month terms are also frequent, accounting for most of the remaining best-rate selections.
- Floating is almost never chosen by the best-rate rule, while it is dominant in the worst-rate rule.
- Worst Rates Strategy defaults to floating in over 92% of cases, with a smaller allocation to 60-month fixed.

The fact that the 12 month strategy still performs better than the best-rate strategy indicates that the lowest available rate in any given month is not always the best choice for long-term rate minimization. It also shows that the fixed-term structure and the consistency of rolling 12-month terms can be more valuable than chasing the monthly minimum rate.


## Conclusion

The 12 month and 24 month fixed strategy are among the most reliable choices in this dataset, offering low average annualized rates with low volatility. Best Rates Strategy largely converges to 12-month and other shorter-term fixed options, which explains why it performs similarly but not better. The marginally worse performance of the Best Rates Strategy may reflect a pricing advantage for lenders: their term pricing and embedded margins mean the monthly lowest published rate does not always deliver the lowest cost over a sequence of term rolls. This could be caused by some degree of skill in setting term premia or dynamic repricing that preserves lender margins, so the published monthly minimum is not necessarily the lowest-cost option when rolled repeatedly. However, this effect is quite weak and, insofar as this limited comparison of strategies can show, rolling 12-month fixed terms remains a robust, low-friction approach to managing mortgage cost. Transaction costs, switching frictions and borrower constraints are likely to have a larger impact on realised cost than the small pricing advantage detected here.

Floating had the highest mean rate in the summary table. The simulated selection proportions indicate that a simple strategy of choosing 12-month fixed rates would have been easier to implement and more consistent than chasing cheaper rates from month to month. A more detailed analysis might also include macroeconomic indicators or mortgage splitting approaches. With enough community interest and input, I might investigate that in the future.
