## **pyBumpHunter** : What is this thing ?

This is a python version of the BumpHunter algorithm, see [arXiv:1101.0390, G. Choudalakis](https://arxiv.org/abs/1101.0390), designed to find localized excess (or deficit) of events in a 1D distribution.

The main BumpHunter function will scan a data distribution using variable-width window sizes and calculate the p-value of data with respect to a given background distribution in each window. The minimum p-value obtained from all windows is the local p-value. To cope with the "look-elsewhere effect" a global p-value is calculated by performing background-only pseudo-experiments.

The BumpHunter algorithm can also perform signal injection tests where more and more signal is injected in toy data until a given signal significance (global) is reached.

## Available features

So far, pyBumpHunter can only scan a 1D data distribution to look for a excess with respect to background.  
[More about the Bump hunting feature](https://github.com/lovaslin/pyBumpHunter/wiki/Scan-functions).

pyBumpHunter can also perform the signal injection test by sapling from a given signal distribution.  
[More about the signal injection feature](https://github.com/lovaslin/pyBumpHunter/wiki/Scan-functions).

pyBumpHunter can also produce results similar to the one obtained with the (internal) C++ version of BumpHunter developped by the [ATLAS collaboration](https://atlas.cern/).  
[More about plot/print features](https://github.com/lovaslin/pyBumpHunter/wiki/Plot-print-functions).

## Dependencies

pyBumpHunter use only well known and easily accessible python libraries.  
Here is a little list of them:
* Numpy (for the speed)
* Scipy (for the stat)
* matplotlib (for the plots)

## TODO list

To be added in near future:
* A "deficit" mode in order to hunt for a deficit in data with respect to background
* Extend the bump hunting to 2D distributions

Thing that might (or not) be added some day:
* Full support for systematic uncertainties


## Contributor list

Louis Vaslin  
Julien Donini  
Samuel Calvet (c++ version expert)