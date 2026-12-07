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

## Specification summary

- Users: coach / analyst, data maintainer
- Goal: explained match preparation for La Liga
- Rules: only free data, no deep learning, no future data in evaluation
- Data decision: 11footy for history and training, PitchAPI for current detail, Football-Data.co.uk for fixtures, Open Matchday as fallback
- Known limits: PitchAPI terms silent on training, free plan has two seasons only, xG models of two sources differ

---

## Main user journeys and requirements

- **Must:** dashboard, match-up selection, prediction with probabilities, explanation, recommendations with evidence labels, data import with validation, no leakage
- **Should:** player analysis, model comparison
- **Could:** data coverage view
- Journey: select teams → read prediction → read why → open a recommendation

---

## Initial technical proposal

```mermaid
flowchart LR
  S[Data sources] --> V[Validation and mapping]
  V --> DB[(SQLite)]
  DB --> F[Feature builder]
  F --> M[Poisson / logistic models]
  F --> R[Rule engine]
  M --> UI[Streamlit pages]
  R --> UI
```

- Python, Pandas, scikit-learn, SQLite, Streamlit, pytest, Git
- Models A, B1, B2 grow step by step, compared by walk-forward evaluation
- Provider interface makes each source replaceable

---

## Semester-2 implementation plan

1. Repository, project board, SQLite schema, provider interface
2. Data import, name mapping, validation and coverage report
3. Feature builder with "as of" dates and leakage tests
4. Models A, B1, B2 and evaluation (log loss, Brier, RPS, accuracy)
5. Rule engine with shrinkage and evidence labels
6. Dashboard and Match Intelligence pages
7. Testing, usability check, documentation

---

## Open risks and next steps

- PitchAPI terms: ask for written confirmation; training uses 11footy
- 11footy has one maintainer: archive the release, keep the fallback sources
- Name mapping between sources: alias table, check on all current matches
- A complex model may not beat a simple one: report as measured
- Next: address feedback, start implementation in semester 2
