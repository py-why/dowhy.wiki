## Latent variables

Users should have the ability to specify the existence of latent variables and how they interact with observed variables.

```Python
context = Context(
                variables={'A', 'B', ...},
                latents={'B'},
                data=df, # assert variables - set(df.columns) == latents
                ...
)
```
It is not clear how many existing algorithms would use such information, but we might modify these algorithms such that the do.




## Bayesian priors

```Python
# Pseudocounts for Dirichlet priors
context = BayesianContext(
                data=df,
                included_edges=included_df,
                excluded_edges=excluded_df,
                prior={
                    "pseudocounts": 10 
                }
)

from dowhy.discovery import learn_graph
from dowhy.discovery.scorebased import BDE
bde=BDE()
causal_graph = learn_graph(context, method=bde)

# Edgewise-priors

prior_df = pd.DataFrame([
    ['A', 'B', .7],
    ['B', 'C', .6]
], columns = ['from', 'to', 'prob'])

context = BayesianContext(
                prior={
                    "pseudocounts": 10, 
                    "edgewise": prior_df 
                },
                data=df
)
graph = learn_graph(context, method=bde)
```

## Other context

The context abstraction should free developers to innovate on new ways to elicit domain knowledge and constraints from the users. Some examples that are not fully flushed out that come to mind is partial knowledge of non-ancestors, or non-descendants.

```Python
context = NonRelationContext(
             non_descendants=[('a', 'b'), ('a', 'c')],
             non_ancestors=[('b', 'd')])
```

Whether or not the context is used is subject to the underlying algorithms that are passed the context.

# Algorithm-as-argument

Another strength of DoWhy is how it makes the choice of estimator algorithm an argument to a function.  The algorithm-as-argument pattern reduces the focus on the algorithm, enables the user to focus on the assumption, and empowers the user to compare results of different algorithms.  This spec proposes a similar approach for specifying the learning algorithm.

```Python
# Constraint-based
from dowhy.discovery import learn_graph
from dowhy.discovery.contraintbased import PC, GS

discoverer1= PC(test="chi-squared", alpha=.05)
discoverer2= GS(test="chi-squared", alpha=.05)

cpdag = learn_graph(
        context,
        method=discoverer1
)
cpdag = learn_graph(
        context,
        method=discoverer2,
)

from dowhy.discovery.scorebased import BIC

# Score-based
cpdag = learn_graph(
        context,
        method=BIC()
)

from dowhy.discovery.hybrid import mmhc

# Hybrid (e.g. max-min hill climbing)
discovery = mmhc(maximize="bic", search="hill-climbing", restrict="chi-squared", alpha=.05)
cpdag = learn_graph(
        context,
        method=discovery
)
