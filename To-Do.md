Connor:
-
* Update README to reflect recent repo reorg -- Done! ✅ 
* Extend graph encoding/decoding to handle weighted env graphs
* Finish adding docstrings to strat_viz.py
* Run computation speed comparison for NFO vs regular, MCP vs LCPs
* Document purpose of wrapper functions and decorators for gradient computation

Yohan:
-

***

Repository Cleanup/Maintenance:
- cleanly handle choice of objective function (and associated parameters)
- maximize code reuse in strat_comp.py
- docstrings and comments

Nice to have:
- Consider implementing TSP heuristic for cyclic strategies
- Consider sparsity-aware implementation of parametrization/gradient computation
- Consider enhancing constraint parametrization for acyclic graphs to include all knowledge
- Consider study of improved initialization approaches

***

To Do (Dec.):
-

Next Steps:
- 1 .json file per optimization run
- Custom classes: ProblemSpec (if we see a compelling reason, we can add a lower level - OptimizationSpec)
- Trackers/metrics 
- User guide/documentation
- Can we just use value_and_grad() and eliminate compute_gradient()?

strat_comp.py:
- docstrings (big docstring for loss functions, 1-liner for others)

strat_opt.py:
- keep test_spec contents bundled and pass into run_test() - decide on best way to pass parameters to inner functions
- look into cleaner ways to unpack different sets of parameters for different objective functions (so we can pass the right parameters to grad functions)
- consider moving precomputation from run_test() into its own function
- consider moving gradient computation into its own function
- consider moving trackvals into their own function
- use incremental mean calculation in cnvg_check() for speedup!

test_spec.py:
- how can we make better use of the TestSpec object? (unpack method?)

- freeze polished snapshot
