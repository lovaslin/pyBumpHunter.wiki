Currently, there are two scan functions available:
* One to perform a simple 1D bump hunt (either excess and deficit)
* One to perform a signal injection test

## Common features

### The `is_hist` argument

All the scan functions can take distributions (`bkg`, `data` and `sig`) as input.

This distributions can be either row unbinned distributions, or binned histograms.

If the distributions are unbinned, you can specify it with the `is_hist` argument (`is_hist=False`).  
In this case, the distributions will be turned into binned histograms before performing the scan.  

If the distributions are already in histogram form, you must specify it (`is_hist=True`).

If the `is_hist` argument is not specified, all scan function will by default assume that the distributions are **not** in histogram form.

### The `Mode`  argument

Specify if the algorithm must look for a excess or a deficit in the data.  
It can be either `'excess'` or `'deficit'`.

This argument is a parameter that overwrite the `pyBumpHunter.mode` global variable when required (see the `keepparam` argument bellow).

By default, pyBumpHunter look for an excess.

### The `keepparam` argument
* `Mode`  
    Specify if the algorithm must look for a excess or a deficit in the data.  
    It can be either `'excess'` or `'deficit'`.
    Overwrite the `pyBumpHunter.mode` global variable.
    Default to `'excess'`.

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
* `Rang`  
    x-axis range of the distributions to be considered for the scan.  
    If `None`, the range is derived automatically from the data distribution.  
    Overwrite the `pyBumpHunter.rang` global variable.  
    Default to `None`.

* `Width_min`  
    Minimal width of the scan window in number of bins.  
    Overwrite the `pyBumpHunter.width_min` global variable.  
    Default to `1`.

* `Width_max`  
    Maximal width of the scan window in number of bins.  
    If `None`, the maximal width is set to the total number of bins divided by two.  
    Overwrite the `pyBumpHunter.width_min` global variable.  
    Default to `None`.

* `Width_step`  
    Number of bins by which the scan window width is increased at each step (in number of bins).  
    Overwrite the `pyBumpHunter.width_step` global variable.  
    Default to `1`.

* `Scan_step`  
    Number of bins by which the position of the scan window is shifted at each step (in number of bins).  
    Can be either `'full'`, `'half'`, or a positive integer.  
    If `'full'`, the step is equal to the scan window width.  
    If `'half'`, the step is equal to the scan window width divided by two.  
    Overwrite the `pyBumpHunter.scan_step` global variable.  
    Default to `1`.

* `npe`  
    Number of pseudo-data distributions to be sampled from the reference background distribution.  
    Overwrite the `pyBumpHunter.Npe` global variable.  
    Default to `100`.

* `Bins`  
    Define the bins of the histograms. Can be ether a positive integer of a array-like of floats.  
    If integer (`N`), N bins of equal width will be considered.  
    If array-like of float (`a`), a number of bins equal to `len(a)-1` with the values of `a` as edges will be considered.  
    **Note:** If `is_hist` is True, then `Bins` is expected to be an array.  
    Overwrite the `pyBumpHunter.bins` global variable.  
    Default to `60`.

* `Weights`  
    Event weights for the background distribution. Can be either `None` or a array-like of floats.  
    If `None`,  no event weights will be considered (same as a array full of `1.0`).  
    **Note:** If `is_hist` is True, then `Weights` is expected to be a global normalization factor to be applied to the whole histogram.  
    Overwrite the `pyBumpHunter.weights` global variable.  
    Default to `None`.

* `NWorker`  
    Number of thread to be run in parallel when scanning all the histograms (data and pseudo-data).  
    If less or equal to `1`, the parallelism is disabled (only one thread).  
    Overwrite the `pyBumpHunter.Nworker` global variable.  
    Default to `4` (because most machines nowadays have at least a 4 core CPU).

* `Seed`  
    Seed for the random number generator.  
    If `None`, the seed is initialized using the system clock.
    Overwrite the `pyBumpHunter.seed` global variable.  
    Default to `None`.

### Results

The results produced by the `BumpHunter` function are stored in the following global results variables:
* `pyBumpHunter.global_Pval`

* `pyBumpHunter.significance`

* `pyBumpHunter.res_ar`

* `pyBumpHunter.min_Pval_ar`

* `pyBumpHunter.min_loc_ar`

* `pyBumpHunter.min_width_ar`

See the [global results variables section](https://github.com/lovaslin/pyBumpHunter/wiki/Results-variables) for a detailed description.


## `SignalInject`

Function that perform a signal injection test in order to evaluate the sensitivity of the bump hunt to a given signal considering a given background.

The `SignalInject` function generate pseudo-experiment by sampling only from the background in order to produce a BumpHunter statistic distribution like in the `BumpHunter` function.

Then, the function generate pseudo-experiment using both background and signal in order to generate toys with a given signal strength.  
These distributions are scanned in order to produce a BumpHunter statistic distributions which is compared to the background only distribution to compute a global p-value and significance.

The process is repeated with a growing signal strength until the required number of sigmas is reached.

### Arguments

The `SignalInject` function takes two distributions as input:
* `sig`  
    The signal to be injected over the background
* `bkg`  
    The "expected" background used as a reference to be compared with data.

In addition of all the parameter arguments used in the `BumpHunter` function, the `SignalInject` function uses the following:
* `Sigma_limit`  
    The minimum significance required after injection.  
    Overwrite the `pyBumpHunter.sigma_limit` global variable.  
    Default to `5`.

* `Str_min`  
    The minimum signal strength to inject in background (first iteration).  
    Overwrite the `pyBumpHunter.str_min` global variable.  
    Default to `0.5`.

* `Str_step`  
    Step by which the signal strength is increased at each iteration.  
    Overwrite the `pyBumpHunter.str_step` global variable.  
    Default to `0.25`.

* `Str_scale`  
    Specify how the signal strength should vary during the injection. Can be either `'lin'` or `'log'`.  
    If `'lin'`, the signal strength increase linearly starting at `str_min` with a step `str_step` (fine scan).  
    If `'log'`, the signal strength increase according to a logarithmic scale starting at `10**str_min` (wide scan).  
    **Note:** If `'log'`, the `str_step` parameter is ignored.  
    Overwrite the `pyBumpHunter.str_min` global variable.  
    Default to `'lin'`.

* `Signal_exp`  
    Expected number of signal events used to compute the signal strength.  
    If `None`, the expected number of signal events is derived from the `sig` distribution.  
    Overwrite the `pyBumpHunter.signal_exp` global variable.  
    Default to `None`.

* `Flip_sig`  
    Boolean specifying if the signal should be flipped when running in deficit mode.  
    Overwrite the `pyBumpHunter.flip_sig` global variable.  
    Ignored in excess mode. Default to True.

### Results

In addition of the global result variables used by the `BumpHunter` function, the `SignalInject` function store its results in the following global variables:
* `pyBumpHunter.signal_ratio`

* `pyBumpHunter.signal_min`

* `pyBumpHunter.data_inject`

* `pyBumpHunter.sigma_ar`

See the [global results variables section](https://github.com/lovaslin/pyBumpHunter/wiki/Results-variables) for a detailed description.

The global result variables `SignalInject` share with the `BumpHunter` function are filled with the results obtained during the last injection iteration (when the required sigma limit is reached).

