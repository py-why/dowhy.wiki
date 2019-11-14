Roadmap of the future updates to DoWhy, including API changes and new methods. 

Feel free to add your feedback on this Wiki page. We will be implementing the API in the next few months.

If you would like to contribute to any of these features, use the corresponding project page and mark yourself, or start an issue if that's easier.

If you would like to suggest any new features or changes, please raise an issue. 

# Major directions

The API changes and functionality additions below are largely focused towards the goals of:
1. Enabling better identification
2. Enabling heterogeneous treatment effect estimation
3. Supporting refutation and validation methods for these scenarios


# API Extensions

## Current API
Say `model` is a CausalModel object. Then, the API contains four steps:

`model=CausalModel(`  
        `data, # Pandas Dataframe`   
        `treatment, # Name of treatment column`  
        `outcome, # Name of outcome column`  
        `graph # Causal graph specified in gml`  
        `)`

`identified_estimand = model.identify_effect(..)`

`estimate = model.estimate_effect(identified_estimand, ..)`

`model.refute(identified_estimand, estimate, ..)`

Limitations of current API:
* Limited support for different estimands, like ATT, Conditional ATE
* Hard to support CATE estimation methods like double ML
* No support for data from different distributions and associated methods like invariant risk minimization
* Lack of any sensible defaults for new users

## Proposed new API
`CausalModel` 

* Api remains the same, but allow a special column in the `data` dataframe to denote the distribution or domain from which data can be collected.
* `graph` now allows incomplete graphs. All missing column names are ignored by default, but can be toggled to be considered as common causes of treatment and outcome (confounders). New parameter: `missing_nodes_as_confounders=false`.
* `graph` also (optionally) allows to specify confidence in each edge to convey uncertainty about causal relationships.

`identify_effect`

* Edge confidence is used to return a "recommended" identification strategy in addition to checking all strategies. 

`estimate_effect`

* Add an optional parameter `target_units` to specify the data subset on which treatment effect needs to be estimated. This will be string parameters for convenience functions such as ATT (Average treatment effect on the treated). In addition, a user may specify any subset of rows using the row numbers or a Pandas dataframe, corresponding to the Conditional Average Treatment Effect (CATE). A user may also specify a single row for this parameter, which would correspond to the Individual Treatment Effect (ITE).
* Add another optional parameter `heterogeneous_effect_vars` that specifies the columns across which to calculate the CATE. This can be a list of column names. 
* Simplify usage by recommending and using a default method based on the data available and the confidence from the identification step. Within the same identification strategy, decide between different methods based on suitability of methods to discrete or continuous variables and the bias-variance tradeoff.
* For all methods, return bootstrapped confidence intervals with clear explanation of what they mean.

`target_units` and `heterogeneous_effect_vars` can be used together. `target_units` restricts the analysis to the rows specified while `heterogeneous_effect_vars` can be used by a CATE algorithm to fit a model providing different effects for different units. As an example, `target_units` is useful for specifying ATT, and then `heterogeneous_effect_vars` can be further used to estimate heterogeneous effects among the treated units. 

`refute_estimate`

* Similar to `estimate_effect`, add an optional `target_units` parameter. By default, it is set to the same value from `estimate_effect` call.
* Rather than just subjective plots or yes/no, each method for `refute_estimate` returns a confidence interval on the estimate, based on the specific refutation.

`predict_outcome(input_dataframe)`

A new API call that predicts the outcome based on the treatment and confounders, ideally the Markov Blanket of the outcome. This is called directly after `CausalModel` and can also be refuted (the ideal is that accuracy of the prediction does not change with small changes to underlying distribution or some error in specifying the true causal graph).

`optimize_treatment_policy(input_dataframe)`
Another new API call that provides the best treatment for any new input such that the desired outcome is achieved. 

# New functionality

## Identification methods (see [Project](https://github.com/microsoft/dowhy/projects/2))
* ID* algorithm for identification 

## Estimation methods (see [Project](https://github.com/microsoft/dowhy/projects/3))
* Implement double-ml method
* Integration with econml for CATE

## Refutation methods (see [Project](https://github.com/microsoft/dowhy/projects/1))
* Synth-validation
* Prognostic scores as a balance check
* Bayesian model criticism

## Prediction methods
* Invariant risk minimization

