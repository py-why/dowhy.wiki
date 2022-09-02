DoWhy's current API was designed for the effect estimation task. As the library expands to more tasks, we revisit some of the design decisions and propose an updated API. In particular, the most significant change is moving from an object-oriented API to a functional API. Beyond this change, our goal is to retain the current effect estimation API with exactly the same input-output signature while adding new API functions to include other tasks.

As you can see below, we envision two ways of achieving the each task: 1) the task-specific API, and 2) using a Graphical Causal Model (GCM). Having access to a fitted GCM simplifies the computation of almost every task, but it requires knowledge of the full causal graph. Hence if the full graph is known, we suggest using the GCM API. For most other tasks, the common API can be used.

Welcome your contributions and feedback. You can join in the discussion page [here](../discussions/429).

## Current API for effect estimation
DoWhy started out by using a CausalModel class for the effect estimation task, and the current API provides an easy four-step process. 
```Python
m = CausalModel(data, graph, ..)
identified_estimand = m.identify_effect()
estimate = m.estimate_effect(identified_estimand,                                                                 
                             method="dowhy.propensity_score_matching")
refute = m.refute_estimate(identified_estimand, estimate,
                           method="placebo_treatment_refuter")
```

However, different tasks may need to use the `CausalModel` differently. Further, object-oriented methods do not explicitly mention all the inputs required (e.g., the identification method does not require access to data). 

To make the function arguments explicit and avoid book-keeping inside the CausalModel class for different tasks, we propose switching to a functional approach. The idea is that the same end-user code will work in the new API, often just by replacing `CausalModel.method` with `dowhy.method([data,graph])` where one of the two parameters may be optional.

## New API proposal for effect estimation

### Effect inference API
```Python
# Ia. Create a networkx DiGraph as causal graph
# This can be later expanded to support ADMGs or other mixed graphs
# But the assumption is that the object will be a networkx Graph object or at least follows the basic graph interface that we define below.
causal_graph = networkx.DiGraph(...)
# Ia. [Alternative] uses causal discovery
# user can edit the graph after visualizing it, using standard networkx operations
...
# Ib. The user can validate whether the constraints from the graph are satisfied by data
validate = dowhy.refute_graph(causal_graph, data)

# II. Identify causal effect and return target estimands
estimand = dowhy.identify_effect(causal_graph
                                 action_node="X", 
                                 outcome_node="Y",
                                 observed_nodes=...)
# IIIa. Fit estimand
# Directly calling the causal estimator class
estimator = dowhy.LinearRegressionEstimator(estimand)
estimator.fit(data)

# IIIb. Estimate the target estimand using a statistical method.
estimate = estimator.estimate_effect(action_value=..., control_value=...)
# IIIb. Alternative. 
estimate = estimator.do(value=...) - estimator.do(value=...)
                                     
# IV. Refute the obtained estimate using multiple robustness checks.  
dowhy.refute_estimate(estimate, estimand, data, causal_graph,
                      method_name="random_common_cause")

```

### GCM-based API

```Python
# I. Create a networkx DiGraph as causal graph
causal_graph = networkx.DiGraph(...)


# II. Identify causal effect and return target estimands
estimand = dowhy.identify_effect(causal_graph
                                 action_node=["X1", “X2”], 
                                 outcome_node="Y",
                                 observed_nodes=...)

# III-pre. (optional) Assign causal models to nodes
dowhy.set_causal_model(causal_graph, "X", MyConditionalStochasticModel())

# IIIa. Auto-assign causal models to nodes and fit them to the data
scm = dowhy.fit_scm(causal_graph, data)

# IIIb. Estimate effect 
# do operation produces interventional samples
Y1 = dowhy.do(scm, estimand, input_values=[1])
Y0 = dowhy.do(scm, estimand, input_values=[1])
estimate = np.mean(Y1) – np.mean(Y0)

# IV. Refute estimate (same as before)
dowhy.refute_estimate(estimate, estimand, data, causal_graph,
                      method_name="random_common_cause")

```

### Extension for conditional average treatment effect estimation

#### Identify Effect

We add an extra 2 arguments to identify effect for CATE estimation.

```
estimand = dowhy.identify_effect(
    causal_graph, 
    action_node, 
    outcome_node, 
    grouping_nodes=null,     # for heterogeneous treatment effect or interaction analysis
                        # (i.e., pseudo-effect modifier or effect modifier)
    grouping_analysis=[none,correlational,causal]) # default is none
```
#### How does identify_effect change to support CATE?

If ```grouping_nodes``` is null, then ```grouping_analysis``` must be null as well.

If ```grouping_nodes``` is non-null, then ```grouping_analysis``` must not be null or none.

If ```grouping_nodes``` is ```"*"``` then:
1. ```grouping_nodes``` will be determined by (a) the potential effect modifiers as determined by the causal graph; and (b) the effect inference algorithm.

```grouping_analysis``` is intended to capture whether or not we are doing a heterogeneous effect analysis and, if so, whether we are doing a correlational analysis (i.e., a heterogeneous effect analysis where effect modifiers are treated as correlational definitions of subgroups) or a causal analysis of interactions between the main treatment and the effect modifiers.

If ```grouping_analysis``` is null or none, then identify_effect works as existing.  
1. ```grouping_nodes``` must be null as well.

If ```grouping_analysis``` is correlational, then we are analyzing $P(Y|do(action\_{node}),grouping\_{nodes})$:
1. identification happens as existing.
2. grouping_nodes are tested for being ancestors of the outcome and action nodes
> * throw error if they are descendants of outcome
>        * warn if they are ancestors of action nodes and d-separated from outcome by action nodes
>        * warn if they are descendants of action nodes but not descendants of any other nodes
>        * While the warnings above are valid questions to ask, unless the causal graph is missing an edge or node, there should little heterogeneity in this case (?)
3. Question? should a warning be thrown if the system is assumed to be additive?

If ```group_analysis``` is causal, then we are analyzing $P(Y|do(action\_{node}),do(grouping\_{nodes}))$:
1. this is more complicated.  we have to figure out appropriate control groups, etc.  At a minimum, there's a lot of checks to do on the grouping_nodes, similar to above.
2. initial "implementation" will be to throw an error. 
3. Q: an alternative to this API would be to add multiple action nodes for causal interaction analysis, and leave grouping only for correlational analyses



#### Estimate Effect

```
estimator = dowhy.LinearRegressionEstimator(estimand)
estimator.fit(data)

estimate = estimator.estimate_effect( 
                action_value = ..., 
                control_value = ...,
                grouping_values = ...)
```
##### How does estimate_effect change to support CATE?

If the ```grouping_values``` is null, then the estimand's group_analysis must have been none.

If the ```grouping_values``` is non-null, then the estimand's group_analysis must have been set to correlational or causal.

If ```grouping_values``` is ```*``` then the estimation algorithm will return heterogeneous treatment effects over algorithmically-determined groups.

If ```grouping_values``` is a single set of values, then estimate_effect will return the treatment effect over the specified group.  This set of values must have the dimensionality of ```grouping_{nodes}``` as specified in the identify_effect function.  If any value is given as ```*``` then the estimation  algorithm will return heterogeneous treatment effects over algorithmically determined subgroups.  If any value is given as a ```all``` then the estimation algorithm will return a heterogeneous treatment effect averaged over all values of that feature.  The returned estimate object includes a field identifying the subgroup.  If any value is a ```*```, then the returned value will be an array of estimates (since the algorithm may split the given value into algorithmically determined subgroups)

If ```grouping_values``` is a collection of value-sets, then estimate_effect will return treatment effect over each of the given groups, as described above.  The returned estimate object is an array of estimates, each including a field identifying the subgroup.  The returned array may not include elements for every requested group, and may include elements for groups that were not requested.



## API for new tasks: Causal Prediction

See [API Proposal for Causal Prediction](../wiki/API-Proposal-for-Causal-Prediction-(and-optionally-representation-learning))


## API for new tasks: Attribution
Our current plans include GCM-based attribution. Looking for suggestions on non-GCM based methods for causal attribution.

### GCM-based API
```Python
# Fit an SCM as before
# Analyze root causes from anomalous data.
anomaly_scores = dowhy.anomaly_scores(scm, potentially_anomalous_data)
# Perform interventional analysis on particular node. Both soft and hard(do) intervention supported.
intervention_samples = dowhy.intervene(scm, target_node="X", intervention_func)
# Attribute distribution changes
change_attributions = dowhy.distribution_change(scm, data, new_data)
```

## API for new tasks: Counterfactual Estimation

Counterfactuals do require access to a fitted GCM. 
### GCM-based API
```Python
# assume causal graph is provided
scm = dowhy.fit_scm(causal_graph, data)
identified_cf = dowhy.identify_counterfactual(scm, evidence, action, outcome)
cf = dowhy.estimate_counterfactual(identified_cf, data)
dowhy.refute_counterfactual(cf, model=scm)
```