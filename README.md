# Paulo Almeida

I'm a software engineer, and in 2027 I start an M.Sc. in Computational Modeling and Systems at Unimontes (State University of Montes Claros, Brazil). The two projects below deal with the same worry: a model can look good in evaluation and still be wrong once it is used, because the population changed or because the metric was measuring something else.

I have been building production software for more than eight years, mostly in C#/.NET and TypeScript. The research code is in Python.

## Research

### [Low-risk triage of in-hospital mortality under temporal drift](https://github.com/yihongz/triagem-baixo-risco-sus)

Final paper for my postgraduate course in Data Science at Unimontes. It tests whether a conformal rule for identifying low-risk hospital admissions keeps its safety guarantee on data collected after the model was trained, using public records from Brazil's national health system (SUS). I registered the hypotheses and the criteria that would refute them before downloading the 2026 data.

On 36,621 admissions from the first quarter of 2026, with the limit set at 5%, the rule released 64.9% of the admissions and 59 of the 1,345 deaths (4.4%, 95% CI 3.4% to 5.6%). The guarantee was not refuted, although the interval still leaves room for a true rate slightly above the limit.

### [Radar CPGF](https://github.com/yihongz/radar-cpgf)

Anomaly detection to prioritize audits of Brazilian federal government card spending. An early version reached a precision of 0.945, mostly because the model could see the information behind one of the rules used to evaluate it. The repository documents that leak and the others I found, a test of how much of each rule can be reconstructed from the features, and what the model still adds after the corrections. An atypical transaction is not evidence of fraud.

Both repositories are written in Portuguese.

## Interests

Conformal prediction, distribution shift and model evaluation. For the master's I plan to work on artificial intelligence and multiobjective optimization.

## Education

- M.Sc. in Computational Modeling and Systems, Unimontes (starting in 2027)
- Postgraduate courses in Data Science (Unimontes) and Software Architecture (Instituto Infnet)
- B.Eng. in Software Engineering (UniCesumar) and in Biomedical Engineering (FUNORTE)
