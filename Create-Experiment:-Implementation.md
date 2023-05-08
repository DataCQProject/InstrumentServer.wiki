

`class GUI.experimentWindowGui.ExperimentWindowGui(parent_gui, ics, logger)`

**Bases**: [PyQt6.QtWidgets.QMainWindow]

_Displays the '[Create Experiment](https://github.com/DataCQProject/InstrumentServer/wiki/Experiment-Module#layout-of-create-experiment-window)' window. It creates different tables in the window (as seen in the layout) using their respective classes and connects them. It creates the DTO that the Experiment Runner uses._

**Parameters for __init__ constructor:**

* `parent_gui` - Reference to the parent gui, InstrumentServerWindow
* `ics` - InstrumentConnectionService object
* `logger` - [Logginf.logger](https://docs.python.org/3/library/logging.html#logger-objects)


**Relevant attributes:**

* `_working_instruments`: dictionary of instruments added for the experiment in the Channels table

        Dictionary format: key -> Instrument Name, value -> InstrumentManager object
* `experiment_DTO`: the Data Transfer Object with experiment details that the Experiment Runner uses

**Relevant Methods:**

**Channels table related implementation**

* `construct_channels_section()`: Constructs the QTreeWidget for Channels table using ChannelsTreeWidget class
* `add_channel()`: Implements the add instrument functionality to the Channel table
* `remove_channel()`: Removes an added instrument from the Channels table
* `edit_channel_quantity()`: Modifies an existing instrument's quantity

**Step sequence table related implementation**

* `construct_step_sequence_section()`: Constructs the QTreeWidget for Step Sequence table using StepSequenceTreeWidget class
* `edit_quantity_sequence()`: Modifies an existing sequence for a quantity
* `remove_quantity_sequence()`: Removes an added quantity from sequence table

**Log Channels table related implementation**

* `construct_logging_section()`: Constructs the QTreeWidget for Log Channels table using StepSequenceTreeWidget class
* `remove_log_quantity()`: Removes an added quantity from log table



**Experiment Runner related implementation**

* `experiment_runner_clicked()`: Validates the step sequence, creates an experiment DTO and calls to shiw the Experiment Runner window for the created DTO
* `show_experiment_runner_window()`: Creates and shows the Experiment Runner GUI
* `construct_DTO() -> DTO`: Constructs the DTO for an experiment

**Implementation related to data validation across tables**

* `item_valid(ins_name: str, qty_name: str) -> bool`: Validates if a quantity (represented as (ins, qty)) already exists in either of Step Sequence and Log Channels table. Returns True if the item doesn't already exist in these tables and hence can be added. Returns False if the item already exists
* `validate_experiment_data()`: Checks if the step sequence data is valid to construct an experiment with

---




