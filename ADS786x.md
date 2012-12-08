ADS786x is a library for PyBBIO to interface with TI's [ADS786x](http://www.ti.com/product/ads7866) series
analog-to-digital converters:
 * ADS7866 - 12-bit
 * ADS7867 - 10-bit
 * ADS7868 - 8-bit

Note: the ADS786x ADCs use their supply voltage as a reference, so if a different reverence voltage is used, level shifting of the SPI lines will be required.  

There is an example program at [PyBBIO/examples/ADS786x_test.py](https://github.com/alexanderhiam/PyBBIO/blob/master/examples/ADS786x_test.py).

## API  
### Classes:  

##### ADS7866  
The class for the 12-bit ADS7866  

##### ADS7867  
The class for the 10-bit ADS7867  

##### ADS7868  
The class for the 8-bit ADS7868  

### Methods: 
Each class above has these methods.  
##### __init__(data_pin, clk_pin, cs_pin, vref=3.3)  
Each class is initialized with three GPIO pins for the SPI interface. The optional `vref` argument is the reference voltage of the ADC, which is used when converting values to voltages.  

##### read()  
Triggers a conversion and waits for and returns the results as an integer value from 0-2<sup>(# of bits)</sup>.  

##### readVolts()  
Calss read() then converts the results to a floating point voltage value and returns it.