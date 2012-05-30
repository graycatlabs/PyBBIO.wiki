If you've worked with the [Arduino](http://arduino.cc) and know some [Python](http://python.org/), you should hopefully have no trouble getting used to the PyBBIO environment. Here's the basic structure of a PyBBIO program:

```python
# Import the library:
from bbio import *
    
def setup():
  """ This will be called once before the main loop. """

def loop():
  """ This is the main loop of your program. It will be called repeatedly
      until ctrl-c is pressed, or stop() is called from within. """

# We then pass the two functions to run() to start the program:
run(setup, main) 
```
Unlike the Arduino environment it is not required that there be functions explicitly named **setup()** and **loop()**, however it is required that **run()** be passed one callable object to be called once, followed by a second callable object to be called repeatedly.

You'll probably want to have the BeagleBone [System Reference Manual](http://beagleboard.org/static/beaglebone/latest/Docs/Hardware/BONE_SRM.pdf) on hand. Sections 7.13.1 and 7.13.3 show the pins available on the expansion headers; the names under the **SIGNAL NAME** columns are what PyBBIO uses. Not every functionality is supported as of yet, so also refer to the built-ins pages below for supported pins.

##Built-ins  
[Digital I/O](https://github.com/alexanderhiam/PyBBIO/wiki/Digital-IO)  
[Analog-to-digital converter](https://github.com/alexanderhiam/PyBBIO/wiki/Analog-to-digital-converter)  
[Serial](https://github.com/alexanderhiam/PyBBIO/wiki/serial)

##Libraries
PyBBIO includes its own libraries, which are stored in **`PyBBIO/libraries/`**. They may be imported and used after importing PyBBIO.  
[BBIOServer](https://github.com/alexanderhiam/PyBBIO/wiki/BBIOServer)

