---
name: JAD ALOUTA
neptun: PEJE99
id: "[project ID to be added]"
github: "[repository URL to be added]"
github_project: "[GitHub Projects board URL to be added]"
---
# SmartCoach AI: An Explainable Football Decision Support System for La Liga

SmartCoach AI is a local decision-support application for La Liga. It connects team analysis, player analysis, opponent-specific tactical recommendations and match predictions, and it explains every result in plain terms. Predictions come from transparent models (Poisson regression for goals, multinomial logistic regression for comparison), and recommendations come from a readable set of about 15–25 rules with evidence labels. The application has two pages: a La Liga dashboard and a Match Intelligence page. By the end of the project, a coach or analyst can choose a La Liga match-up and see the predicted outcome probabilities, the reasons behind them and the recommended tactical focus points.

## Objectives
- **Primary objective:** Deliver a working, explainable decision-support system for La Liga with a dashboard page and a Match Intelligence page.
- **Target users / stakeholders:** Football coaches and analysts (main users); the student as data maintainer; the supervisor and course staff as reviewers.
- **Measurable success criteria:**
  - A user can select any La Liga match-up and get home/draw/away probabilities with a written explanation of the main factors.
  - Models are evaluated walk-forward by season (log loss, Brier score, RPS, accuracy) against a simple baseline, and the results are reported as measured.
  - Every recommendation shows its supporting evidence (sample size and a Low / Moderate / Strong label).
  - The data import can be re-run and reports missing or conflicting data.
- **Constraints:** Software only; free data only (11footy, PitchAPI free plan, Football-Data.co.uk, Open Matchday as fallback); no paid AI and no deep learning; La Liga only; explainable methods only; runs locally; no credentials in the repository.

## Scope
### In scope
- La Liga dashboard (league overview, teams, form).
- Match Intelligence page (match-up analysis, prediction with explanation, opponent-specific recommendations).
- Team analysis and player analysis connected to the match-up.
- Poisson and logistic models with leakage-free walk-forward evaluation.
- A rule engine with evidence labels and shrinkage toward league averages.
- Local data import, validation and storage (SQLite).

### Out of scope
- Other leagues and competitions.
- Deep learning, paid AI services and paid data.
- Betting features and live in-match prediction.
- User accounts, cloud hosting and mobile apps.

## Notes
Two sources report xG from different models (checked on 8 shared matches: correlation 0.93, mean absolute error 0.22 per team), so xG values are never mixed inside one model. The terms of PitchAPI say nothing about caching or model training and the upstream provider is not named, so written confirmation is needed; model training uses the 11footy dataset (CC BY-NC 4.0). The free PitchAPI plan covers only the current and the previous season. These limits are documented in the specification.
