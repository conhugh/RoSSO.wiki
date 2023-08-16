Connor:
-
* Update README to reflect recent repo reorg -- Done! ✅ 
* Extend graph encoding/decoding to handle weighted env graphs
* Finish adding docstrings to strat_viz.py
* Try running optimization process on a GCP VM using free credits
* Run computation speed comparison for NFO vs regular, MCP vs LCPs
* Document purpose of wrapper functions and decorators for gradient computation

Yohan:
-
* Unit testing objective functions

***

Repository Cleanup/Maintenance:
- 

New Computational Work:
- Try using abs_Q_diff_sum as convergence metric (to avoid comp_P_param every iteration)
- Try jitting convg_check
- Will need a more organized comparison of optimizer performance
    - May require improvements to test_spec approach
- Accelerate computation further either via cloud or UCSB HPC hardware

Nice to have:
- Consider sparsity-aware implementation of parametrization/gradient computation
- Consider enhancing constraint parametrization for acyclic graphs to include all knowledge
- Consider study of improved initialization approaches

***

Paper results:
-
* SF graph with travel times
* multi-agent on SF graph (with travel times)
* heterogeneous attack duration: simultaneously optimize defense placement and transition matrix (mixed integer program might be problematic)
