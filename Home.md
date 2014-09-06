PyBBIO is a Python library for hardware IO support on the TI Beaglebone. 

It is modeled after the [Arduino](http://arduino.cc) API so as to create a friendly and familiar development environment.

###- [Installing, updating and uninstalling](https://github.com/alexanderhiam/PyBBIO/wiki/Installing-PyBBIO)
###- [Using PyBBIO](https://github.com/alexanderhiam/PyBBIO/wiki/Using-PyBBIO)
###- [API Documentation](https://github.com/alexanderhiam/PyBBIO/wiki/API-Documentation)
###- [Similar projects](https://github.com/alexanderhiam/PyBBIO/wiki/Similar-projects)

## BeagleBone Pinout  

<a href="http://www.alexanderhiam.com/wp-content/uploads/2013/06/beaglebone_pinout.png">
<img src="http://www.alexanderhiam.com/wp-content/uploads/2013/06/beaglebone_pinout.png" alt="BeagleBone pinout" width="600px" />
</a>
<br /><br />
This image shows all the pins currently supported by PyBBIO, color coded by type, and each with the same name as its pin constant.<br />
The **5V Raw pins** are connected directly to the DC barrel jack, so they can be used when driving higher current devices like motors or relays. 

The **VDD_ADC** pin is connected directly to the AM3359's internal 1.8V ADC supply and reference multiplexer, and it is *not* an input. The **GND_ADC** pin is connected to the AM3359's ADC ground. **VDD_ADC** and **GND_ADC** are separated from the internal 1.8V supply and digital **GND** respectively by inductors, which isolate them from high frequency noise. By the revision 3A schematics, these inductors saturate (essentially become short circuits, and therefore no longer isolate the ADC) at 800mA, so if using them, to supply an external ADC for instance, ensure you are well below this level (the AM3359 ADC wil be drawing some current as well). 

Some pins have more than one possible function. These pins can only be in one configuration at a time, so for instance calling **pinMode()** with **GPIO1_18** would disable **PWM1A**, and calling **analogWrite()** with **PWM1A** would disable **GPIO1_18**. 
<br />
---
###Contributors  
(In no particular order)  
 * sbma44 - https://github.com/sbma44
 * Mark Stephens - https://github.com/mrmorphic
 * Matt Ranostay - https://github.com/mranostay
 * Alan Christopher Thomas - https://github.com/alanctkc
 * Deepak Karki - https://github.com/deepakkarki

---
PyBBIO works by reading and writing directly to the `/dev/mem` special file, and therefore it needs root privileges to run.    
For more info on the mmap technique used by PyBBIO, check out the tutorial [here](http://www.alexanderhiam.com/tutorials/beaglebone-io-using-python-mmap/). 
<br />

---

PyBBIO is part of GSoC 2014 under BeagleBoard.org! Check out Rekha's progress as she adds many cool new features [here](https://github.com/alexanderhiam/PyBBIO/wiki/GSoC-2014). 

And be sure to check out all the other cool BeagleBoard.org GSoC 2014 projects on [elinux.org](http://elinux.org/BeagleBoard/GSoC/2014_Projects).