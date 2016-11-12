FAQ:

### Q: Is there a documentation of the DL-161S protocol

A: yes, somehow: http://sigrok.org/wiki/Voltcraft_DL-161S

### Q: cp210x driver is autoloaded when the data logger is connected. How to remove that?

A: list the device and unbind it:

    # tree /sys/bus/usb/drivers/
    # ls /sys/bus/usb/drivers/cp210x/
      1-1.2:1.0  bind  uevent  unbind
    # echo -n "1-1.2:1.0" > /sys/bus/usb/drivers/cp210x/unbind
      cp210x ttyUSB0: cp210x converter now disconnected from ttyUSB0
      cp210x 1-1.2:1.0: device disconnected

If the driver is a loadable kernel module, you may remove it using modprobe:

    sudo modprobe -r cp210x

