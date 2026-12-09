# F1 Performance Bonuses and Season Points: 2024

## Overview

This project explores the association between F1 drivers' season points and estimated performance bonuses in 2024. It combines official championship standings with publicly reported bonus estimates to examine how sporting performance relates to financial rewards.

## Research Question

Among the ten drivers covered by Forbes' 2024 earnings estimates, as reported by F1i, were higher season points associated with higher estimated performance bonuses?

## Scope

- Season: 2024.
- Unit of analysis: one driver's record for the season.
- Sample: ten drivers with bonus estimates in the selected source.
- Performance measure: total season points.
- Compensation measure: estimated performance bonuses, excluding base salaries, endorsements, and other commercial income.
- Constructor standings provide context; the analysis does not estimate an effect adjusted for constructor performance.

## Methods

The analysis uses Python in Google Colab to check missing values and duplicate rows, match bonus estimates to driver standings by season and driver, and add constructor standings through a driver-to-constructor mapping. All ten bonus records match successfully.

A scatter plot shows points against estimated bonuses in millions of US dollars. Pearson correlation measures their linear association, while Spearman correlation compares their ranks. The rank comparison uses ranks within the ten-driver sample, with average ranks for ties.

## Findings

| Measure | Result |
| --- | ---: |
| Drivers in the analysis | 10 |
| Pearson correlation | 0.785 |
| Spearman correlation | 0.888 |

Higher season points are associated with higher estimated bonuses in this sample. However, the rankings do not align exactly. Max Verstappen has the most points (437), while Lando Norris has the highest estimated bonus ($23 million). Oscar Piastri ranks fourth in points but second in estimated bonuses.

Lewis Hamilton and Pierre Gasly each have an estimated bonus of $2 million and share an average bonus rank of 9.5. These differences describe the reported estimates; they do not establish the reasons for differences in pay.

![Season points and estimated performance bonuses](figures/points_vs_bonus_2024.png)

![Points rank compared with estimated bonus rank](figures/points_vs_bonus_rank_2024.png)

## Limitations

Bonus figures are media estimates, not verified contractual payments. F1i reports Forbes' estimates and is not an independent confirmation of them. The sample covers ten high-earning drivers rather than all 2024 drivers, so the results should not be generalized to the full grid.

This is a descriptive analysis of one season. Contract terms, constructor performance, and other factors may contribute to the association. It does not show that bonuses cause better performance or that each additional point earns a fixed bonus.

## Repository Structure

```text
data/
  raw/
    driver_standings_2024.csv
    driver_bonuses_2024.csv
    constructor_standings_2024.csv
  processed/
    driver_analysis_2024.csv
    driver_rank_comparison_2024.csv
figures/
  points_vs_bonus_2024.png
  points_vs_bonus_rank_2024.png
notebooks/
  f1_performance_bonuses_2024.ipynb
```

## Run the Analysis in Google Colab

1. Download the [notebook](notebooks/f1_performance_bonuses_2024.ipynb) and the three CSV files in [data/raw](data/raw).
2. Open Google Colab and upload the notebook.
3. Run the first code cell and upload all three raw CSV files when prompted. Keep their original filenames.
4. Run the remaining cells in order. The notebook uses pandas, matplotlib, and seaborn, with SciPy supporting the Spearman calculation.
5. The final cell exports the processed tables and figures as a ZIP download.

The notebook uses Colab's upload and download features. Moving it into the notebooks folder does not change the manual upload workflow. Saved outputs are included for readers who want to inspect the results without rerunning the analysis.

## Project Status

The initial exploratory analysis is complete, including data matching, correlation calculations, two figures, and exported analysis tables.

## Data Sources

- Driver standings: [Official Formula 1 results](https://www.formula1.com/en/results/2024/drivers).
  The CSV contains all 24 drivers listed in the final 2024 standings.

- Bonus estimates: [F1i — Formula 1's top 10 highest earners in 2024](https://f1i.com/news/527642-formula-1s-top-10-highest-earners-in-2024.html).
  F1i reports estimates originally produced by Forbes.
  The CSV includes only the bonus column for the ten listed drivers.
  Values are recorded in US dollars and exclude base salaries.
  These are media estimates, not verified payments.

- Constructor standings: [Official Formula 1 results](https://www.formula1.com/en/results/2024/team).
  The CSV covers all ten constructors in the final 2024 standings.
  Constructor names are shortened for consistency; points and
  championship positions are preserved from the official table.
