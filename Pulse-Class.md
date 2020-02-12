A pulse object is used to hold pulse traces corresponding to a loop object and to manipulate it.

# Properties
## Data
* **f_bias:** The bias frequency for the data set.

* **i_trace:** The IQ mixer in phase digitized signal.

* **q_trace:** The IQ mixer quadrature signal.

* **attenuation:** The attenuation associated with the dataset.

* **sample_rate:** The sample rate of the IQ data.

* **energies:** The known pulse energies in this data set.

* **metadata:** Extra information about the data can be put into this dictionary.

## Derived
* **p_trace:** The IQ mixer digitized data in the phase direction.

* **a_trace:** The IQ mixer digitized data in the amplitude direction.

* **responses:** The detector responses computed with **compute_responses()**.

* **peak_indices:** The index in each trace corresponding to the peak computed with **compute_responses()**.

* **template:** The pulse template for the phase and amplitude responses.

* **optimal_filter:** The 2D phase and amplitude filter computed with **compute_filters()**.

* **optimal_filter_var:** The expected variance of the optimal filter response estimate.

* **p_filter:** The phase filter computed with **compute_filters()**.

* **p_filter_var:** The expected variance of the phase filter response estimate.

* **a_filter:** The amplitude filter computed with **compute_filters()**.

* **a_filter_var:** The expected variance of the amplitude filter response estimate.

* **mask:** A mask that can be used to select a subset of responses.

* **spectrum:** A dictionary containing information about the computed spectrum of the pulse data.

* **resolving_power:** If the spectrum has been computed this attribute holds the resolving power of the highest pulse energy.

## Other
* **loop:** A reference to the loop that this pulse object belongs to if it has been set
* **noise:** A reference to the noise that corresponds to this pulse object if it has been set

# Useful Methods
* **compute_phase_and_amplitude():** The phase and amplitude data can be computed from the I and Q data with this method if the pulse object's corresponding loop has been fit.

* **make_template():** Compute the phase and amplitude template from the pulse traces.

* **make_filters():** Make filters for the phase, amplitude, and both phase and amplitude from the noise PSDs and template.

* **compute_responses():** Compute the pulse responses from the traces.

* **characterize_traces():** The each trace may be characterized with this method so that the below methods can mask unwanted data.
  * **mask_peak_indices():** Mask data that don't have this range of peak indices.
  * **mask_prepulse_mean():** Mask data that have a prepulse mean outside of this range.
  * **mask_prepulse_rms():** Mask data that have too high of a prepulse RMS.
  * **mask_postpulse_min_slope():** Mask data that have a too large of a negative slope after the peak index.
  * **mask_integral():** Mask data with an integral outside of this range.

* **compute_spectrum():** Compute the spectrum of the pulse responses.

# Plotting
* **plot_template():** Plot the computed template.
* **plot_traces():** Plot the traces in an interactive window.
* **plot_metrics():** Plot the metrics used to evaluate the traces in a corner plot.
* **plot_spectrum():** Plot the spectrum of the responses.