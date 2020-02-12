A resonator consists of a number of loop objects. This class contains methods used to plot, manipulate, or fit aspects of resonators which change at for different temperatures, powers, and field values. 

# Properties
* **loops:** a list of all of the ```mkidcalculator.Loop``` objects in the resonator

* **powers:** a list of the powers for each loop in the same order as **loops**

* **fields:** a list of the field values for each loop in the same order as **loops**

* **temperatures:** a list of the temperatures for each loop in the same order as **loops**

* **f_center:** the median frequency of all of the loop.f_center frequencies in **loops**

* **sweep:** a reference to the sweep that this resonator belongs to if it has been set

# Useful Methods
* **add_loops():** Safely add ```mkidcalculator.Loop``` objects to the resonator after the resonator is created.

* **remove_loops():** Safely remove ```mkidcalculator.Loop``` objects to the resonator after the resonator is created.

# Plotting
* **plot_loops():** Plot a subset of the loops in the resonator by combining multiple loop.plot() calls. This method is most useful for visualizing how the loop data changes with respect to changes in one of the state parameters.