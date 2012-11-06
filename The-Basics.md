PyBBIO's basic routines:

#####run(setup, loop)    
Pass this your **setup()** and **loop()** functions to start your program. (Not defined when running PyBBIO in Python's interactive interpreter.)

#####stop()    
A convenient way to have a PyBBIO program stop itself; simply raises a KeyboardInterrupt. (Not defined when running PyBBIO in Python's interactive interpreter.)

#####addToCleanup(routine)    
Takes a callable object and adds it to PyBBIO's cleanup routines so it will be called after ctrl-c is pressed or stop() is called (or the interpreter exits when running interactively). This is an easy way to save data to a file, kill a thread, etc.

#####millis()    
Returns roughly the number of milliseconds passed since run() was called. 

#####micros()    
Returns roughly the number of microseconds passed since run() was called. 

#####delay(ms)    
This pauses a program for the given number of milliseconds. 

#####delayMicroseconds(us)    
This pauses a program for the given number of microseconds.