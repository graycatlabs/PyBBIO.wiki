This library allows you to communicate with I2C devices.
The BeagleBone Black (BBB) has three I2C buses.
 
 * i2c0: Not exposed in the expansion headers
 * i2c1: pins P9 17--clock, 18--data (and 24,26)
 * i2c2: pins P9 19--clock, 20--data (and 21,22)

i2c-0 is used for eeprom access so its not useable
 
The 2 I2C buses are accessed through pre-initialized objects named Wire1 and Wire2
Each is used with the following methods by calling `Wire1.method-name()` or `Wire2.method-name()`


***


#Functions

## begin(self):
   
Initializes the I2C bus with BBB as master.
	
## write(self, addr, reg, val):
 
Writes value 'val' to address 'addr'
addr : integer between (0-127) - Address of slave device
reg : register of the slave device you want to write to
val : string, integer or list - if list, writes each value in the list
returns number of bytes written
	
## _format(self, val):

Used to format values given to write into reqd format 
val : string or list (of integers or strings)
returns : list of integers, if bad paramater - returns None
        
## read(self, addr, reg, size=1):
        
Reads 'size' number of bytes from slave device 'addr'
addr : integer between (0-127) - Address of slave device
reg : register of the slave device you want to read from
size : integer - number of bytes to be read
returns an int if size is 1; else list of integers
        
	
## end(self):
        
BBB exits the bus
	
## _process(self, val):
        
Internal function to handle datatype conversions while writing to the devices
val - some object
returns a processed val that can be written to the I2C device
 
## prints(self, addr, string):
         
prints a string to the device with address 'addr' 
addr : integer(0-127) - address of slave device
string : string - to be written to slave device

## i2c_cleanup():
    
Ensures that all i2c buses opened by current process are freed. 
 