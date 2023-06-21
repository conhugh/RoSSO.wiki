Connor:
* rename src folder
- Should get rid of wildcard imports
- Should delete deprecated folder in a single PR so we can come back to in repo history easily
- Finish adding docstrings to strat_viz.py
* create separate “shared results” folder, add Results to gitignore, create Results backup, delete Results contents

***

Yohan:
* ~~new virtual environment~~
* ~~setup.py~~
* spaghetti code/info wrangling
* rename test_spec to sim_spec or similar?
* upload package to PyPi.org (pip install RoboSurv)?


***

New Computational Work:
- Add and test new objective functions
- Figure out how to push scheduling (at least for learning rate) into Optax
- Will need a more organized comparison of optimizer performance
    - May require improvements to test_spec approach
- Accelerate computation further either via cloud or UCSB HPC hardware

Nice to have:
- Consider including multi-agent formulation for smaller graphs
- Consider sparsity-aware implementation of parametrization/gradient computation
- Consider enhancing constraint parametrization for acyclic graphs to include all knowledge
- Consider study of improved intitialization approaches