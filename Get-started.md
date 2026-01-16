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