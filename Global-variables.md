There are many global variables declared in pyBumpHunter. They are used to store the parameters defining the behavior of the [scan functions](https://github.com/lovaslin/pyBumpHunter/wiki/Scan-functions) and to store the results.

These variables are also used to by the [print/plot functions](https://github.com/lovaslin/pyBumpHunter/wiki/Plot-print-functions) to retrieve the results and parameters of the last scan performed.

## How to use the global variables ?

The global variable variables can be used as you would use a class.  
You can simply access it as follow:
```
import pyBumpHunter

print(pyBumpHunter.variable_name)
```

Thus, most of the parameters that can be passed as argument of the scan functions can be set by accessing its corresponding global variable.  
This allow for example to repeat a scan without having to reset all the parameters each time (see the [scan functions section](https://github.com/lovaslin/pyBumpHunter/wiki/Scan-functions) for more details).

It is also possible to access the results of the last scan function by accessing the results global variable, so you don't have to depend only on the builtin display functions of pyBumpHunter.

[See the full list of global parameter variables](https://github.com/lovaslin/pyBumpHunter/wiki/Parameter-variables).  
[See the full list of global result variables](https://github.com/lovaslin/pyBumpHunter/wiki/Results-variables).