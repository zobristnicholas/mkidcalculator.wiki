This page discusses how to use the Sweep class. A sweep consists of a number of resonators which may have data taken at multiple temperatures, powers, and field values. This is the most general io object in the module and is typically used to contain all of the data from an experiment.

# Loading and Saving
There are several different ways that data can be loaded into the Sweep object achieved using different class factory methods.
```python
import mkidcalculator as mc
```
## From a Data Set
Data sets can come in all shapes and forms. Data may be all in one file or spread across many. The ```from_file``` API allows flexible loading of data sets.
### Analogreadout Python Data
Data taken using the [analogreadout](https://github.com/zobristnicholas/analogreadout) Sweep GUI can be loaded from the sweep configuration file. Use the full path of the configuration file if it's not in the same directory as the analysis code.
```python
sweep = mc.Sweep.from_file("config_sweep_191009_110130.npz")
```
### Legacy Matlab Data
To maintain backwards compatibility, data taken using the old Matlab Sweep GUI developed at Caltech in the 2000s can also be loaded. Again, use the full path of the configuration file if it's not in the same directory as the analysis code.
 ```python
sweep = mc.Sweep.from_file("sweep_config.mat" data=mc.io.legacy_sweep)
```
The _data_ keyword argument controls how data is translated from the data files to the class. A custom method may be provided to load in arbitrary data. See the docstring for ```mc.Sweep.from_file``` for more details.
## Widesweep Data

## Current State

# Properties
```python
sweep.resonators 
sweep.f_centers
```

# Useful Methods