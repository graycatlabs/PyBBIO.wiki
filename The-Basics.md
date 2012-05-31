PyBBIO's basic routines:

#####run(setup, loop)    
Pass this your **setup()** and **loop()** functions to start your program.

#####stop()    
This is the proper way for a PyBBIO program to stop itself, as it ensures the proper cleanup routines are executed.

#####addToCleanup(routine)    
Takes a callable object and adds it to PyBBIO's cleanup routines so it will be called after ctrl-c is pressed or stop() is called. This is an easy way to save data to a file, kill a thread, etc.

#####millis()    
Returns roughly the number of milliseconds passed since run() was called. 

#####micros()    
Returns roughly the number of microseconds passed since run() was called. 

#####delay(ms)    
This pauses a program for the given number of milliseconds. 

#####delayMicroseconds(us)    
This pauses a program for the given number of microseconds.