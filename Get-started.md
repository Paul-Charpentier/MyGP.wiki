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
In that directory, create the `out` directory. 
