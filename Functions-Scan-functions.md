Currently, there are two scan functions available:
* One to perform a simple 1D excess hunt
* One to perform a signal injection test

## Common features

### The `is_hist` argument

All the scan functions can take distributions (`bkg`, `data` and `sig`) as input.

This distributions can be either row unbinned distributions, or binned histograms.

If the distributions are unbinned, you can specify it with the `is_hist` argument (`is_hist=False`).  
In this case, the distributions will be turned into binned histograms before performing the scan.  

If the distributions are already in histogram form, you must specify it (`is_hist=True`).

If the `is_hist` argument is not specified, all scan function will by default assume that the distributions are **not** in histogram form.

### The `keepparam` argument

There are many parameters that control the the behavior of pyBumpHunter scan functions.  
These parameters can be set in 2 way:
* By passing them to the function as arguments
* By setting manually the global parameter variables before calling the function

In order to differentiate these two cases, we introduce the `keepparam` argument.

If this argument is set as true (`keepparam=True`), then the function will use the parameters stored in the global variables.  
Thus, all the parameters given as arguments will be ignored.

If the `keepparam` argument is set to false (`keepparam=False`), then all the parameters stored in global variables will be overwritten by the one given in argument.  
Thus, if a parameter argument is not specified, it will be reset to its default value.

## `BumpHunter`

Function that perform a bump hunt on a 1D data distribution and compare it to a "expected" background distribution.

The `BumpHunter` function will generate many pseudo-experiment by sampling from the background and produce a local p-value distribution from which is built the BumHunter statistic distribution.

The global p-value is then calculated from this BumpHunter statistic distribution.

### Arguments

The `BumpHunter` function takes two distributions as input:
* `data`  
    The data on which the scan is performed

* `bkg`  
    The "expected" background used as a reference to be compared with data.

The `BumpHunter` function also use the following parameter arguments that can be used to overwrite the corresponding global parameter variables:
* 

### Results


## `SignalInject`

Function that perform a signal injection test in order to evaluate the sensitivity of the bump hunt to a given signal considering a given background.

The `SignalInject` function generate pseudo-experiment by sampling only from the background in order to produce a BumpHunter statistic distribution like in the `BumpHunter` function.

Then, the function generate pseudo-experiment using both background and signal in order to generate toys with a given signal strength.  
These distributions are scanned in order to produce a BumpHunter statistic distributions which is compared to the background only distribution to compute a global p-value and significance.

The process is repeated with a growing signal strength until the required number of sigmas is reached.

### Arguments


### Results