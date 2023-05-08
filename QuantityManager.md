_This page contains the documentation on the QuantityManager and how to subclass it for custom drivers._


The QuantityManager class contains the basic functionality to update and retrieve quantity values within the instrument. The class communicates with instruments using the VISA interface . 

# Relavent Methods and Properties
## Constructor

`QuantityManager (quantity_info: dict, write_method: Callable, read_method: Callable, str_true: str , str_false: str, logger: Logging.logger=None)` 
* `quantity_info`: dictionary containing all quantity information and settings as defined in the driver
* `write_method`: Method used to write to the instrument. In the default InstrumentManager, this is `InstrumentManager.write(msg)`
* `read_method`: Method used to read from the instrument. In the default InstrumentManager, this is `InstrumentManager.read()`
* `str_true`: The string value that the instrument understands as `True` as defined in the [driver](https://github.com/DataCQProject/InstrumentServer/wiki/Drivers)
* `str_true`: The string value that the instrument understands as `False` as defined in the [driver](https://github.com/DataCQProject/InstrumentServer/wiki/Drivers)
* `logger`: [Logging.logger](https://docs.python.org/3/library/logging.html#logger-objects) 

## Properties
A lot. I'm not looking forward to this section.

## Public Methods
`set_value(value: obj)` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Sets the value of the quantity by directly writing to the instrument.

`get_value() -> obj` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Returns the value of the quantity by directly querying the instrument. The return object is first converted from the instrument value to a value easily understood by the user. i.e. if the quantity is a boolean and the quantity value read from the instrument is `0`, this method will return `False`.

`set_latest_value(value: obj)` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Sets the `latest_value` of the quantity in the database and does not write to the instrument. 

`get_latest_value() -> obj` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Gets the `latest_value` of the quantity in the database and does not read from the instrument.

`set_default_value()` \
&nbsp;&nbsp;&nbsp;&nbsp; 
Sets the value of the quantity to its default value as defined in the driver by directly writing to the instrument. 


# Subclassing

In order to use a custom QuantityManager, you must also create a custom [InstrumentManager](https://github.com/DataCQProject/InstrumentServer/wiki/InstrumentManager#subclassing) and override its `_initialize_quantities()` method.

The following code shows the bare basics of how to use a user-defined `MyQuantityManager` for a quantity named `My Quantity`:

``` Python
# basic requirements for subclassing the InstrumentManager to use custom QuantityManagers
class MyInstrumentManager(InstrumentManager):
    def _initialize_quantities(self):
        str_true = self._driver['visa']['str_true']
        str_false = self._driver['visa']['str_false']

        for name, info in self._driver['quantities'].items():
            if name == 'My Quantity':
                self.quantities[name] = MyQuantityManager(info, self.write, self.read, str_true, str_false, self._logger)
            else:
                self.quantities[name] = QuantityManager(info, self.write, self.read, str_true, str_false, self._logger)


class MyQuantityManager(QuantityManager):
    # TODO
    pass



```
