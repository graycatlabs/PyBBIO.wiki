Installation is quite simple. It is assumed that your Beaglebone is already set up and configured on your network, and that you have already SSHed onto it. 

Note that these instructions assume you want PyBBIO/ to live in your home directory. This is not a requirement and can changed as desired. 

The first step is to install the dependencies: 

    # opkg update && opkg install python-distutils python-mmap python-pyserial

Then you'll need to get the code:

    # cd ~
    # git clone git://github.com/alexanderhiam/PyBBIO.git

As of version 0.4, PyBBIO is contained in a standard Python package, so it is 
installed using the normal Python way:

    # cd PyBBIO
    # python setup.py install

If that complains about the hashlib module and crashes, then you can force it to install by bypassing distutils with the '-f' flag:

    # python setup.py -f install

PyBBIO should now be installed correctly. Run the blink example to make sure all is well:

    # cd examples
    # python blink.py

And confirm that the LEDs next to the Ethernet jack labelled USR2 and USR3 are blinking back and forth. 

##Updating
I am working as fast as I can to add support for many of the features that the Beablebone's AM3359 processor has to offer, so you'll want to make sure your version is up to date. Thanks to git this is a very simple process:

    # cd ~/PyBBIO
    # git pull
    # python setup.py install

And like above you may need to add the '-f' flag to the install command.

##Uninstalling
If you need to uninstall PyBBIO you'll need to do so manually. The easiest thing to do is to reinstall it with `python setup.py install` and watch the output for the lines that look like this:

```
copying build/lib/bbio/__init__.py -> /usr/lib/python2.7/site-packages/bbio
copying build/lib/bbio/bbio.py -> /usr/lib/python2.7/site-packages/bbio
copying build/lib/bbio/config.py -> /usr/lib/python2.7/site-packages/bbio
```

You'll want to remove the bbio package directory, so in this case it would be:


    # rm  /usr/lib/python2.7/site-packages/bbio
    # rmdir usr/lib/python2.7/site-packages/bbio


The install path may be different depending on your version of Python.