Connor:
-
* Update README to reflect recent repo reorg -- Done! ✅ 
* Add .vscode folder to .gitignore (ask Yohan first)
* Finish adding docstrings to strat_viz.py
* Try running optimization process on a GCP VM using free credits
* Run computation speed comparison for NFO vs regular, MCP vs LCPs
* Document purpose of wrapper functions and decorators for gradient computation
***

Yohan:
-
* spaghetti code/info wrangling (strat_opt.py)

***

Repository Cleanup/Maintenance:
- 

New Computational Work:
- Add and test new objective functions
- Figure out how to push scheduling (at least for learning rate) into Optax
- Will need a more organized comparison of optimizer performance
    - May require improvements to test_spec approach
- Accelerate computation further either via cloud or UCSB HPC hardware

Nice to have:
- Consider including multi-agent formulation for smaller graphs
- Consider optimization over both strategy and defense placement simultaneously
- Consider sparsity-aware implementation of parametrization/gradient computation
- Consider enhancing constraint parametrization for acyclic graphs to include all knowledge
- Consider study of improved initialization approaches

***

Paper results:
- SF graph with travel times
- multiagent on SF graph with travel times
- heterogeneous attack duration: simultaneously optimize defense placement and transition matrix
- 