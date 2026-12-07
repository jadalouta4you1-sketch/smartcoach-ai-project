---
project_outline: "[[00-project/01-project-outline]]"
---

<!-- 5xl -->
# SmartCoach AI: An Explainable Football Decision Support System for La Liga

Author: JAD ALOUTA  
Neptun: PEJE99  
Supervisor: Ahmad Abdalla Mhd Mouayad  
Project ID: [to be added]

---

<!-- 2xl -->
[prmd.atom-forge.eu/docs](https://prmd.atom-forge.eu/docs)

---

## Problem

- Coaches prepare for a match with scattered numbers: results, shots, goals, player data
- Prediction tools usually give a number without a reason
- A coach cannot check or challenge a result that is not explained
- Team data, player data and opponent-specific advice are rarely connected

---

## Target users

- **Coach / analyst:** prepares for a La Liga match and needs clear, explained advice
- **Data maintainer (the student):** keeps the local data current and correct
- Single user, local application, no login

---

## Planned scope

- Two pages: La Liga dashboard and Match Intelligence
- Team analysis and player analysis connected to the match-up
- Opponent-specific recommendations with evidence labels (Low / Moderate / Strong)
- Match prediction with Poisson and logistic models, always with an explanation
- Free data and free software only
- **Out of scope:** other leagues, deep learning, paid AI, betting, live prediction

---

## Initial user journeys

1. Open the dashboard, see the league, pick a team and look at its analysis
2. Pick a home and an away team in Match Intelligence
3. Read the probabilities and the main factors behind them
4. Open a recommendation and see the rule, the numbers and the evidence
5. (Data maintainer) refresh the data and read the coverage report

---

## Next steps

- Finish the specification and the initial technical proposal
- Present the technical proposal (Presentation 2)
- Semester 2: build data layer, models, rule engine and the two pages
