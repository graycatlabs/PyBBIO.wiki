BBIOServer is a dynamic web interface library for PyBBIO. It offers a quick and simple way to create custom GUIs for your Beaglebone. To see it in action, first make sure you've updated to the most recent version of PyBBIO, then run the example program:

    # cd ~/PyBBIO/examples
    # python BBIOServer_test.py

Now open your web browser and navigate to `http://your_beaglebone_ip_address:8000`. Pressing `ctrl-c` will stop the server.

That program is a bit complicated, though, so let's walk through a simpler example:

The first step is to import bbio, then the BBIOServer library:

```python
from bbio import *
from BBIOServer import *
```

Then, in our setup routine, we need to create an instance of the BBIOServer:

```python
def setup():
  server = BBIOServer()
```

Next we need to create a Page object; we'll give it the name "Home":

```python
  home = Page("Home")
```

At this point we could start the server with our empty page, but to make it a bit more interesting let's add some text:

```python
  home.add_text("This is a test of the BBIOServer library.")
```

Now we start the server with our home page:

```python
  server.start(home)
```

The server is blocking, so our program will hang at this point until the server is stopped with `ctrl-c`, at which point it will continue on, so if we want our program to stop completely we need to use the PyBBIO `stop()` function. Since we have nothing in our `loop()` function, we need to use the pass statement to keep Python happy. Then all that's left to do is to call `run()`. Putting it all together we have:

```python
from bbio import *
from BBIOServer import *

def setup():
  server = BBIOServer()
  home = Page("Home")
  home.add_text("This is a test of the BBIOServer library.")
  server.start(home)
  stop()

def loop():
  pass

run(setup, loop)
```

If you run this and navigate to `http://your_beaglebone_ip_address:8000` in your web browser, you should see something like this:

![BBIOServer 1](http://www.alexanderhiam.com/images/BBIOServer-1.png)

Note that port 8000 is the default, but any port number can be specified when creating the server, e.g. `server = BBIOServer(1234)`.

OK, now we know how to set up a server, but it would be nice if it actually did something. Let's create a second page called 'LED Control' and add some text to it:

```python
  led = Page("LED Control")
  led.add_text("This page allows control of the on-board LEDs")
```

Next we'll make sure the USR3 LED is configured as an output, then we'll add a button to our led page to toggle it:

```python
  pinMode(USR3, OUTPUT)
  led.add_button("toggle(USR3)", "Toggle USR3 LED", newline=True)
```

OK, `add_button()` needs a little explaining. Let's take a look at the function definition:

```python
  Page.add_monitor(function_str, label, newline=False, pointer=None)
```
The `function_str` argument will be evaluated by the server when the button is pressed. It must either be a call to a standard PyBBIO function, or it can a function defined locally, as long as a pointer to said function is passed as the pointer argument. If the function itself takes an argument, such as toggle() does, its argument cannot be a local variable (e.g. if we had said `LED = USR3`, then created a button and passed it the function string `"toggle(LED)"`, the button would not work). The `label` argument is the button label. `newline` is an optional argument for all of the `Page.add_*()` functions. When True, it will force the object to be placed on a new line on the generated web page, otherwise it will be placed to the right of any previous object. 

The only thing we need to change to use our second page is to pass it to the `server.start()` function along with our home page. Putting it all together we get: 

```python
from bbio import *
from BBIOServer import *

def setup():
  server = BBIOServer()
  home = Page("Home")
  home.add_text("This is a test of the BBIOServer library.")

  led = Page("LED Control")
  led.add_text("This page allows control of the on-board LEDs")
  pinMode(USR3, OUTPUT)
  led.add_button("toggle(USR3)", "Toggle USR3 LED", newline=True)

  server.start(home, led)
  stop()

def loop():
  pass

run(setup, loop)
```

When we run this and refresh the web page, we should see our original home page with a new a link in the sidebar to our led control page. If you follow the link you should see this:

![BBIOServer 2](http://www.alexanderhiam.com/images/BBIOServer-2.png)

At this point clicking the button will toggle the LED as expected, but it would be nice to have some feedback. To do this we only need one more line of code:

```python
  led.add_monitor("pinState(USR3)", "Current state:")
```

The add monitor function is defined as follows:

```python
Page.add_monitor(self, function_str, label, units='', newline=False, pointer=None)
```

`function_str`, `newline`, and `pointer` are the same as with `add_button()`. `label` is a string displayed before the monitor value, and `units` is an optional string displayed after, so the format on the page will be: `'label' 'value' 'units'`. 

So now our program looks something like this:

```python
from bbio import *
from BBIOServer import *

def setup():
  server = BBIOServer()
  home = Page("Home")
  home.add_text("This is a test of the BBIOServer library.")

  led = Page("LED Control")
  led.add_text("This page allows control of the on-board LEDs")
  pinMode(USR3, OUTPUT)
  led.add_button("toggle(USR3)", "Toggle USR3 LED", newline=True)
  led.add_monitor("pinState(USR3)", "Current state:")

  server.start(home, led)
  stop()

def loop():
  pass

run(setup, loop)
```

Which results in this page:

![BBIOServer 3](http://www.alexanderhiam.com/images/BBIOServer-3.png)

This gets the job done, but it sure would look nicer if it said 'on' and 'off' instead of '1' and '0'. To do this we're going to have to define our own function, something like this:

```python
def ledState(led):
  if (pinState(led)): 
    return 'on'
  return 'off'
```

Because this function is defined locally and not in the server's scope, we'll have to also pass `add_monitor()` a pointer to it:
 
```python
  led.add_monitor("ledState(USR3)", "Current state:", pointer=ledState)
```

So now we have this:

```python
from bbio import *
from BBIOServer import *

def ledState(led):
  if (pinState(led)): 
    return 'on'
  return 'off'

def setup():
  server = BBIOServer()
  home = Page("Home")
  home.add_text("This is a test of the BBIOServer library.")

  led = Page("LED Control")
  led.add_text("This page allows control of the on-board LEDs")
  pinMode(USR3, OUTPUT)
  led.add_button("toggle(USR3)", "Toggle USR3 LED", newline=True)
  led.add_monitor("ledState(USR3)", "Current state:", pointer=ledState)

  server.start(home, led)
  stop()

def loop():
  pass

run(setup, loop)
```

Which looks a bit nicer:

![BBIOServer 4](http://www.alexanderhiam.com/images/BBIOServer-4.png)

There's one more page element that we haven't used, which is the text entry. To use an entry, we're going to need to define a new function to handle the text entered. To keep it simple we'll just print the submitted text to the terminal:

```python
def printEntry(text):
  print "Text entered:\n  '%s'" % text
```

Now let's take a look at the `add_entry()` function definition:

```python
Page.add_entry(self, function_str, submit_label, newline=False, pointer=None)
```
`newline`, and `pointer` are the same as above, but the format of `function_str` is slightly different here. The function must take a single argument, and `function_str` must be in the format: `"function(%s)"`, so the server can insert the entry text into the string before evaluating. `submit_label` is the label displayed on the text entry's submit button. We'll add this to our home page:

```python
  home.add_entry("printEntry(%s)", "Submit", newline=True, pointer=printEntry)
```

So the whole program should look like this:

```python
from bbio import *
from BBIOServer import *

def printEntry(text):
  print "Text entered:\n  '%s'" % text

def ledState(led):
  if (pinState(led)): 
    return 'on'
  return 'off'

def setup():
  server = BBIOServer()
  home = Page("Home")
  home.add_text("This is a test of the BBIOServer library.")
  home.add_entry("printEntry(%s)", "Submit", newline=True, pointer=printEntry)

  led = Page("LED Control")
  led.add_text("This page allows control of the on-board LEDs")
  pinMode(USR3, OUTPUT)
  led.add_button("toggle(USR3)", "Toggle USR3 LED", newline=True)
  led.add_monitor("ledState(USR3)", "Current state:", pointer=ledState)

  server.start(home, led)
  stop()

def loop():
  pass

run(setup, loop)
```

When we refresh and head back to the home page, we should see something like this:

![BBIOServer 5](http://www.alexanderhiam.com/images/BBIOServer-5.png)

And when we enter some text and hit submit we should see the text appear in our terminal:

![BBIOServer 6](http://www.alexanderhiam.com/images/BBIOServer-6.png)