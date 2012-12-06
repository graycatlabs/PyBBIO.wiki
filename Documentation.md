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

PyBBIO may also be used in the interactive Python interpreter, and will automatically run all initialization when imported and all cleanup when the interpreter exits. 

You'll probably want to have the BeagleBone [System Reference Manual](http://beagleboard.org/static/beaglebone/latest/Docs/Hardware/BONE_SRM.pdf) on hand. Sections 7.13.1 and 7.13.3 show the pins available on the expansion headers; the names under the **SIGNAL NAME** columns are what PyBBIO uses. Not every functionality is supported as of yet, so also refer to the built-ins pages below for supported pins.

##Built-ins  
[The Basics](https://github.com/alexanderhiam/PyBBIO/wiki/The-Basics)    
[Digital I/O](https://github.com/alexanderhiam/PyBBIO/wiki/Digital-IO)  
[Analog-to-digital converter](https://github.com/alexanderhiam/PyBBIO/wiki/Analog-to-digital-converter)  
[Pulse width modulation](https://github.com/alexanderhiam/PyBBIO/wiki/Pulse-width-modulation)  
[Serial](https://github.com/alexanderhiam/PyBBIO/wiki/serial)  
[Software SPI](https://github.com/alexanderhiam/PyBBIO/wiki/Software-SPI)

##Libraries
PyBBIO includes its own libraries, which are stored in **`PyBBIO/libraries/`**. They may be imported and used after importing PyBBIO.  

[ADS786x](https://github.com/alexanderhiam/PyBBIO/wiki/ADS786x)  
[BBIOServer](https://github.com/alexanderhiam/PyBBIO/wiki/BBIOServer)    
[DACx311](https://github.com/alexanderhiam/PyBBIO/wiki/DACx311)  
[EventIO](https://github.com/alexanderhiam/PyBBIO/wiki/EventIO)    
[MAX31855](https://github.com/alexanderhiam/PyBBIO/wiki/MAX31855)  
[SafeProcess](https://github.com/alexanderhiam/PyBBIO/wiki/SafeProcess)    
[Servo](https://github.com/alexanderhiam/PyBBIO/wiki/Servo)    

[Library development](https://github.com/alexanderhiam/PyBBIO/wiki/Library-development)

---
###Blink
Let's thoroughly walk through a simple example of blinking a single led:

First, refer to the System Reference Manual to find a digital pin. we'll use GPIO1_16, which is pin 15 on the P9 header. We'll then connect the anode of an LED to this pin, the cathode to one end of a 330 ohm resistor, and the other end of the resistor to ground, which is pin 1 on the P9 header. 

There's only a few lines of code we need to add to the above template to get the LED blinking. First, to keep things straightforward, it's nice to set a variable for the LED instead of passing around GPIO1_16, e.g.:

```python
LED = GPIO1_16
```
Then we'll want to set the LED pin as an output in our setup routine. This is done with the `pinMode()` function:
```python
pinMode(LED, OUTPUT)
```
To set the state of the LED we could use the `digitalWrite()` function, but since all we're doing is toggling the state of the pin, we can just use the `toggle()` function:

```python
toggle(LED)
```
And we'll also want to add a bit of a time delay into the loop using the `delay()` function so we can actually see the LED blinking; it takes a delay in milliseconds as an argument. 

When we put it all together:

```python
from bbio import *

LED = GPIO1_16

def setup():
  pinMode(LED, OUTPUT)

def loop():
  toggle(LED)
  delay(500)

run(setup, loop)
```
Then save and run it; you should see your LED blinking.

Be sure to look through the examples in `PyBBIO/examples/`.