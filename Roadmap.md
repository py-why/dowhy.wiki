# API changes 

## Current API
Say `model` is a CausalModel object. Then, the API contains four steps:
`
model=CausalModel(
        data, # Pandas Dataframe
        treatment, # Name of treatment column
        outcome, # Name of outcome column
        graph # Causal graph specified in gml
        )
identified_estimand = model.identify_effect(..)
estimate = model.estimate_effect(identified_estimand, ..)
model.refute(identified_estimand, estimate, ..)
`
Limitations of current API:
* Limited support for different estimands, like ATT, Conditional ATE
* Hard to support CATE estimation methods like double ML
* No support for data from different distributions and associated methods like invariant risk minimization
* Lack of any sensible defaults for new users

# Proposed new API
`CausalModel` 
* Api remains the same, but allow a special column in the `data` dataframe to denote the distribution or domain from which data can be collected.
* `graph` now allows incomplete graphs. All missing column names are ignored by default, but can be toggled to be considered as common causes of treatment and outcome (confounders). New parameter: `missing_nodes_as_confounders=false`.
* `graph` also (optionally) allows to specify confidence in each edge to convey uncertainty about causal relationships.

`identify_effect`
* Edge confidence is used to suggest a "recommended" identification strategy in addition to checking all strategies. 
* 

