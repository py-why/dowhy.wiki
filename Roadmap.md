This document outlines the roadmap for DoWhy as a base library for different causal tasks. While DoWhy has started out as a causal effect estimation library, the associated DoWhy capabilities of manipulating causal graphs, identification and refutation apply to a wide variety of causal tasks including prediction, counterfactual estimation, and attribution. Below we outline future directions for DoWhy that defines the planned core capabilities and show how combinations of the core capabilities can provide “recipes” for different causal tasks. 

This is a work-in-progress. We would love to have contributions and feedback from you to shape DoWhy. 
* If you would like to contribute to any of these features, use the corresponding project page and mark yourself, or start an issue if that's easier.
* If you would like to suggest any new features or changes, please start a discussion at https://github.com/py-why/dowhy/discussions

## What functionality should be in DoWhy

### Causal Tasks

A guiding principle is that if it is a fundamental causal task that will be useful to many downstream applications, then it belongs in DoWhy (e.g., effect estimation, attribution, causal prediction, counterfactual estimation). If it is a task that makes sense only in specific situations (e.g., optimizing a pipeline system), then it makes sense to use DoWhy as a base library but place the resulting functionality outside of DoWhy. Currently there are four high-level tasks we are planning for DoWhy:
1.	Effect estimation (“Forward” causal inference)
2.	Attribution (“Reverse” causal inference)
3.	Prediction
4.	Counterfactual estimation 

As an example of a task outside the scope of DoWhy (but where DoWhy can be used as a base library), consider model explanation and evaluation of bias in a model. Effect estimation or attribution in DoWhy can be repurposed to build a solution for model explanation or fairness, but those exist better in a separate library focused on ML responsibility.

### Functionalities

In addition, DoWhy should include certain core functionalities that enable the four tasks above. 
1.	Causal discovery (learning a graph)
2.	Building an SCM (fitting edges of the graph)
3.	Causal identification (checking if a desired quantity is estimable from data)
4.	Refutations (validate causal assumptions)
5.	Expressing causal assumptions in a user-friendly way (beyond graphs)
6.	Causal representation learning
7.	Generating interventional distribution (joint or targeted)

By combining these functionalities, different causal tasks can be performed.

## Other guiding principles for DoWhy
DoWhy aims to provide:
1. An easy, user-friendly API for common causal estimation tasks, e.g. effect estimation, prediction, root cause analysis, or counterfactuals
2. Components/methods that can be easily repurposed for new user-defined tasks or advanced scenarios
3. Task-independent functionality that can be exposed to external libraries that can use them downstream to solve new problems (e.g., using the causal model for active exploration or planning)
4. An API that is independent of any specific implementation, so that different (even external) methods can be seamlessly integrated or intermixed in a single analysis
5. An API that makes input signatures of each method explicit and makes it hard to mix incompatible methods


## Proposed API Changes

## Current projects

### Causal discovery
* Integrate causal discovery algorithms with DoWhy's `learn_graph` API (see [Project](https://github.com/py-why/dowhy/projects/6))
### Identification methods (see [Project](https://github.com/microsoft/dowhy/projects/2))
* 

### Estimation methods (see [Project](https://github.com/microsoft/dowhy/projects/3))
* Implement double-ml method
* Integration with econml for CATE

### Refutation methods (see [Project](https://github.com/microsoft/dowhy/projects/1))
* Synth-validation
* Prognostic scores as a balance check
* Bayesian model criticism

### Prediction methods
* Invariant risk minimization

