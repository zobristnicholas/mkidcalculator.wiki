This page discusses the main steps in analyzing noise data. The main objective here is to measure the power spectral density of the noise in the phase and amplitude directions. To see a full demonstration, check out the [noise decomposition notebook example](https://github.com/zobristnicholas/mkidcalculator/blob/master/examples/noise_decomposition.ipynb).

## Coordinate Transformation
First we must perform a coordinate transformation to turn I and Q traces into phase and amplitude traces. Transforming the data requires the noise object to be associated with a loop object. This happens automatically when loaded in by most methods, but the loop can be specifically set with ```noise.loop = loop```.

The loop object must be fit prior to the coordinate transformation (see [Loop Fitting](https://github.com/zobristnicholas/mkidcalculator/wiki/Loop-Fitting) for more info). Once fit, we can make the phase and amplitude traces.
```python
noise.compute_phase_and_amplitude(label="best", unwrap=False)
``` 
The label corresponds to the label used for the loop fit. ```"best"``` is the default which gets the fit with the lowest AIC. The noise is rarely high enough to warrant unwrapping the phase. However, if necessary it can be done with the ```unwrap``` keyword argument. The ```noise.p_trace``` and ```noise.a_trace``` attributes are now populated.

## Power Spectral Density Computation
The single-sided power spectral density of the noise data is computed using the [scipy.signal.welch](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.welch.html) method for each trace and then averaging the resulting PSDs together. Any keyword argument for that function can be used here, although sensible defaults are chosen.

One useful keyword argument to use is ```nperseg```, which allows you to increase the signal to noise of the estimate by decreasing the output frequency range.
```python
noise.compute_psd(nperseg=2000)
```

PSDs were generated for both the original and transformed coordinate systems, and the results of the computation can be seen using the ```plot_psd``` method. After the transformation, all of 1/f noise is in the phase direction and the amplitude direction contains a flat spectrum as expected.

```python
noise.plot_psd("iq")
noise.plot_psd("pa")
plt.show()
```
<img src="https://github.com/zobristnicholas/mkidcalculator/blob/master/docs/noise_psd_iq.png" width="500">
<img src="https://github.com/zobristnicholas/mkidcalculator/blob/master/docs/noise_psd_pa.png" width="500">

More options for the plots can be found in the method's docstring, and ```plt.show()``` may not be required if using _pyplot's_ interactive mode.
