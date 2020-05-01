# HiveControl - BeeCounter Setup
This readme is useful if you are setting up the BeeCounter outside of the normal install process.

This only works with the Raspi-Cam. USB cameras are not supported (though easy for you to modify the code)

Note: this will take 1-3 hrs of compile time.
Also, this is fairly stable, but your mileage may vendor.

Installation of the beecounter is an option during the install.
Pass the proper switch to compile the beecounter software
./install.sh -b

To see all possible switches use, ./install.sh -h

HiveControl Installation Help
-b  Use RaspiCam as a Beecounter Setup (Warning: Can take up to 8 hrs to run)
-w  Use RaspiCam as Livestream
-x  Install XRDP for you Windows Users
-k  Touch Screen Keyboard Install
-h or -?  This help message
-d  Turn on Debugging