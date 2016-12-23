### Q: On what hardware does the software run?

The software was build to run on RaspberryPi3 and similar boards like Embest MarS Board.
Testing was done on a 64-bit Ubunutu 16.04 machine. 
A yocto cross-development platform was used to build the linux distro for the target board

### Q: How to setup a package server for the target board

http://www.jumpnowtek.com/yocto/Using-your-build-workstation-as-a-remote-package-repository.html

### Q: Is there a documentation of the DL-161S protocol

A: yes, somehow: http://sigrok.org/wiki/Voltcraft_DL-161S

### Q: The cp210x serial port driver is autoloaded when the data logger is connected. Can we use that?

A: don't know. The driver installs a new serial port /dev/ttyUSB0, 
But, when using it, I got an error (on RasPi3 and Ubuntu 16.04 amd64):

    root@raspberrypi3:~# stty -a -F /dev/ttyUSB0
    [ 1656.093597] cp210x ttyUSB0: cp210x_open - Unable to enable UART

This seems to be a common issue. If you have a solution, pls. let me know.

### Q: How to remove the cp210x driver ?

A: list the device and unbind it:

    # tree /sys/bus/usb/drivers/
    # ls /sys/bus/usb/drivers/cp210x/
      1-1.2:1.0  bind  uevent  unbind
    # echo -n "1-1.2:1.0" > /sys/bus/usb/drivers/cp210x/unbind
      cp210x ttyUSB0: cp210x converter now disconnected from ttyUSB0
      cp210x 1-1.2:1.0: device disconnected

If the driver is a loadable kernel module, you may remove it using modprobe:

    sudo modprobe -r cp210x

### Q: How to permanently prevent cp210x driver from loading

A: Create  file `/etc/modprobe.d/blacklist_cp210x.conf` and add a line containing `cp210x`:

    echo "blacklist cp210x" | sudo tee  /etc/modprobe.d/blacklist_cp210x.conf

### Q: How to start a script when Linux is booting ?

A: Depends on your system. Here is a solution for system v style inittab:

Edit your script, make it executable and let `update-rc.d` do the rest:

    # vi /etc/init.d/myscript.sh
    # chmod +x /etc/init.d/myscript.sh
    # update-rc.d myscript.sh defaults 100

### Q: How to adjust the time zone
A: 

    unlink /etc/localtime
    ln -s /usr/share/zoneinfo/Europe/Paris /etc/localtime

### Q: what could I do to improve stability
A:
* use [[logrotate]] to keep more logs:
* enable hardware [[watchdog]]
* Raspi3: mine had a bug spilling rsyslog, see https://www.raspberrypi.org/forums/viewtopic.php?f=63&t=134971#p898539
