A sweep consists of a number of resonators which may have data taken at multiple temperatures, powers, and field values. This is the most general IO object in the module and is typically used to contain all of the data from an experiment.

# Properties
* **resonators:** a list of all of the ```mkidcalculator.Resonator``` objects in the sweep

* **f_centers:** a list of the median frequencies for each resonator in the same order as **resonators**

# Useful Methods
* **add_resonators():** Add ```mkidcalculator.Resonator``` objects to the sweep after the sweep is created.

* **remove_resonators():** Remove ```mkidcalculator.Resonator``` objects to the sweep after the sweep is created.

# Plotting
* **plot_loop_fits():** Plot a summary of all the loop fits in the resonator. This method is only really useful when the sweep contains too many Loop objects to look at their fits individually.