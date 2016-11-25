# Julia-side push

The goal is to have all functionalities from the Python side, while greatly
enhancing the structure. In the meantime, basic compatibility is maintained on
the Python side, so that one can still solve the models.

At this stage we limit the available options to the minimum.
The following items are available to work on:

- AR1 decision rule

    Decision rules are defined on processes and/or discretized processes.

- Simulate methods for all processes

    `simulate(process; start=Vector{Float64}, T=40)::DataFrame`

- Simulate a model with a solution

    `simulate(model, dr; start=Vector{Float64}, T=40)::DataFrame`

- Solution algorithms

    - VFI (cleanup): 

        in a value function iterations, one can do any of the following actions: evaluate for n steps the current policy or improve the policy (do the maximization). If you evaluate the policy for one step each period, you have the traditional vfi, but if you evaluate the policy completely at each step you have the Howard improvement method. One can do a mix of both of them and we should expose both options cleanly.
    - PEA:
         
         definition of PEA in the literature is very unclear. The goal is to replicate the one that is in dolo.py and then find the right name...
    - perturbation (requires fix to AR1)

         there is a version in python for models where the shock is i.i.d. This should be easy to port to Julia (and I think Spencer has done it). But for it to work with AR1s, one needs to be able to take an AR1 model and convert it to the i.i.d. case.

- Distribution object:

    Here is how the type could look like:

        `Distribution(grid_endo, grid_exo, density)`   # sum(density)==1
        `Distribution(grid, density)`

    It can be constructed from observations by assigning each observation to the
    nearest gridpoint.

- Ergodic distribution:

    Given a model and a decision rule, one can compute the ergodic distribution
    of the states, either by simulating, or by solving a markov chain describing
    the transitions.

- Accuracy measures

# Cleanup and documentation

- Define which are the right options to pass to all methods, in a consistent and predictible fashion. (i.e. options for outer loop, for inner loop, for endo grid, etc.)

    - we have most of the options for the algorithms hardcoded somehow. Like maxit=700 before the start of the   loop. Before adding them to each method, I'd like to have a general view of the type of options we supply.

    - Avoid extreme julianisms like `BSpline(Quadratic(Reflect())), OnCell()` but maintain correct performances.

    - Document all user facing methods. Write a description for each algorithm (language independent).

- Move all examples in a separate repository (yaml and notebooks).

     a github repository that has only model examples and notebooks where people can try it without installing anything, using a docker image and mybinder.org.

# Improvements

## Language

Implement required changes in the yaml specification.

## API and internals

- add all kind of derivative to decision rules (w.r.t. states, coefficients, ...)
- use custom sparse matrices objects instead of 3d arrays
- use NLSolve.jl instead of basic newton (requires fix to NLSolve)
- allow for many types of interpolation (with Interpolations.jl or BasisMatrices.jl)

## Performance

Right now, the Julia methods are faster than Python for smaller models, and lag
behind for big ones. This is *not* a problem until there is an initial implementation
for everything. Then there are many possible avenues:

- improve vectorized evaluations of the model
- perform inplace computations where it matters
- implement a decision rule which precomputes the bases for tomorrows exogenous values (for AR1)

    the decision rule can be called either by `evaluate(dr, i:Int, x:Vector, y:Vector)`, where x and y are continuous values for exogenous and endogenous processes at which the rule is interpolated or by `evaluate(dr, i:Int, j:Int, y:Vector)` which means that `x` is equal to the `j-th` integration node reached from node `i`. Currently, no use is made of the knowledge that integration node are always the same, but one could use that to speed up computations. This would imply an implementation of a DecisionRule type, that would use basis matrices.

- use derivative information in some of the methods (e.g. one step value evaluation)

    the evaluate_policy could have one version that just solves one linear system