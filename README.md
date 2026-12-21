# Football-predictor

Static, dependency-free football 1X2 analyzer for GitHub Pages.

## Use

- The app opens with clearly labeled fictional demo matches so you can preview the predictions immediately. They are not real fixtures or live odds.
- Add one or more matches (up to 20).
- Assign each fixture a date to browse upcoming fixtures by day; enter an actual result to move it into the Recent view.
- For each team, enter up to 10 recent scorelines from that team's perspective, separated by semicolons. Append `F` to friendlies, such as `4-1F`.
- Optionally enter all three decimal odds to compare the model's probabilities with margin-adjusted market probabilities.
- Switch outcome tabs to compare 1X2, goal totals (1.5/2.5/3.5), both-teams-to-score, and approximate half-time/full-time combinations.
- Enter actual outcomes for completed fixtures to measure historical 1X2 hit rates. For a useful backtest, use at least 20 held-out matches and only information available before each match.

The analyzer supports per-match goal caps, friendly exclusion, league-average smoothing, and home/away multipliers. It reports goal-model and recent-form votes, market consensus, edge differences, and disagreement warnings.

## Model limits

This is a transparent local statistical tool, not a collection of external AI services or a live fixtures/data feed. Demo matches are fictional; real fixtures, dates, and odds must be entered manually. HT/FT is an approximation. Backtest results describe only the supplied matches; even 18/20 historical hits do not guarantee future accuracy. No score or outcome is guaranteed.

## GitHub Pages

The site is served from `index.html` on the `main` branch. Enable Pages with **Deploy from a branch**, select `main` and `/ (root)`, and save.