# Adelle Birsu Balaban

**MSc Business Analytics — Bayes Business School, City, University of London.**

I build analyses that end in a decision someone can act on, and I write down what the data
cannot tell them. Most of what is here is Python and R: credit and risk models, experiment
design, segmentation, and the data engineering that has to sit underneath them.

---

## What I'm working on

**MSc dissertation — [vacancy-chains-europe](https://github.com/birsu1123/vacancy-chains-europe).**
Reconstructing managerial vacancies across the top five European football leagues as an
embedded absorbing Markov chain: 1,345 chains, 154 realised vacancy-to-vacancy links, an
expected multiplier of ≈1.13 against the classical ≈3.0 benchmark. The interesting part is
what it cannot establish — the first-order model matches the mean chain length but not its
shape, and no model separates from the others out of sample.

Everything here is coursework, dissertation work or self-directed practice, rebuilt to
portfolio standard: a clean clone runs it, dependencies are pinned, and the figures are
generated from committed tables rather than pasted in by hand.

---

## Selected work

| Repository | The question | What came out of it |
|---|---|---|
| [challenger-credit-decision-audit](https://github.com/birsu1123/challenger-credit-decision-audit) | Can a new lender serve the applicants an incumbent bank rejects? | Recovered the bank's rule (employed **and** score above ~600), sized the 433 applicants it turns away on rule-bluntness, and found the model **widens** a gender gap the raw decisions did not have (disparate impact 0.94 → 0.83). ROC-AUC 0.93 — which means faithful imitation, not credit skill. |
| [telepass-insurance-conversion](https://github.com/birsu1123/telepass-insurance-conversion) | What makes a quote convert? | 23k insurance quotes; logistic regression against neural nets, and why AUC caps at 0.73 — ecosystem engagement beats demographics as a signal. |
| [vacancy-chains-europe](https://github.com/birsu1123/vacancy-chains-europe) | How do managerial vacancies propagate through a five-league labour market? | 18% of moves cross a border — invisible to any single-country frame; elite-club vacancies propagate 27% further than lower-tier ones, and the multiplier stays in 1.11–1.16 across ten governed re-runs. |
| [uber-express-pool-experiment](https://github.com/birsu1123/uber-express-pool-experiment) | Does a 5-minute wait pay for itself? | Boston switchback experiment: six hypotheses, t-tests + regression + random forest, and the reason the operational cost saving never reaches the rider. |
| [car-price-regression](https://github.com/birsu1123/car-price-regression) | Which car attributes actually carry price signal? | 205 cars, multiple regression, and why brand premia concentrate in four badges — plus how log-transforming price repairs the diagnostics without changing the story. |
| [academic-research-assistant](https://github.com/birsu1123/academic-research-assistant) | Can a retrieval assistant keep its citations honest? | A RAG research assistant: ingestion, retrieval, and answer generation built to point back at the source rather than paraphrase it. |

---

## How I work

- **Reproducible first.** Pinned versions, fixed seeds, one command from a clean clone.
  If a step needs network or a manual decision, the README says so instead of hiding it.
- **Negative results stay in.** A stacking ensemble that beats a single tree by 0.0007 is
  reported as tying, not as winning. The shape misfit in the dissertation is a stated
  limitation, not something I refit until it passed.
- **Decisions, not dashboards.** Every model is tied to the choice it informs and to the
  cost of being wrong — the threshold comes from the cost ratio, not from 0.5.
- **Fairness is tested, not assumed.** Clean labels are not evidence of a clean model.

## Tools

Python (pandas, NumPy, scikit-learn, XGBoost, SHAP, Plotly, Shiny, Keras) · R (tidyverse, Quarto) ·
SQL · PostgreSQL · MongoDB · Git · LLM/RAG pipelines

---

## Contact

- GitHub: [@birsu1123](https://github.com/birsu1123)
- LinkedIn: www.linkedin.com/in/idil-birsu-balaban
- Email: balabanbirsu@yahoo.com
