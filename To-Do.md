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
- C: Trackers/metrics 
- Y: Can we just use value_and_grad() and eliminate compute_gradient()? [UPDATE: yes]
- User guide/documentation

strat_comp.py:
- docstrings (big docstring for loss functions, 1-liner for others)

strat_opt.py:
- C: consider moving trackvals into their own function
- Y: use incremental mean calculation in cnvg_check() for speedup [UPDATE: makes no appreciable difference]

Eventually:
- freeze polished snapshot
- remove old files from repo 

***

ICRA Revisions:
- Add suggested references to intro [DONE]
- Emphasize that JAX hasn't been used much previously for multi-robot patrolling [DONE]
- Emphasize that results are for arbitrary graph topology [DONE]
- Mention that patrol strategy is computed offline and stored for sampling/route generation [DONE]
- Emphasize that multi-robot results are fully distributed (no communication required) [DONE]
- Emphasize that heatmaps show probabilities (transition matrix) [DONE]
- Mention that choice of defense budget in results is for direct comparison [DONE]
- Eqs. (10),(11) [DONE]
- Update RoSSO section to reflect latest oop version of codebase [TO DO]

Metric Tracking:
- Just pass (P, problem_params) to all metrics for now
- Start with memoryless (non-differential) metrics

Multi-Agent Index Handling:
- Check r dimension for weighted vs non-weighted objective functions
- Compare Connor's squeeze fix with mine

Low Priority:
- Run more instances to compare against MATLAB code
- Run more instances of multi-robot
- Consider exploring different budgets B




