PyBBIO is a Python library for hardware IO support on the TI Beaglebone. 

It is designed to mimic the [Arduino](http://arduino.cc) API to create a friendly and familiar development environment.

###- [Installing, updating and uninstalling](https://github.com/alexanderhiam/PyBBIO/wiki/Installing-PyBBIO)
###- [Using PyBBIO](https://github.com/alexanderhiam/PyBBIO/wiki/Using-PyBBIO)
###- [API Documentation](https://github.com/alexanderhiam/PyBBIO/wiki/API-Documentation)
###- [Similar projects](https://github.com/alexanderhiam/PyBBIO/wiki/Similar-projects)
<br />
PyBBIO works by reading and writing directly to the `/dev/mem` special file, and therefore it needs root privileges to run.    
For more info on the mmap technique used by PyBBIO, check out the tutorial [here](http://www.alexanderhiam.com/tutorials/beaglebone-io-using-python-mmap/). 
<br />