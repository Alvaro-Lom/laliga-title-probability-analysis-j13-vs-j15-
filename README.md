# LaLiga 2026/27 — Title Probability Analysis (J13 vs J15)

**How did two matchday cutoffs change the probability of winning LaLiga?**

This project estimates the title chances of all 20 teams in LaLiga 2026/27 at two points in the season, using a Poisson-based match prediction model, a deterministic analytical approximation and Monte Carlo simulation. The aim is to study how new results and updated team-strength estimates change the title race, rather than to provide a guaranteed forecast.

**Python · pandas · NumPy · SciPy · Matplotlib · Google Colab**

## Key findings

| Team | Analytical J13 | Analytical J15 | Monte Carlo J13 | Monte Carlo J15 | MC change (pp) |
|---|---:|---:|---:|---:|---:|
| FC Barcelona | 86.0320% | 98.4057% | 85.0476% | 98.0901% | +13.0425 |
| Real Madrid | 11.3006% | 1.5137% | 12.0139% | 1.8333% | −10.1806 |
| Atlético de Madrid | 2.6671% | 0.0806% | 2.9383% | 0.0766% | −2.8617 |

*Source: [full comparison CSV](outputs/title_probability_comparison_j13_vs_j15.csv). The table shows the three leading contenders; all 20 teams are included in the exported results. pp = percentage points.*

![Title probability comparison across both cutoffs](outputs/title_probability_j13_vs_j15.png)

Barcelona's estimated title probability increased by 13.04 percentage points under Monte Carlo, while Real Madrid's fell by 10.18 points (approximately 84.74% relative to its initial estimate). Atlético de Madrid also lost ground. These are **model-dependent estimates**, not observed title outcomes or calibrated guarantees.

![Change in Monte Carlo title probability](outputs/probability_change_j13_vs_j15.png)

## Data and temporal design

The input is [`data/raw/SP1.csv`](data/raw/SP1.csv), identified as a Football-Data CSV in the notebook. The supplied snapshot contains 151 completed matches dated from 15 August to 7 December 2026. It includes teams, dates, scores, match outcomes, expected goals (xG) and additional match statistics. The final model uses season-to-date goals and xG, split by home and away performance; betting odds are not used.

| Snapshot | Inclusive cutoff | Played | Remaining |
|---|---|---:|---:|
| J13 | 23 November 2026 | 129 | 251 |
| J15 | 7 December 2026 | 151 | 229 |

The cutoffs are chronological: any completed match available by the specified date is included, irrespective of its nominal matchday. Consequently, 22 matches are added between the snapshots, rather than exactly 20. The league is represented by 20 teams, 380 ordered home-away fixtures and 38 matches per team. Completed fixtures are removed from the future schedule at each cutoff.

The J14 window (24–30 November 2026) is retained solely for predictive evaluation, not as a third title-analysis snapshot. Team strengths and league averages are recalculated separately at each cutoff to avoid using later results in earlier forecasts. The CSV does not contain official matchday identifiers, so these labels refer to the chosen date cutoffs.

## Methodology

### 1. Estimate team strengths

For each team and venue, calculate attacking strength and defensive weakness as ratios of its per-match statistics to the corresponding league averages. The final model combines normalized indicators as follows:

- **75% actual goals:** goals scored for attack and goals conceded for defense.
- **25% expected goals:** xG for attack and xGA for defense.

League-average xG remains the reference level for expected match goals. These weights apply to the strength indices, not directly to raw goal totals.

### 2. Predict each remaining match

Estimate the home and away scoring rates by multiplying the relevant venue-specific league-average xG by the attacking strength of the scoring team and the defensive weakness of its opponent. Assume independent Poisson goal counts; their difference follows a Skellam distribution when both rates are positive. Zero-rate cases are handled separately.

This yields probabilities for home win, draw and away win, which sum to one. Expected points for a team are `3 × P(win) + P(draw)`.

### 3. Estimate title probabilities with two methods

**Analytical approximation (no Monte Carlo).** Convolve each team's remaining 0/1/3-point distributions and add its current points to obtain a final-points distribution. Use deterministic numerical integration to estimate the chance of finishing first, treating the teams' final point totals as independent.

**Monte Carlo simulation.** Simulate every remaining fixture jointly across 1,000,000 possible season completions per snapshot. Each simulated match awards points to both teams consistently. Estimate title probabilities from the fraction of simulations in which each team finishes first, splitting title credit equally among teams tied at the top. The random seed is 42.

Both methods use identical match-level probabilities. Unlike the analytical approximation, Monte Carlo preserves the dependence created by teams sharing fixtures. Neither method implements the official league tie-break rules.

## Model selection and evaluation

A chronological walk-forward backtest uses a minimum of 80 completed training matches and evaluates 46 subsequent matches through the J13 cutoff. Candidate models are compared using accuracy, log loss and multiclass Brier score (sum of squared errors across the three outcomes, averaged across matches). Lower log loss and Brier score are preferred because the objective is probabilistic forecasting.

| xG weight | Goals weight | Accuracy ↑ | Log loss ↓ | Brier score ↓ |
|---:|---:|---:|---:|---:|
| 100% | 0% | 58.70% | 0.9155 | 0.5355 |
| 75% | 25% | 60.87% | 0.8890 | 0.5202 |
| 50% | 50% | 60.87% | 0.8718 | 0.5111 |
| **25%** | **75%** | **60.87%** | **0.8651** | **0.5092** |
| 0% | 100% | 65.22% | 0.8730 | 0.5161 |

The selected weighting has the lowest log loss and Brier score among these five weight combinations. Additional experiments test shots, shots on target, corners and exponential recency weighting. Adding corners produces a small improvement in probability scores on the same selection sample (log loss 0.8645, Brier 0.5063); the simpler base model is retained given the limited sample and uncertain generalization. Recency weighting does not improve the probability scores over that base model.

See the [weight comparison](outputs/model_weight_comparison.csv), [feature comparison](outputs/feature_comparison.csv) and [recency comparison](outputs/recency_comparison.csv).

### Later-period evaluation: J14

The selected model's J13 predictions are evaluated against the 10 matches played after the J13 cutoff and through 30 November. The benchmark assigns each match the historical home-win/draw/away-win frequencies available at J13.

| Model | Accuracy ↑ | Log loss ↓ | Brier score ↓ |
|---|---:|---:|---:|
| Selected model | 30% | 1.3823 | 0.8162 |
| Historical-frequency benchmark | 0% | 1.2297 | 0.7660 |

The selected model predicts more correct outcomes but performs worse on both probability metrics. This evaluation **does not establish out-of-sample superiority**. The sample is small, and this period had already been examined with the original xG-only model, so it is not a completely untouched test set.

See [final model evaluation](outputs/final_model_evaluation.csv).

## Monte Carlo convergence

The notebook compares 1,000, 10,000, 100,000 and 1,000,000 simulations at each cutoff. Across the three leading teams and both cutoffs, the largest absolute difference between the 100,000- and 1,000,000-simulation estimates is approximately 0.081 percentage points. The results are numerically stable in this experiment, but that does not validate the underlying prediction model.

See [convergence results](outputs/monte_carlo_convergence_j13_vs_j15.csv).

## Repository and outputs

| Path | Description |
|---|---|
| [`data/raw/SP1.csv`](data/raw/SP1.csv) | Input match data |
| [`notebooks/01_data_collection.ipynb`](notebooks/01_data_collection.ipynb) | Complete analysis, model selection, simulation and visualization |
| [`outputs/`](outputs/) | CSV results and PNG charts |
| [`requirements.txt`](requirements.txt) | Python dependencies |

The output folder contains the full title comparison, separate analytical and Monte Carlo results for each cutoff, predicted probabilities for every remaining fixture, model-selection and evaluation tables, convergence results and final charts. CSV probability columns are stored as fractions (0–1); columns ending in `_pp` express percentage-point differences.

## Reproduce the analysis

The notebook is configured for **Google Colab**.

1. Open [`notebooks/01_data_collection.ipynb`](notebooks/01_data_collection.ipynb) in Google Colab using its GitHub import option.
2. If dependencies are missing, install them in a temporary setup cell: `%pip install pandas numpy matplotlib scipy jupyter`.
3. Run all cells in order. The setup automatically clones or updates this repository under `/content/` and loads `data/raw/SP1.csv`.
4. Check the printed snapshot counts (129 and 151 completed matches), then inspect the tables and charts. The notebook writes the results into the cloned repository's `outputs/` directory.

For exact historical comparisons, use the same CSV snapshot and configuration. The fixed random seed supports reproducibility in a consistent software environment; package versions are not pinned here. Running the full convergence analysis requires additional compute and memory. Generated local outputs are not automatically committed to GitHub.

## Limitations

- Only the current season's limited match history is used; venue-specific samples are particularly small. Strength estimates are not adjusted for opposition quality.
- Team strengths and match probabilities remain fixed throughout each simulated season. Injuries, transfers, tactical changes and changes in form are not explicitly modeled.
- Independent Poisson goals and independent future match draws are simplifying assumptions.
- The analytical method additionally assumes independent final points across teams; Monte Carlo retains shared-fixture dependence.
- Equal title credit is assigned to teams tied on points instead of applying official tie-break criteria.
- Model selection uses the same 46-match backtest across candidate configurations; the later 10-match evaluation shows weaker probability scores than the benchmark.
- A simulated probability of 0% means no title credit was observed in that run, not necessarily mathematical impossibility. More simulations reduce sampling error, not model bias.

## Author

**Álvaro Lombardia** — Business Analytics, Universidad Autónoma de Madrid.

An academic and portfolio project combining predictive analytics, probability modeling, simulation and data visualization.
