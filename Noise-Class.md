A noise object is used to hold noise data corresponding to a loop object and to manipulate it.

# Properties
## Data
* **f_bias:** The bias frequency for the data set.

* **i_trace:** The IQ mixer in phase digitized signal.

* **q_trace:** The IQ mixer quadrature signal.

* **attenuation:** The attenuation associated with the dataset.

* **sample_rate:** The sample rate of the IQ data.

* **metadata:** Extra information about the data can be put into this dictionary.

## Derived
* **p_trace:** The IQ mixer digitized data in the phase direction.

* **a_trace:** The IQ mixer digitized data in the amplitude direction.

* **f_psd:**  The frequencies corresponding to the computed PSDs.

* **ii_psd:** The PSD of the **i_trace**.

* **qq_psd:** The PSD of the **q_trace**.

* **iq_psd:** The CSD of the **i_trace** and the **q_trace**.

* **pp_psd:** The PSD of the **p_trace**.

* **aa_psd:** The PSD of the **a_trace**.

* **pa_psd:** The CSD of the **p_trace** and the **a_trace**.

## Other
* **loop:** A reference to the loop that this noise belongs to if it has been set

# Useful Methods
* **compute_phase_and_amplitude():** The phase and amplitude data can be computed from the I and Q data with this method if the noise object's corresponding loop has been fit.

* **compute_psd():** This method computes power spectral densities of the time-domain data.

# Plotting
* **plot_psd():** Plot the computed power spectral density of either the phase and amplitude or I and Q data.