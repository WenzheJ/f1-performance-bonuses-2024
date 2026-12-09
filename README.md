# f1-performance-bonuses-2024
An exploratory analysis of the association between F1 drivers' season points and estimated performance bonuses in 2024.
# F1 Performance Bonuses and Season Points: 2024

## Overview

This project explores the association between F1 drivers’ season
points and estimated performance bonuses in 2024. It combines
official championship standings with publicly reported bonus
estimates to examine how sporting performance relates to
financial rewards.

## Research Question

Among the ten drivers covered by Forbes’ 2024 earnings estimates,
as reported by F1i, were higher season points associated with
higher estimated performance bonuses?

## Scope

- Season: 2024.
- Unit of analysis: one driver’s record for the season.
- Sample: ten drivers with bonus estimates in the selected source.
- Performance measure: total season points.
- Compensation measure: estimated performance bonuses, excluding
  base salaries, endorsements, and other commercial income.
- Constructor standings provide additional context about team performance.

## Planned Analysis

1. Collect and document the points and bonus data.
2. Standardize driver and constructor names and check the matches.
3. Visualize the relationship between points and bonuses.
4. Calculate a correlation coefficient and discuss the findings.

## Limitations

Bonus figures are media estimates, not verified contractual payments.
The sample covers ten high-earning drivers rather than all drivers.
Any association should not be interpreted as evidence that bonuses
cause better performance.

## Project Status

In progress. Data collection and analysis have not yet been completed.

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
