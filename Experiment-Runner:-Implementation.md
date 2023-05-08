This page contains implementation details of the 'Experiment Runner' window

##

Experiment Runner is based on [PyMeasure scientific package](https://pymeasure.readthedocs.io/)

Implementation of Experiment Runner module is inspired by PyMeasure's [tutorial](https://pymeasure.readthedocs.io/en/latest/tutorial/graphical.html#using-the-managedwindow) on [ManagedWindow](https://pymeasure.readthedocs.io/en/latest/api/display/windows.html#pymeasure.display.windows.managed_window.ManagedWindow) 

ref: https://pymeasure.readthedocs.io/en/latest/tutorial/graphical.html#using-the-managedwindow

##

`class GUI.experiment_runner_gui.ExperimentRunner(parent_gui, logger, base_filename)`

**Bases**: [pymeasure.display.windows.managed_window.ManagedWindow](https://pymeasure.readthedocs.io/en/latest/api/display/windows.html#pymeasure.display.windows.managed_window.ManagedWindow)

_Extends PyMeasure's ManagedWindow to implement Experiment Runner Window. Implements functionality run the experiment, plot the experiment results, select directory to store the experiment results, open saved experiments to view the results and view experiment log._


**Parameters for __init__ constructor:**

* `parent_gui` - Reference to the parent GUI, ExperimentWindowGUI
* `logger` - [Logging.logger](https://docs.python.org/3/library/logging.html#logger-objects)
* `base_filename` - experiment results file name (optional, set to 'experiment_results')

**Relevant attributes:**

`parent_gui`: Reference to the parent GUI, ExperimentWindowGUI
`DTO`: Data Transfer object with experiment details from the parent GUI

**Relevant Methods:**

* `queue(procedure=None)`: Overrides ManagedWindow's queue method
* `generate_experiment_file_name(base_name: str)`: Generates the experiment filename (.txt) with appended system time timestamp. ex: <base_name>_2023_03_19-01_51_06_PM_.txt
* `exit_gui()`: implements self.close() which invokes closeEvent
* `closeEvent(event)`: Closes the experiment runner window and destroys all attributes and connections related to the window

---

`class GUI.experiment_runner_gui.MainExperimentProcedure()`

**Bases**: [pymeasure.experiment.procedure.Procedure](https://pymeasure.readthedocs.io/en/latest/api/experiment/procedure.html#pymeasure.experiment.procedure.Procedure)

_Extends PyMeasure's Procedure class to create a custom procedure. This procedure implements experiment according to
Experiment GUI's experiment DTO by creating dynamic loops. This is achieved using python's itertools package._

**Relevant attributes:**

* `input`: 2D list with (int, qty) to be changed at different levels
* `output`: list with (ins, qty) to measure
* `sequence`: Dictionary with `key -> (ins, qty), value -> sequence details dict: start, stop, number_of_points, data_type`
* `quantities`: Dictionary with `key -> (ins, qty), value -> QuantitiyManager object`
* `input_data_names`: Dynamically added input column names for datapoint recording
* `output_data_names`: Dynamically added output column names for datapoint recording
* `delay_time`: delay time between each command (i.e. between input setting and output measurement)

**Relevant methods:**

* `set_parameters(DTO: experiment_DTO, logger: Logging.logger)`: Sets values to all the above attributes using DTO from the Experiment GUI
* `startup()`: Start up method. Generally used to connect to the instruments. In the case of current Experiment Module implementation, instruments are already connected in the instrument server, so this need not be implemented.
* `generate_sequence(seq: dict)`: Generates an array of values for [start, stop] range with given number of points
* `execute()`: Implements the experiment: creates dynamic loops; sets input values; records measured datapoints

---

## Experiment DTO

`class GUI.experimentWindowGui.ExperimentDTO(input_quantities: list, quantity_sequences: dict, output_quantities: list, quantitiy_managers: dict, delay_time: float, comments: str)`

```
    Holds experiment details for the Experiment Runner to use
    input_quantities: list containing list of input quantities represented as (ins, qty) at each level
        Example: input_quantities[0] contains list of (ins, qty) at level 0
    quantity_sequences: dictionary of dictionaries with sequence data for a quantity represented as (ins, qty)
        dictionary format: key -> (ins, qty)
                           value -> {'datapoints': points, 
                                        'start':start, 
                                        'stop':stop, 
                                        'datatype': data_type}
    output_quantities: list of output quantities represented as (ins, qty)
    quantitiy_managers: dictionary of quantity managers for all input and output quantities
        dictionary format: key -> (int, qty)
                           value -> QuantityManager object
    delay_time: float value representing the delay time set in the timing section
    comments: text entered in the comment section
```
**All attributes:**

* `input_quantities`: list containing list of input quantities represented as (ins, qty) at each level
* `quantity_sequences`: dictionary of dictionaries with sequence data for a quantity represented as (ins, qty)
* `output_quantities`: list of output quantities represented as (ins, qty)
* `quantitiy_managers`: dictionary of quantity managers for all input and output quantities
* `delay_time`: delay time set in the timing section
* `comments`: text entered in the comment section

