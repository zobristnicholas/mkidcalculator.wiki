A pulse object is used to hold pulse data corresponding to a loop object and to manipulate it.

# Properties
## Data
* **f_bias:** The bias frequency for the data set.

* **i_trace:** The IQ mixer in phase digitized signal.

* **q_trace:** The IQ mixer quadrature signal.

* **attenuation:** The attenuation associated with the dataset.

* **sample_rate:** The sample rate of the IQ data.

* **energies:** The known photon energies in this data set.

* **metadata:** Extra information about the data can be put into this dictionary.

## Derived
* **p_trace:** The IQ mixer digitized data in the phase direction.

* **a_trace:** The IQ mixer digitized data in the amplitude direction.

* **responses:**

* **peak_indices:**

* **template:**

* **optimal_filter:**

* **optimal_filter_var:**

* **p_filter:**

* **p_filter_var:**

* **a_filter:**

* **a_filter_var:**

* **mask:**

* **spectrum:**

* **resolving_power:**

## Other
* **loop:** A reference to the loop that this pulse object belongs to if it has been set
* **noise:** A reference to the noise that corresponds to this pulse object if it has been set

# Useful Methods
* **compute_phase_and_amplitude():** 

* **make_template():** 

* **make_filters():** 

* **compute_responses():** 

* **characterize_traces():** 
  * **mask_peak_indices():**
  * **mask_prepulse_mean():**
  * **mask_prepulse_rms():**
  * **mask_postpulse_min_slope():**
  * **mask_integral():**

* **compute_spectrum():**

# Plotting
* **plot_template():**
* **plot_traces():**
* **plot_metrics():**
* **plot_spectrum():**