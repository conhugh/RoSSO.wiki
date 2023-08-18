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
* Enforce stationary distribution constraint
* Get ready to run code on Google cloud

***

Repository Cleanup/Maintenance:
- 

New Computational Work:
- Figure out why first iteration with each randomly initialized P matrix takes ~100 sec
- Will need a more organized comparison of optimizer performance
    - May require improvements to test_spec approach
- Accelerate computation further via cloud hardware

Nice to have:
- Consider sparsity-aware implementation of parametrization/gradient computation
- Consider enhancing constraint parametrization for acyclic graphs to include all knowledge
- Consider study of improved initialization approaches

***

Paper results:
-
* SF graph with travel times and stationary distribution constraint (Stackelberg, mean hitting time, return-time entropy)
* heterogeneous multi-agent on SF graph with travel times and stationary distribution constraint (Stackelberg, mean hitting time, return-time entropy)
* heterogeneous attack duration Stackelberg: co-optimize defense placement and transition matrix
