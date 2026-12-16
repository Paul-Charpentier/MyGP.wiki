# First get all the requirements
My implementation is based on the [RadVel](https://radvel.readthedocs.io/en/latest/) Kernels from Benjamin Fulton and [UltraNest](https://johannesbuchner.github.io/UltraNest/index.html) Nested sampling by Johaness Buchner. They are thus the main requirements of this code.  

On the first few lines, you can also see all the other dependency. If you don't have them already, get them using `pip`

# Specify your work directory

further down in the first few lines, specify your work directory 

```
# base work directory
CWD = "/media/pcharpentier/One Touch/wapiti_workflow/"
```
This implementation is built in a way to use `.rdb` files produced by [LBL](https://github.com/njcuk9999/lbl) from reduced SPIRou observations. 
Thus, work directory is organized as follow : 
```
wapiti_workflow
|-- lblrdb
|---- lbl2_GJ1289_GJ1289.rdb
|     lbl2_STARNAME_TEMPLATENAME.rdb
|     ......
|-- out
```
Since all the LBL `.rdb` are formated the same way, I've built the `__init__` function to load the data by only specifying the star's name and the variable names. To adapt it to your own implementation this is mainly where you have to do modifications. 

# Create your python file 
Create a python file to run the GP. The file `GP_GJ1289.py` of this repository is an example.  
## imports
on the first lines, import the following stuff 
```
import os
import warnings
import traceback

# Harmless warning caused by a system/pip Matplotlib mix (3D plots are not used here).
# Must come BEFORE matplotlib is imported.
warnings.filterwarnings("ignore", message="Unable to import Axes3D")

# One BLAS thread per process: must be set BEFORE numpy is imported,
# otherwise the parallel MCMC ensembles oversubscribe the CPU.
for var in ("OMP_NUM_THREADS", "OPENBLAS_NUM_THREADS", "MKL_NUM_THREADS"):
    os.environ.setdefault(var, "1")

import matplotlib
matplotlib.use("Agg")   # no windows: figures are only saved to disk
```
then import the main code : 
```
from GtemP import *
```
## Load data & initialization 
This implementation is built in a way to use `.rdb` files produced by [LBL](https://github.com/njcuk9999/lbl) from reduced SPIRou observations.
Since all the LBL `.rdb` are formatted the same way, I've built the `__init__` function to load the data by only specifying the star's name and the variable names.
```
CWD = "/media/pcharpentier/One Touch/wapiti_workflow/"

# (target, variable, variable_err)
TARGETS = [
    ('GJ1289', 'DTEMP3000', 'sDTEMP3000'),
]
```
Then define which sampler you want to use : 
```
# 'mcmc' (radvel/emcee) | 'ultranest' | 'dynesty-static' | 'dynesty-dynamic' | 'nautilus'
# Nested samplers also give the evidence -> evidence-based Bayes factor in the summary.
SAMPLER = 'ultranest'
```
Then we enter in the main function. Unless you know what you are doing, here are the only things you might change 

When initializing the GP object you can specify the output directory as an argument of the 'RadvelGP' function : `outdir='/media/pcharpentier/One Touch/GP_temp_config/out_radvel'` 

## Prior distribution 
If nothing specified the default prior are used.
 default priors are :
| parameter     | Prior                        |
| ------------- | ---------------------------- |
| gp_amp        | MLU(std(y), 2 y_ptp)         |
| gp_explength  | LU(t_av, 10 t_span)          |
| gp_per        | U(2, 200)                    |
| gp_perlength  | LU(0.1, 5)                   |
| gp_jit        | MLU(std(y), 2 y_ptp)         |
| gp_gamma      | U(y_mean-y_ptp,y_mean-y_ptp) |

but you can set manually the distribution of the priors
```
gp.set_prior('gp_perlength', 'jeffreys', 0.1, 2)
```
Set only the initial start value 
```
gp.set_param('gp_per', value=4.8621)
```
Both at the same time 
```
gp.set_param('gp_per', value=21.32, prior=('bounds', 6, 40))
```
you can also fix some hyperparameter
```
gp.fix('gp_per', value=4.8621)   
```

and that's it ! 
## Now just run the python file you've created and wait for the results ! 