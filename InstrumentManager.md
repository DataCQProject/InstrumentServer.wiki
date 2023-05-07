_This page contains the documentation on the InstrumentManager and how to subclass it for custom drivers._


The InstrumentManager class contains the basic functionality to communicate with instruments in an object oriented manner. The class communicates with instruments using the VISA interface (For non-VISA interfaced instruments see [Subclassing](https://github.com/DataCQProject/InstrumentServer/wiki/InstrumentManager#subclassing)). 

# Relavent Methods and Properties
## Constructor

`InstrumentManager(name: str, connection: str, driver: dict[dict], logger: Logging.logger)` 
* `name`: Name that the InstrumentManager is referred to in the InstrumentServer
* `connection`: VISA style connection string (for Non-VISA interfaced instruments, can be `None`)
* `driver`: Driver dictionary containing all settings and quantity information
* `logger`: [Logging.logger](https://docs.python.org/3/library/logging.html#logger-objects) 

## Properties
`quantities -> dict[str, QuantitityManager]` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Returns a dictionary with quantity name as the key and corresponding QuantityManager as the value.

`Name-> str` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Returns instrument name.

`Model_name -> str` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Returns instrument_interface manufacturer.

`Address -> str` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Returns instrument_interface address.

`Delay -> float` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Returns instrument delay in seconds.

`Timeout -> float` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Returns instrument timeout in seconds.

## Property Setters
`timeout setter(value: float)` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Sets instrument timeout to value in seconds.

`delay setter(value: float)` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Sets instrument delay to value in seconds.

## Public Methods

`write(msg: str) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Sends a string message to the instrument.

`read() -> str` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Returns instrument output.

`ask(msg: str) -> str` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Sends a string message to the instrument and returns instrument output.

`get_value(quantity: str) -> obj` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Queries and returns current value of Quantity manager with name `quantity`.

`set_value(quantity: str, value: obj)` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Sets the value of the Quantity manager with name `quantity` to `value`.

`read_values() -> str` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`ask_for_values(msg: str, format: obj) -> str` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`clear() -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`trigger() -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`read_raw() -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`get_visible_quantities() -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`get_latest_value(quantity: str) -> latest_value: obj` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`set_default_value(quantity: str) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`update_visibility(quantity_changed: obj, new_value: obj) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

## Private Methods

`_initialize_instrument(connection: str) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`_check_model(None) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`_initialize_visa_settings(None) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`_intialize_serial_settings(None) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`_initialize_quantities(None) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`_startup(None) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

`_is_serial_instrument(None) -> None` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Place Holder.

# Subclassing

The class, as-is, can communicate with (most) instruments that support the VISA interface. 