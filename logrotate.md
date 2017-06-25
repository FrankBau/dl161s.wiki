##
build it after the image from a bitbake shell on build host

    bitbake logrotate

copy to target board 

and install on target

    root@raspberrypi3:~# opkg install logrotate

logrotate will configure itself to run daily, check with:

    root@raspberrypi3:~# more /etc/cron.daily/logrotate 
    root@raspberrypi3:~# vi /etc/logrotate.conf

## further reading

* https://linux.die.net/man/8/logrotate
* http://kiros.co.uk/blog/controlling-log-files-on-the-raspberry-pi-using-logrotate/