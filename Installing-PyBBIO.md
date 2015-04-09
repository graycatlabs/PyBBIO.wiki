It is assumed that your Beaglebone is already set up and configured on your network, and that you have already SSHed onto it. These steps must all be run with root privileges. 

The first step is to install the dependencies: 

On Angstrom:

    # opkg update && opkg install python-distutils python-setuptools python-mmap python-pyserial python-smbus python-pip

On Debian or Ubuntu:

    # apt-get update && apt-get install python-serial python-setuptools python-dev python-smbus python-pip


If you are using a recent Debian image with a 3.14 kernel you will need to downgrade to the 3.8 kernel to use PyBBIO. First check you're kernel version:

    # uname -r

If the printed version starts with '*3.8.*' you can skip this step, otherwise if it starts with '*3.14.*' downgrade to 3.8 with:

    # apt-get update && apt-get install linux-image-3.8.13-bone70
    # reboot

If you are using a BeagleBone Black you will also need the Device Tree compiler. Try:

    # which dtc

If nothing is printed, install dtc. Do not install it from (debain or ubuntu) repository or you get `dtc: invalid option — ‘@’` install instead the github version: 

    # cd /tmp/
    # wget -c https://raw.github.com/RobertCNelson/tools/master/pkgs/dtc.sh 
    # chmod +x dtc.sh 
    # ./dtc.sh 

Use pip to install the most recent stable version:

    # pip install --upgrade PyBBIO

You should be ready to go!

--------------
If you want to install the latest development version you can grab the source from Github instead:

    # cd ~
    # git clone git://github.com/alexanderhiam/PyBBIO.git
    # cd PyBBIO
    # python setup.py install
--------------

PyBBIO should now be installed correctly. Run the blink example to make sure all is well:

    # cd /usr/local/lib/PyBBIO/examples
    # python blink.py

And confirm that the LEDs next to the Ethernet jack labelled USR2 and USR3 are blinking back and forth. 

Some PyBBIO libraries may have additional dependencies, so be sure to check their documentation pages.
 
##Updating
I am working as fast as I can to add support for many of the features that the BeableBone's AM335x processor has to offer, so you'll want to make sure your version is up to date. 

To make sure you have the latest stable release:

    # pip install --upgrade PyBBIO

---------------
Again, if you want to be running the latest development code you can update with git:

    # cd ~/PyBBIO
    # git pull
    # python setup.py install

---------------

##Uninstalling
PyBBIO can be uninstalled using pip, regardless of which install method you used. Simply run:

    # pip uninstall PyBBIO

If you want to fully remove all traces of PyBBIO you should also run:

    # rm -r /lib/firmware/PyBBIO-* /usr/local/lib/PyBBIO