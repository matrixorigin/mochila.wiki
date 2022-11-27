## Sisu Report
#### Notes
- Uses ML to identify causes of anomalies (runs on full data, not just aggregations)
- Tests a lot of hypotheses (1.8B??)

### What Sisu does
#### Exploration/Analysis
- It is easy to determine a large business statistic(annual revenue has fallen), but leaves the analyst with no answers on why it has fallen. As a result, analyses are often incomplete or completely wrong.
- Sisu uses ML to determine the top causes of the statistic changes
#### Decision Making
- Decisions are often not made fast enough in businesses, and usually decisions that are made are not iterated upon reactively to the changes
- Sisu aims to make business decisions faster, better, and more reactive through recommending business decisions (e.x. system suggests to introduce coupon code)
- Claims that decisions can even be automated

#### ML Reading Group
- Bayesian Changepoint Detection
    - Detects changes in trends in real time
    - Does not require full "offline" scale analysis of data to determine a trend change, instead, operates on data as it comes in
    - focuses on time-series data