PyBBIO is a Python library for hardware IO support on the TI Beaglebone. 

It is modeled after the [Arduino](http://arduino.cc) API so as to create a friendly and familiar development environment.

###- [Installing, updating and uninstalling](https://github.com/alexanderhiam/PyBBIO/wiki/Installing-PyBBIO)
###- [Using PyBBIO](https://github.com/alexanderhiam/PyBBIO/wiki/Using-PyBBIO)
###- [API Documentation](https://github.com/alexanderhiam/PyBBIO/wiki/API-Documentation)
###- [Similar projects](https://github.com/alexanderhiam/PyBBIO/wiki/Similar-projects)

## BeagleBone Pinout  

<img src="http://www.alexanderhiam.com/wp-content/uploads/2012/12/beaglebone_pinout.png" alt="BeagleBone pinout" width="550px" />
<br /><br />
This image shows all the pins currently supported by PyBBIO, color coded by type, and each with the same name as its pin constant.<br />
-<a href="http://www.alexanderhiam.com/wp-content/uploads/2012/12/beaglebone_pinout.png">Full size image</a>
<br />
---
PyBBIO works by reading and writing directly to the `/dev/mem` special file, and therefore it needs root privileges to run.    
For more info on the mmap technique used by PyBBIO, check out the tutorial [here](http://www.alexanderhiam.com/tutorials/beaglebone-io-using-python-mmap/). 
<br />