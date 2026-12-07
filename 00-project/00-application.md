---
name: JAD ALOUTA
neptun: PEJE99
id: "[project ID to be added from the course brief]"
---
# SmartCoach AI: An Explainable Football Decision Support System for La Liga

## My interpretation of the brief
The project is a local software system that helps a football coach or analyst prepare for La Liga matches. It combines team analysis, player analysis, opponent-specific tactical recommendations and explainable match predictions in one application with two pages: a La Liga dashboard and a Match Intelligence page. Every output must be explainable, so the system uses transparent statistical models (Poisson regression, multinomial logistic regression) and a readable rule engine instead of black-box or deep-learning methods. Only free data and free software are used.

## Why I am a good fit for this project
I study Computer Science Engineering and I am interested in football analytics and in decision-support tools whose results a non-technical user can understand. The topic needs data handling, statistical modelling and a clear user interface, which lets me work on the whole chain from data to explanation.

## Relevant experience and background
I have worked with Python, data processing and web interfaces in coursework and personal projects. In the preparation of this project I already ran small data feasibility tests against free football data sources, so I know which data is available and which limits it has.

## Proposed approach
I would first build the data layer (import, validation, local database), then the prediction models with walk-forward evaluation, then the rule engine for recommendations, and last the two-page interface. Each step is checked with automated tests and with an evaluation that avoids data leakage. Results are reported as measured, including cases where a more complex model does not improve on a simple one.

## Initial plan
1. Define users, use cases, requirements and the data model.
2. Write the specification and the initial technical proposal.
3. Build the data import and the local database.
4. Implement and evaluate the prediction models and the rule engine.
5. Build the dashboard and Match Intelligence pages.
6. Test the system and evaluate usability with a small set of users.

## Additional information
I will keep a Git repository from the start and use issues and a GitHub Projects board to track work. The planned stack is Python, SQLite, scikit-learn and Streamlit.
