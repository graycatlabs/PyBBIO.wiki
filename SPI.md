This library allows you to communicate with SPI devices. The BeagleBone Black (BBB) has two SPI buses.
#######SPI0 : 
CS   P9_17<br> 
DO   P9_21<br>
DI   P9_18<br>
SCLK P9_22<br>
#######SPI1 : 
CS   P9_17<br> 
DO   P9_21<br>
DI   P9_18<br>
SCLK P9_22<br>

The 2 SPI buses are accessed through pre-initialized objects named SPI0 and SPI1.
Each is used with the following methods by calling `SPI0.begin()` and `SPI1.begin()`.


***
##Functions

#### SPIx.begin()
Must be called at the start to initialise the bus.<br>
Connects the BBB to the SPI Bus specified.<br>
Initialises both the devices on the bus.

#### SPIx.end()
Disconnects the bus from the interface

#### SPIx.read(chip_select, no_of_bytes_to_be_read)
chip_select must be either 0 or 1 based on the device to read from.<br>
Read no_of_bytes_to_be_read bytes from SPI device selected by chip_select.<br>
Returns the data read from the device as a list whose each element contains 1 byte.

#### SPIx.write(chip_select,[list])
Writes each element in the list to SPI device specified by the chip_select.<br>
Does not return anything.

#### SPIx.transfer(chip_select,[list])
Performs SPI transaction.<br>
Writes each element in the list to SPI device given by the chip_select.<br>
Simultaneously reads from the SPI device specified by the chip_select.<br>
CS will be held active between blocks.<br>
Returns the data read from the device as a list whose each element contains 1 byte.

#### SPIx.setDataMode(chip_select,mode)
Sets the Mode of the SPI device specified by chip_select.<br>
SPI mode as two bit pattern of Clock Polarity and Phase [CPOL|CPHA].<br>
It can take a value between 0<= chip_select <=3.<br>
Mode 0 : base value of the clock is zero, data are captured on the clock's rising edge and data is propagated on a falling edge.<br>
Mode 1 : the base value of the clock is zero, data are captured on the clock's falling edge and data is propagated on a rising edge.<br>
Mode 2 : the base value of the clock is one, data are captured on clock's falling edge and data is propagated on a rising edge.<br>
Mode 3 : the base value of the clock is one, data are captured on clock's rising edge and data is propagated on a falling edge.

#### SPIx.getDataMode(chip_select)
Gets the Mode of the SPI device specified by chip_select.<br>
SPI mode has two bit pattern of Clock Polarity and Phase [CPOL|CPHA].<br>
Mode 0 : base value of the clock is zero, data are captured on the clock's rising edge and data is propagated on a falling edge.<br>
Mode 1 : the base value of the clock is zero, data are captured on the clock's falling edge and data is propagated on a rising edge.<br>
Mode 2 : the base value of the clock is one, data are captured on clock's falling edge and data is propagated on a rising edge.<br>
Mode 3 : the base value of the clock is one, data are captured on clock's rising edge and data is propagated on a falling edge.<br>
Returns the mode of SPI device.

#### SPIx.setBitOrder(chip_select,order)
Sets the BitOrder of the SPI device specified by chip_select to LSB First or MSB First.<br>
order must be either LSBFIRST or MSBFIRST.<br>
Default is MSBFIRST.<br>
NOTE : SPIx.getBitOrder(MSBFIRST) gives an error.<br>
Returns the mode of SPI device. <br>

#### SPIx.getBitOrder(chip_select)
Returns the Bit Order of SPI device specified by chip_select.

#### SPIx.setMaxFreq(chip_select,freq)
Sets the maximum frequency of the SPI device specified by chip_select to freq in HZ.<br>
Frequency has to be specified in Hz.

#### SPIx.getMaxFreq(chip_select)
Gets the maximum frequency of the SPI device specified by chip_select maximum speed in Hz.<br>
Returns the maximum frequency in Hz.

#### SPIx.setCSActiveHigh(chip_select)
Makes Chip Select pin of the SPI device given by chip_select active High.

#### SPIx.setCSActiveLow(chip_select)
Makes Chip Select pin of the SPI device given by chip_select Active Low.