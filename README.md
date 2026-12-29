# Rohan Repala

I build pricing models for sports and event-contract markets: prediction markets (Kalshi, Polymarket US, Polymarket,
Novig, Hyperliquid HIP-4) and sportsbook lines. Each model turns its inputs into a full probability distribution,
prices contracts net of each venue's fees, and is graded against the market's own closing price.

**Stack:** Python, SQL, DuckDB, pandas, scikit-learn, GitHub Actions (porting the latency-sensitive path to C++).

## Projects

| Project | Markets | What it does |
| --- | --- | --- |
| [NBA player-prop engine](https://github.com/RohanRepala0/NBA_RFQ_2026_Models) | Kalshi, Polymarket US | Prices every "N+ points, rebounds or assists" contract before tip-off for players whose roles changed. A usage-redistribution model, blended with a no-vig sportsbook consensus, feeds fee-aware pricing and capped Kelly sizing. An agent-run paper desk researches new rules and runs them as registered forward tests, including a cross-venue arbitrage monitor. |
| [College football ratings model](https://github.com/RohanRepala0/CollegeFootballRatings2026) | Sportsbook totals and spreads; Kalshi and Polymarket US for bowls, the playoff and futures | Blends SP+ and FEI ratings with the market line into a full distribution of total points and margins, prices any line, and simulates the playoff bracket against Kalshi's futures. |
| Awards and draft markets (`podium`, private) | Kalshi, Polymarket, Novig | Matches the same contest across venues, looks for mispricing after fees, and backtests on 272 settled contests (Oscars, Globes, BAFTA, Grammys, NFL Draft, Heisman). It also covers maker-versus-taker economics from the trade tape. |
| [Liquid sports markets](https://github.com/RohanRepala0/Liquid-Trading-Projects) | Hyperliquid (HIP-4) | Order-book depth studies, and an edge engine that benchmarks each market against a no-vig sportsbook consensus. |
| [NIL pay benchmark](https://github.com/RohanRepala0/College_Football_NIL_Models) | n/a | Captures the College Sports Commission's pay reports and fits percentile curves for offer benchmarking. |

## Methods

**Probability models**
- A usage-redistribution model with a team usage budget, and rebound and assist budgets with diminishing returns.
- Count distributions: negative binomial and compound Poisson, priced at two dispersions and taking the more conservative.
- Margin and total distributions: normal mixtures with key-number weighting, picked by out-of-sample cover log loss.
- Source blending: least-squares weights (non-negative, summing to 1), then shrinkage toward the market price (an alpha
  fit each season).
- Logistic regression to find which signals carry information, then gradient boosting for the nonlinear pieces.
- NLP features from timestamped news and analyst reports: entities, sentiment, mention frequency, momentum.

**Evaluation**
- **Brier score and log loss** against the market's price, both at the time of the bet and at the close, on the same contracts.
- **Calibration:** reliability tables comparing predicted probabilities with actual win rates.
- **Closing line value (CLV):** how far the closing price moved toward each position. It is the main test of edge,
  because it converges much faster than P&L.
- **Walk-forward validation:** every season or month is scored by a model fit only on earlier data, and holdout periods stay
  sealed until the rules are frozen.
- **Uncertainty:** bootstrap intervals resampled by game date or ceremony night, since same-slate outcomes move together.
- **Multiple testing:** a luck bar (t ≥ 3) and a count of how many ideas were tried before one is believed.

**Pricing, sizing and execution**
- Venue fee schedules with their own rounding (Kalshi 0.07 × p × (1 − p) per contract), and walking the order book at the real order size.
- Fractional (quarter) Kelly sizing with caps per player-game, game and slate.
- Maker versus taker economics, resting limit orders, and cross-venue and within-ladder arbitrage checks.
- Liquidity and capacity: depth at or under the limit price, and fill rates by venue.

**Research discipline**
- Point-in-time, append-only logs: nothing is recorded after an event starts, and every decision carries its timestamp.
- Rules, measures and pass marks are written down before results are read. Failed ideas stay in the record.
- Published numbers come from scripts that rebuild them from raw data.
- Research only: these tools have no order path, and positions are tracked on paper.

## Building now

- Taking the awards models to information-driven prediction markets: the NFL Draft, the NBA Draft and the Oscars.
- Cold-start usage for rookies and short-handed rosters, when several starters sit.
- Porting the Python and SQL pipeline to C++, and cutting latency in the data path.
- Building my own fair prices for every market I watch.
