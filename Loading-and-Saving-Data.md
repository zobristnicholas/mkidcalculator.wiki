This page describes how to load data into and save the _mkidcalculator_ IO objects. 

Each IO object has several different ways that data can be loaded. Each are achieved using different class factory methods.
```python
import numpy as np
import mkidcalculator as mc
```
## From a Data Set
Data sets can come in all shapes and forms. Data may be all in one file or spread across many. The ```from_file``` API allows flexible loading of these data sets into the IO objects.

Each IO object has a ```from_file``` method which can be told how to load in the data from a given file via it's ```data``` keyword argument. The object passed to ```data``` will tell the IO object how to load in each successive object in the IO hierarchy.

* The ```mc.Sweep.from_file``` method will load in its resonators with the ```mc.Resonator.from_file``` method.
* Each resonator will load in its loops with the ```mc.Loop.from_file``` method.
* Each loop will load in its data. Then it will load noise and pulse data associated with the loop with the ```mc.Noise.from_file``` and ```mc.Pulse.from_file``` methods.

See the docstrings for each method for details on how to write your own data object.
### Analogreadout Python Data
The default data set type is that used in the [analogreadout](https://github.com/zobristnicholas/analogreadout) Sweep GUI. No ```data``` keyword argument is needed in this case. Make sure to use the full path of the data files if they are not in the same directory as the analysis code.

The full sweep with all of the data can be loaded from the configuration file.
```python
sweep = mc.Sweep.from_file("config_sweep_191009_110130.npz")
```

Individual resonators can also be selected from the configuration file with the ```channel``` keyword argument which indexes the resonators.
```python
resonator = mc.Resonator.from_file("config_sweep_191009_110130.npz", channel=0)
```

Although not recommended, if only data from one loop, noise, or pulse acquisition is wanted, it can be loaded directly from the appropriate data file. For a Loop the ```channel``` keyword argument chooses which synthesizer the data was taken with. 
```python
loop = mc.Loop.from_file("sweep_0_0_0_0_191107_155650.npz", channel=0)
```
Similarly, the noise and pulse data can be loaded in directly from their data files. If off resonance noise data was taken, it can be accessed by using the ```index``` keyword argument (```index=0``` corresponds to the on resonance case).
```python
noise = mc.Noise.from_file("noise_0_0_0_0_191107_155650.npz", channel=0, index=0)
pulse = mc.Pulse.from_file("pulse_191107_185148.npz", channel=0)
```
### Legacy Matlab Data
To maintain backwards compatibility, data taken using the old Matlab Sweep GUI developed at Caltech in the 2000s can also be loaded. Again, use the full path of the configuration file if it's not in the same directory as the analysis code.
 ```python
sweep = mc.Sweep.from_file("sweep_config.mat", data=mc.io.legacy_sweep)
resonator = mc.Resonator.from_file("sweep_config.mat", data=mc.io.legacy_resonator)
loop = mc.Loop.from_file("sweep_config.mat", data=mc.io.LegacyLoop, channel=0, index=(0, 0, 0))
noise = mc.Noise.from_file("sweep_config.mat", data=mc.io.LegacyNoise, channel=0, index=(0, 0, 0), on_res=True)
noise = mc.Noise.from_file("pulse_config.mat", data=mc.io.LegacyNoise, channel=0)  # for noise from pulse data sets
pulse = mc.Pulse.from_file("pulse_config.mat", data=mc.io.legacy_sweep)
```
Here, the ```channel``` keyword argument picks the resonator, and ```index``` chooses the (temperature, attenuation, number). See the docstrings of the legacy data objects for more info on loading options.

## Python Data
Occasionally it is convenient to load in data to a Loop object directly from python data. This can be useful if the loop was, for example, generated programmatically instead of from a measurement. Every loop requires a complex scattering parameter, ```z```; frequency array, ```f```; attenuation level, ```atten```; field value, ```field```; and temperature, ```temp```. The last three items are used primarily for organizing the data and can be set to ```np.nan``` if not known.
```python
loop = mc.Loop.from_python(z, f, atten, field, temp)
```

## Widesweep Data
Often, when measuring the scattering parameters of many resonators, a single frequency sweep is taken. Multiple loops are stored all in the same file with no effort made to identify how to extract each resonator. The ```from_widesweep``` method is useful for this case. The default behavior of ```from_widesweep``` is to find the resonators using the data and its own algorithm. However, using the ```indices``` keyword argument, the resonator locations can be directly input or a custom algorithm can be supplied to find the indices.

To load in data in the format output from a Copper Mountain C1220 VNA, we can use the ```mc.io.copper_mountain_c1220_widesweep``` data class where we have specified the frequency bandwidth, ```df```, to assign to each resonator.
```python
sweep = mc.Sweep.from_widesweep("widesweep_file.txt", df, data=mc.io.copper_mountain_c1220_widesweep)
```
The default data class is for the [Mazin Lab's](http://www.mazinlab.org) segmented widesweep LabView code. 

## Pickled Object State
During the course of a computation with the IO objects it can be useful to save them. That way the objects can be loaded back in, and the analysis can be resumed without having to recompute old values. The objects are stored using the pickle module, so this format is not intended to be used for long term storage. Changes to the python version or _mkidcalculator_ code may cause old data to be unreadable. Always keep the code that was used for the analysis around so that it can be re-run if needed.

The syntax is detailed below where the ```sweep``` (```mc.Sweep```) can be replaced with any of the IO objects.
```python
sweep.to_pickle("saved_data.p")
sweep = mc.Sweep.from_pickle("saved_data.p")
```