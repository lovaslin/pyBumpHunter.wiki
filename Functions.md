There are two kind of functions in pyBumpHunter:
* [Scan functions](https://github.com/lovaslin/pyBumpHunter/wiki/Scan-functions)  
    Apply the BumpHunter algorithm to data according to a specific set of parameters.

* [Plot/print functions](https://github.com/lovaslin/pyBumpHunter/wiki/Plot-print-functions)  
    Use the results of the scan function to produce pretty plots and print results in a clear and concise way.

All these functions use pyBumpHunter global variables to store the parameters and store/access results.  
[More about global variables](https://github.com/lovaslin/pyBumpHunter/wiki/Global-variables).

## About multithreading

Nowadays, most machines (laptops, servers, ...) have multi-core CPUs, allowing us to run tasks in parallel.

Because it would be a waste not to profit of such feature, pyBumpHunter gives a option to use multithreading in order to speed-up the scan functions.

This feature can be enabled using the "Nworker" parameter.

This is a transparent features that doesn't require any fancy third party tools/library.

Just make sure you have enough ressources available on your machine.