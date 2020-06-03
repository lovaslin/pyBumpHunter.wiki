Here is the list of all the inner parameter variables available in the BumpHunter class.

## Histogram parameters

### `rang`  
Array-like of two floats specifying the x-axis range of the distribution to be considered in the histograms.
If `None`, the range is determined automatically when calling a scan function.  
Default to `None`.

### `bins`  
Specify the binning of the histograms. It can be either a positive integer or a array-like of floats.  
If integer (N), histograms are made with N even bins.  
If array-like (a), histograms are made with `len(a)-1` bins which edges correspond to the values of a.  
Default to `60`.

### `weights`  
Specify the normalization weights associated to the background events. It must be a array-like of float of the same dimension than the background distribution array.
If `None`, no normalization weight will be considered (same as an array of `1.0`).
Default to `None`.

**Note:**
See the note in the [scan functions section](https://github.com/lovaslin/pyBumpHunter/wiki/Scan-functions) about special use of the `weights` global variable.


## Scan parameters

### `mode`  
Specify if the algorithm should look for an excess or a deficit with respect to the reference background.  
It is a string which takes either `'excess'` or `'deficit'` as value.  
Default to `'excess'`.

### `width_min`  
Specify the minimum allowed width of the scan window in number of bins.  
Default to `1`.

### `width_max`  
Specify the minimum allowed width of the scan window in number of bins.  
If `None`, `width_max` is set to the total number of bins in the data distribution divided by 2 when calling a scan function.  
Default to `None`.

### `width_step`  
Number of bins by which the scan window width is increased at each step (in number of bins).  
Default to `1`.

### `scan_step`  
Number of bins by which the scan window position is shifted at each step (in number of bins).  
Can be either `'half'`, `'full'` or a positive integer.  
If, `'full'`, the scan step is equal to the current scan window width.  
If, `'half'`, the scan step is equal to the current scan window width divided by 2.  
Default to `1`.

### `Npe`  
 Number of pseudo-experiments to be sampled from the reference background distribution and scanned.  
Default to `100`.

### `Nworker`  
Number of thread to be run in parallel when scanning all the histograms (data and pseudo-data).
If less or equal to `1`, parallelism is disabled (only one thread).
Default to `4` (because most machines nowadays have at least a 4 core CPU).


## Signal injection parameters

### `str_min`  
Minimal signal strength to be injection in the background during signal injection (first iteration).  
Default to `0.5`.

### `str_step`  
Step by which the signal strength is increased at each iteration during signal injection.  
Default to '0.25'.

### `str_scale`  
Specify how the signal strength should vary during the injection. Can be either `'lin'` or `'log'`.  
If `'lin'`, the signal strength increase linearly starting at `str_min` with a step `str_step` (fine scan).  
If `'log'`, the signal strength increase according to a logarithmic scale starting at `10**str_min` (wide scan).  
**Note:** If 'log', the `str_step` parameter is ignored.  
Default to `'lin'`

### `sigma_lim`  
The minimum significance required after injection.  
The injection stops as soon as a significance greater or equal to `sigma_lim` is reached.  
Default to `5`.

### `signal_exp`  
Expected number of signal events used to compute the signal strength.  
If `None`, the expected number of signal event is derived from the signal distribution.  
Default to `None`.

### `flip_sig`  
Boolean specifying if the signal histogram should be flipped when running a signal injection in deficit mode.  
If the signal distribution is given as a histogram with negative bin yields, then it must be set to `False`.  
Otherwise, it must be set to `True`.  
Default to `True`.