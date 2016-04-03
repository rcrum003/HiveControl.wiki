1. Download and install default raspbian image to an SD card

2. Plug SD card into your PI

3. Run raspi-config to expand your filesystem
A. Select "Expand FileSystem"
B. Select "Finish"
C. Reboot, when it asks.

4. After reboot run:

  ``curl https://raw.githubusercontent.com/rcrum003/HiveControl/master/install.sh -o install.sh``
    sudo bash ./install.sh
