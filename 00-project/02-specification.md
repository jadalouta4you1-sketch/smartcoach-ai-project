---
project_outline: "[[00-project/01-project-outline]]"
---
# SmartCoach AI: An Explainable Football Decision Support System for La Liga

## 1. Actors and permissions
| Role | Needs | Responsibility / access |
| --- | --- | --- |
| Coach / analyst | Prepare for a La Liga match and understand why the system recommends something | Browses the dashboard, selects match-ups, reads predictions, explanations and recommendations |
| Data maintainer (student) | Keep the local data current and correct | Runs the data import, checks the coverage and validation report |

The application is local and single-user, so there is no login. Only the data maintainer runs the import.

## 2. Use cases / user stories
### UC-01 Review the La Liga dashboard
- **Actor:** Coach / analyst
- **Precondition:** Data has been imported.
- **Main flow:**
  1. The actor opens the application.
  2. The system shows the league overview: table, recent form and key team indicators.
  3. The actor selects a team to see its team analysis.
  4. The actor selects a player to see the player analysis.
- **Alternative / error flows:** If a team or player has too few matches, the system shows the figure with a "Low evidence" label.
- **Postcondition:** No data is changed.

### UC-02 Analyse a match-up
- **Actor:** Coach / analyst
- **Precondition:** Data has been imported and the models are trained.
- **Main flow:**
  1. The actor opens Match Intelligence and selects a home and an away team.
  2. The system shows both teams side by side (form, goals, shots, xG where available, timing of goals).
  3. The system shows home/draw/away probabilities and the expected goals.
  4. The system shows the main factors behind the prediction in plain language.
  5. The system shows opponent-specific recommendations, each with its evidence label.
- **Alternative / error flows:** If both teams have no common history, the system uses league averages and says so. If the same team is chosen twice, the system asks for a different team.
- **Postcondition:** No data is changed.

### UC-03 Read why a recommendation was made
- **Actor:** Coach / analyst
- **Precondition:** A match-up is open (UC-02).
- **Main flow:**
  1. The actor selects a recommendation.
  2. The system shows the rule that fired, the numbers behind it, the sample size and the evidence label.
- **Alternative / error flows:** If the evidence is Low, the wording is conditional ("may", "suggests").
- **Postcondition:** No data is changed.

### UC-04 Refresh the data
- **Actor:** Data maintainer
- **Precondition:** The data sources are reachable.
- **Main flow:**
  1. The actor starts the import.
  2. The system reads the sources, maps team and player names, and validates the data.
  3. The system stores new matches and writes a coverage and conflict report.
- **Alternative / error flows:** If a source fails, the system keeps the existing data and reports the failure. If two sources disagree, the system keeps the higher-priority source and logs the conflict.
- **Postcondition:** The local database contains validated data and the source log is updated.

## 3. Functional requirements
| Requirement | Acceptance criteria | Priority |
| --- | --- | --- |
| The user can see a La Liga dashboard. | Given imported data, when the app opens, then the table, recent form and team list are shown. | Must |
| The user can see a team analysis. | Given a team, when it is selected, then its results, goals, shots and goal timing (six intervals) are shown. | Must |
| The user can see a player analysis. | Given a player with appearances, when selected, then goals, assists, minutes and rating (where available) are shown. | Should |
| The user can select a home and an away team. | Given two different teams, when selected, then the Match Intelligence view loads. | Must |
| The system predicts home/draw/away probabilities. | Given a match-up, when it is opened, then three probabilities sum to 1 and expected goals are shown. | Must |
| The system explains each prediction. | Given a prediction, then the main factors are shown with their effect (for example exp(β)) in plain language. | Must |
| The system gives opponent-specific recommendations. | Given a match-up, then each recommendation names the rule, the numbers and an evidence label. | Must |
| The system labels evidence strength. | Given any recommendation, then it shows Low, Moderate or Strong based on the sample size. | Must |
| The system imports and validates data. | Given the sources, when the import runs, then matches, events and stats are stored and conflicts are reported. | Must |
| The system uses no future data in training or evaluation. | Given a prediction "as of" a date, then only matches before that date are used. | Must |
| The system compares models. | Given the evaluation, then log loss, Brier, RPS and accuracy are reported for baseline, Model A, B1 and B2. | Should |
| The user can see the data coverage. | Given the data page or panel, then the sources, seasons and last update are shown. | Could |

Priority: **Must** = required for the final product; **Should** = important; **Could** = optional if time permits.

## 4. Business rules and constraints
| Rule or constraint | Rationale |
| --- | --- |
| Only La Liga data is used. | Keeps the scope manageable. |
| Only free data and free software are used; no paid AI and no deep learning. | Project constraint and explainability. |
| Predictions use only matches played before the "as of" date. | Prevents data leakage. |
| xG values from different sources are never mixed inside one model. | The two xG models differ (correlation 0.93, MAE 0.22 per team on 8 matches). |
| Team-level estimates are shrunk toward the league rate (starting prior strength: 10 matches). | Avoids overreacting to small samples. |
| A recommendation needs a minimum sample size; otherwise it is labelled Low and worded conditionally. | Honest uncertainty. |
| Goal timing uses six intervals: 0–15, 16–30, 31–45+, 46–60, 61–75, 76–90+. | Consistent timing analysis. |
| Model training uses the 11footy dataset; PitchAPI is used only for current detailed data. | PitchAPI terms are silent on caching and training. |
| The attribution and licence of 11footy (CC BY-NC 4.0) are respected; the app is non-commercial. | Licence compliance. |

## 5. User interface and workflow
The application has two pages. The **La Liga dashboard** shows the league table, recent form and team and player lists. Selecting a team or player opens its analysis. The **Match Intelligence** page has two team selectors, a side-by-side comparison, the prediction with probabilities, an explanation panel and a list of recommendations with evidence labels. Selecting a recommendation shows the rule and the numbers behind it.

Wireframe, Match Intelligence page:

```text
+--------------------------------------------------------------+
| SmartCoach AI    [Dashboard] [Match Intelligence]            |
+--------------------------------------------------------------+
| Home team [ v ]            Away team [ v ]                   |
+------------------------------+-------------------------------+
| Team comparison              | Prediction                    |
| form, goals, shots, timing   | Home 48%  Draw 27%  Away 25%  |
|                              | Expected goals 1.6 : 1.1      |
+------------------------------+-------------------------------+
| Why? main factors in plain language                          |
+--------------------------------------------------------------+
| Recommendations                         Evidence             |
| 1. ...                                  Moderate             |
| 2. ...                                  Low                  |
+--------------------------------------------------------------+
```

(The numbers in the wireframe are placeholders for layout only, not results.)

Wireframe, dashboard:

```text
+--------------------------------------------------------------+
| SmartCoach AI    [Dashboard] [Match Intelligence]            |
+------------------------------+-------------------------------+
| League table                 | Recent form / key indicators  |
+------------------------------+-------------------------------+
| Team list  ->  team analysis | Player list -> player analysis|
+------------------------------+-------------------------------+
| Data coverage: sources, seasons, last update                 |
+--------------------------------------------------------------+
```

## 6. Non-functional requirements
| Requirement | How it will be verified |
| --- | --- |
| Every prediction and recommendation is explainable in plain language. | Review of all rules and explanation texts with a test user. |
| Evaluation has no data leakage. | Automated test that checks every training set ends before the prediction date. |
| A match-up page loads in a reasonable time on a laptop (target to be measured in semester 2). | Timing measurement with representative match-ups. |
| The import can be re-run and gives the same result for the same input. | Automated test on a fixed sample. |
| A first-time user can open a match-up and read the explanation without documentation. | Observed usability test with a small set of users. |
| No API keys are stored in the repository. | Repository check and `.gitignore` review. |

## 7. Open questions and risks
| Question / risk | Impact | Owner | Resolution / decision |
| --- | --- | --- | --- |
| PitchAPI terms are silent on caching and model training; the upstream provider is not named. | Legal use of current data | Student | Train on 11footy only; ask PitchAPI for written confirmation; use PitchAPI for display of current data. |
| The free PitchAPI plan covers only the current and previous season. | Limited history from this source | Student | Use 11footy for history (2014/15–2025/26). |
| 11footy has a single maintainer; its 2026/27 data ended on 8 Nov 2026. | Data may become outdated | Student | Archive the release locally; use Open Matchday and Football-Data.co.uk as fallback. |
| PitchAPI has no standings endpoint and no fixtures after 5 Dec at test time. | Table and upcoming matches | Student | Compute the table from results; take fixtures from Football-Data.co.uk. |
| Player position ids are numeric codes; assists are not linked to goals; ratings exist only for current matches. | Player analysis depth | Student | Build a position mapping; keep player analysis simple (Should). |
| The xG models of two sources differ. | Model consistency | Student | Never mix xG inside one model. |
| A more complex model may not beat the simple one. | Model choice | Student | Report results as measured and keep the simple model if it is as good. |

A small pilot (142 matches merged from two sources, 0 conflicts) was run only as a smoke test; its numbers are preliminary and are not a result of the project.

## 8. Initial technical specification proposal
### Proposed solution
The system is one local Python application. Data providers feed a validation and mapping layer, which writes to a SQLite database. A feature builder creates "as of" features. Poisson and logistic models and the rule engine read these features. A Streamlit interface shows the two pages. A provider interface (capabilities, fetch matches, fetch match detail, source name, data-as-of date) lets a source be replaced without changing the rest.

### Technology direction
| Area | Candidate technology / approach | Reason for consideration | Open question / risk |
| --- | --- | --- | --- |
| Language and data | Python 3, Pandas, NumPy | Standard tools for data work | None |
| Models | scikit-learn, SciPy | Poisson and logistic regression with interpretable coefficients | Calibration of probabilities must be checked |
| Storage | SQLite | Local, no server, simple | Schema must be fixed early |
| Interface | Streamlit, Plotly | Fast to build two pages with charts | Layout limits compared with a full web framework |
| Data access | Requests | Simple HTTP calls to the PitchAPI | Rate limits (free plan: 15,000/day, 600/min) |
| Quality | pytest, Git | Tests and history | None |
| Deployment | Local laptop | Matches the project scope | None |

### Initial architecture sketch
```mermaid
flowchart LR
  S1[11footy] --> V[Validation and mapping]
  S2[PitchAPI] --> V
  S3[Football-Data.co.uk] --> V
  S4[Open Matchday fallback] --> V
  V --> DB[(SQLite)]
  DB --> F[Feature builder]
  F --> M[Poisson and logistic models]
  F --> R[Rule engine]
  M --> UI[Streamlit: dashboard and Match Intelligence]
  R --> UI
  U[Coach / analyst] --> UI
```

### Feasibility and technical risks
| Risk / assumption | Validation planned for semester 2 | Fallback approach |
| --- | --- | --- |
| Team and player names can be mapped between sources. | Build a team alias table and check all 2026/27 matches. | Use the 11footy names as the master names and fix manually. |
| Poisson models give useful, calibrated probabilities. | Walk-forward evaluation against a constant baseline. | Use the logistic model or the simple Model A. |
| Shots/xG and timing features improve the prediction. | Compare Model A, B1 and B2 with a paired bootstrap. | Keep Model A if the gain is not clear. |
| The rule engine gives stable recommendations on small samples. | Test shrinkage and minimum counts on past seasons. | Raise the minimum counts and show more Low labels. |
| PitchAPI can be used for current detailed data. | Request written confirmation of the terms. | Use Open Matchday and Football-Data.co.uk for current data. |
| Streamlit is enough for the two pages. | Prototype the Match Intelligence page first. | Use a simpler layout or another Python UI library. |
