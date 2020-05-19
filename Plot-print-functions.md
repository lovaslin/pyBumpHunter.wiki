There is a set of functions in pyBumpHunter which only purpose is to display the results of the last scan function called.  
Those functions use the parameters and results stored in pyBumpHunter global variables.  
[More about pyBumpHunter global variables](https://github.com/lovaslin/pyBumpHunter/wiki/Global-variables).

The results can be displayed either in text format (`stdout`) or as plots.

**Note:** Some of these functions use the same `is_hist` used by the scan functions ([see section](https://github.com/lovaslin/pyBumpHunter/wiki/Scan-functions)).


## Text format display functions

There are 2 function in pyBmpHunter that display results this way.

### `PlotBumpInfo`

Function that print the local information about the most significant bump in data.  
The position and width of the bump is given in number of bins.  
The displayed p-value and test statistic (t) correspond to the most interesting local values found during the scan.

This function doesn't take any argument, it only uses pyBumpHunter global variables in order to retrieve the results and parameters of the last scan performed.

### `PlotBumpTrue`

Print the global information about the most significant bump in data in real scale.  
The statistical information (min, max, mean) and the width is given in unit of the x-axis of the data distribution.  
The displayed p-value and significance correspond to the global values calculated from the full BumpHunter test statistic distribution.

#### Arguments

* `data`  
    The data distribution.  
    It must be the same that the one used when calling the last scan function.

This function also uses the `is_hist` argument mentioned previously as well as the pyBumpHunter global variables in order to retrieve the results and parameters of the last scan performed.


## Plot display functions

There are 4 functions to display different information in plot format.  
All the plotting features of pyBumpHunter are based on the [matplotlib library](https://matplotlib.org/).

### How to save plots ?

You can choose either to display directly the plot during execution (like in a jupyter notebook), or to save it in a file without interactive displaying (like when you run a script in batch mode).

This is controlled by the `filename` arguments common to all pyBumpHunter plotting functions.

If this argument is set to `None`, then the plot will be shown during execution.  
Thus, they will not be saved in a separate file.

If it is a string, then the plot is save in a file of the specified format.  
Thus, the plot will not be shown interactively.

If the `filename` argument is not specified, pyBumpHunter will by default try to show the plot during execution **without saving it** in a file.

### `PlotBump`

Function that plot the data and background histograms with the bump found by BumpHunter highlighted.  
The produced plot contains two histograms:
* The top histogram shows the background and data distributions.
* The bottom histogram shows the significance calculated by comparing each individual bins of the data and background distribution.

#### Arguments
In addition of the `filename` argument, the `PlotBump` function takes the following:
* `data`  
    The data distribution.  
    It must be the same that the one used when calling the last scan function.

* `bkg`
    The background distribution.  
    It must be the same that the one used when calling the last scan function.

This function also uses the `is_hist` argument mentioned previously as well as the pyBumpHunter global variables in order to retrieve the results and parameters of the last scan performed.


### `GetTomography`

Function that do a tomography plot showing the local p-value for every positions and widths of the scan window.  
Each tested window is shown as an horizontal lines which position and width match the ones of the corresponding windows.  

#### Arguments
In addition of the `filename` argument, the `GetTomography` function takes the following:
* `data`
    The data distribution.  
    It must be the same that the one used when calling the last scan function.

This function also uses the `is_hist` argument mentioned previously as well as the pyBumpHunter global variables in order to retrieve the results and parameters of the last scan performed.

### `PlotBHstat`

Function that plot the Bumphunter test statistic distribution together with the observed value of the data.  

#### Arguments
In addition of the `filename` argument, the `PlotBHstat` function takes the following:
* `show_Pval`
    Boolean specifying if you want the value of global p-value printed on the plot.  
    If `True`, the global p-value is added at the top (in the title).  
    Default to `False`.

This function also uses the pyBumpHunter global variables in order to retrieve the results and parameters of the last scan performed.

### `PlotInject`

Function that plot the evolution of the reached significance during the last signal injection performed.  
This plot shows the significance on the y-axis and the signal strength on the x-axis.

#### Arguments
The `PlotInject` function takes only the `filename` argument.

This function also uses the pyBumpHunter global variables in order to retrieve the results and parameters of the last scan performed.

**Note:**  
If the global variable `pyBumpHunter.str_scale` is set to `'log'`, then the `PlotInject` function will produce 2 plots : one with a linear scaled x-axis and one with a logarithmic scaled x-axis.  
Thus, in order to save the two plots, the `filename` argument must be a array-like containing 2 strings (one per plot).  
Otherwise, only the linear scaled plot is saved.