A loop holds complex transmission data of a resonator at a single temperature, power, and field value. It also may contain pulse and noise objects which correspond to the same experimental conditions.

# Properties
## Data
* **z:** The complex scattering parameter for the resonance loop (e.g. S21)

* **f:** The frequencies corresponding to the complex scattering parameter **z**. Much of the code assumes that this data is in GHz, though that should be configurable.

## State
* **power:** The microwave power on the feed line at the resonator in dB. This value can not typically be measured, so it is calculated from **power_calibration** - **attenuation**.

* **field:** The field value at the resonator.

* **temperature:** The temperature of the resonator.

* **f_center:** The median frequency of the data in **f**

## Calibration
* **attenuation:** The **power** is typically set by changing an attenuation. This variable keeps track of that value in dB.

* **power_calibration:** The **power** is computed from the attenuation by subtracting it from the **power_calibration**

* **offset_calibration:** If an IQ mixer was used to take the data, the mixer offset can be recorded here. 

* **imbalance_calibration:** If an IQ mixer was used to take the data, the mixer imbalance can be characterized with the data stored here. The data should be a MxN complex array containing beating IQ mixer data on the rows.

## Other
* **noise:** A list of all of the ```mkidcalculator.Noise``` objects in the loop

* **f_bias_noise:** A list of the bias frequency values for each noise object in the same order as **noise**

* **pulses:** A list of all of the ```mkidcalculator.Pulse``` objects in the loop

* **f_bias_pulses:** A list of the bias frequency values for each pulse object in the same order as **pulses**

* **max_energy_pulses:** A list of the maximum line energies for each pulse object in the same order as **pulses**

* **resonator:**  A reference to the resonator that this loop belongs to if it has been set

* **metadata:** Extra information about the data can be put into this dictionary.

# Useful Methods
* **add_pulses():** Safely add ```mkidcalculator.Pulse``` objects to the loop after the loop is created.

* **remove_pulses():** Safely remove ```mkidcalculator.Pulse``` objects to the loop after the loop is created.

* **add_noise():** Safely add ```mkidcalculator.Noise``` objects to the loop after the loop is created.

* **remove_noise():** Safely remove ```mkidcalculator.Noise``` objects to the loop after the loop is created.

* **lmfit():** Fit a model to the complex transmission data using the lmfit package.

* **fit_report():** Print summary information about the loop fit.

* **compute_energy_calibration():** Compute the response to energy calibration function from data in the pulse objects.

# Plotting
* **plot():** Plot the scattering parameter data using a subset of the following methods.
  * **plot_iq():** Plot the complex transmission data
  * **plot_magnitute():** Plot the magnitude of the complex transmission data
  * **plot_phase():** Plot the phase of the complex transmission data
  * **plot_iq_residual():** If the model has been fit, plot the complex residual.
  * **plot_magnitude_residual():** If the model has been fit, plot the magnitude residual.
  * **plot_phase_residual():** If the model has been fit, plot the phase residual.
* **plot_energy_calibration():** If a response to energy calibration has been made, it can be plotted with this method.
* **plot_spectra():** Plot a combined spectrum of a subset of the pulse responses in this loop.