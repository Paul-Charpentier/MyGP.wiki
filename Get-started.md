# First get all the requirements
My implementation is based on the [TediGP](https://github.com/jdavidrcamacho/tedi) from João Camacho. It is thus the main requirement of this code. 
So download it and specify the path to it in the first few lines of the main file like this : 
```
import sys
sys.path.append(os.path.abspath("/media/paulch/One Touch5/GP_temp_config/TediGP"))
import process, kernels, means
```
On these first few lines, you can also see all the other dependency. If you don't have them already, get them using `pip`

# Specify your work directory

further down in the first few lines, specify your work directory 

```
# base work directory
cwd = "/media/paulch/One Touch5/wapiti_workflow/"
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

```
    def __init__(self, target, template, var, svar):
        self.post = []     #init log file
        self._target = target     #target name
        print('Target = ', self._target)
        self.post.append('Target = '+ self._target)
        self._filename = 'lbl2_' + target + '_' + template + '.rdb'     #file name (from target and template name)
        self._varname = var     #set variable name
        self._svarname = svar     #and it error
        print('Variable = ', self._varname)
        self.post.append('Variable = ' + self._varname)

        self.data = read_rdb_asdict(cwd + 'lblrdb/' + self._filename)     #load data file

        self.times = self.data['rjd']
        self.y = self.data[self._varname]
        self.yerr = self.data[self._svarname]
        self.outdir = cwd + 'out/'     #default out dir
```

# Create your python file 
Create a python file to run the GP. The file `GP_GJ1289.py` of this repository is an example.  
## imports
on the first lines, import the following stuff 
```
import warnings
warnings.filterwarnings("ignore")
from scipy import stats
from loguniform import LogUniform, ModifiedLogUniform
import sys
import os
```
then import the main code by specifying its path : 
```
sys.path.append(os.path.abspath("/media/paulch/One Touch3/GP_temp_config/")) #path to the code
from GtemP import *
```
## Load data & initialization 
This implementation is built in a way to use `.rdb` files produced by [LBL](https://github.com/njcuk9999/lbl) from reduced SPIRou observations.
Since all the LBL `.rdb` are formatted the same way, I've built the `__init__` function to load the data by only specifying the star's name and the variable names.
```
target = 'GJ1289' # target name
template = target          # template name (often the same as the target)

variable = 'DTEMP3000'      # select your metric
variable_err = 'sDTEMP3000' # select its errs

yourGP = GP_Object(target, template, variable, variable_err)
```
You can specify your output directory if you don't want to use the default one 
```
yourGP.outdir = '/media/paulch/One Touch3/GP_temp_config/out/' # your output directory
```
## Prior distribution 
you can symply use the default prior distribution using :
```
yourGP.default_hyperparam()
```
where default priors are :
```
self.n_eta1 = ModifiedLogUniform(y_sig, 2*y_ptp) #(Amplitude)
self.n_eta2 = stats.loguniform(t_av, 10*t_span)  #(Evolution timescale)
self.n_eta3 = stats.uniform(2, 200)              #(Rotation period)
self.n_eta4 = stats.loguniform(0.1, 5)           #(Smoothong Factor)
self.jitter = ModifiedLogUniform(y_sig, 2*y_ptp)
```
or can set manually the distribution of some or all the priors
```
yourGP.n_eta2 = stats.norm(300, 14)
yourGP.n_eta3 = stats.norm(38.8, 4)
```
you can also fix some hyperparameter
```
yourGP.fixed_params = {"n_eta1": None,
                       "n_eta2": 300,       # fixed
                       "n_eta3": None,
                       "n_eta4": 1          # fixed
                       "jitter": None      
                       }
```
## set-up the MCMC
set up the MCMC by setting the number of steps and the number of steps in the burn-in phase 
```
yourGP.run_emcee(niter=20000, discard=2000)
```
If not specified, Default are `niter=10000` and `discard=1000` . 

## save results
to save all the results, simply call 
```
yourGP.save_results()
```
and that's it ! 
## Now just run the python file you've created and wait for the results ! 