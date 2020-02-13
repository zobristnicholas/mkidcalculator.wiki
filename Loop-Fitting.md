This page discusses how to fit resonator loops to a particular model. Custom models may be used by supplying them via the ```model``` keyword argument where applicable, but only one loop model is supplied with the package. The fitting is done using the [_lmfit_](https://lmfit.github.io/lmfit-py/) python module.

To see a full example checkout the [loop fitting notebook](https://github.com/zobristnicholas/mkidcalculator/blob/master/examples/loop_fitting.ipynb).

```python
import mkidcalculator as mc
from matplotlib import pyplot as plt
```

## S<sub>21</sub> Model
The default model class is ```mc.models.S21```, which describes a single pole resonator with additional parameters for the baseline transmission, phase offset, cable delay, and resonator nonlinearity.

### Useful Methods
* **model:** Evaluates the model at different frequencies from a set of fit parameters.
* **guess:** Guesses a set of good starting fit parameters from a set of data and determines which parameters to vary.  
Useful Options:
   * **offset:** If using an IQ mixer, this option specifies the mixer offset.
   * **imbalance:** If using an IQ mixer, this option specifies the mixer amplitude and phase imbalance.
   * **fit_imbalance:** The mixer imbalance can be fit if this keyword argument is set to True.
   * **nonlinear_resonance:** The resonator nonlinearity can be fit with this keyword argument.

## Fitting Loop Data
Loop data can be fit using the ```mc.Loop.lmfit``` method which requires a good starting guess. Assuming we already have a ```mc.Loop``` object loaded in, a fitting code might look like this:
```python
guess = mc.models.S21.guess(loop.z, loop.f, offset=loop.offset_calibration,
                            imbalance=loop.imbalance_calibration, nonlinear_resonance=True)
loop.lmfit(mc.models.S21, guess, label="my fit label")
``` 
The fit results are stored in the dictionary ```loop.lmfit_results``` with the supplied label as the key. The best fit according to the Akaike information criterion is automatically saved under the "best" key. The fit parameters can be extracted from the _lmfit_ minimizer result ```loop.lmfit_results["my fit label"]["result"].params```.

To see the results of the fit, use the ```loop.plot``` method. The ```fit_parameters``` keyword argument determines which parameters are displayed on the plot. Consult the docstring for more plotting options. ```plt.show()``` may not be required if plotting in the _pyplot_ interactive mode.
```python
loop.plot(plot_fit=True, calibrate=True, fit_parameters=("fr", "q0", "qc", "qi", "a", "chi2"))
plt.show()
```
<img src="https://github.com/zobristnicholas/mkidcalculator/blob/master/docs/resonator_fit.png" width="700">

## Helper Functions
Because of the IO hierarchy, many loop objects can exist in a sweep or resonator object. The above procedure becomes tedious if you want to fit all of the loops in these objects. Some helper functions are provided to compute these fits for all the loops in different ways, taking either a loop, resonator, or sweep object as the input.
### Basic Fit
The fit described above using the model guess function can be achieved slightly less verbosely via the ```mc.experiments.basic_fit``` helper function.
```python
mc.experiments.basic_fit(io_object, label="my fit label", guess_kwargs={"nonlinear_resonance": True})
```
### Linear Fit
A linear fit can be done using the best loop fit so far (presumably nonlinear) as a starting guess.
```python
mc.experiments.linear_fit(io_object, label="my fit label")
```
### Nonlinear Fit
A nonlinear fit can be done using the best loop fit so far (presumably linear) as a starting guess.
```python
mc.experiments.nonlinear_fit(io_object, label="my fit label")
```
### Power Fit
A fit can be done by using the best fits from nearby powers as a starting guess.
```python
mc.experiments.power_fit(io_object, label="my fit label")
```
### Temperature Fit
A fit can be done by using the best fits from nearby temperatures as a starting guess.
```python
mc.experiments.temperature_fit(io_object, label="my fit label")
```
### Multiple Fit
To do try all of the above guess types, use ```mc.experiments.multiple_fit```. A subset of the guess types can be selected using the ```extra_fits``` keyword argument.
```python
mc.experiments.multiple_fit(io_object, label="my fit label")
```
### Loop Fit Data
The fit parameter data for multiple loops can be extracted into _numpy_ arrays using the ```mc.experiments.loop_fit_data``` function. Keyword arguments exist to put bounds on each parameter, select a range of operating conditions, and choose which fit label to use.
```python
fr, qi = mc.experiments.loop_fit_data(io_object, parameters=("fr, "qi"))
```