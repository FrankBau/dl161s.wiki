##
build it after the image from a bitbake shell on build host

    bitbake logrotate

copy to target board 

and install on target

    root@raspberrypi3:~# opkg install logrotate_3.9.1-r0_cortexa7hf-neon-vfpv4.ipk

logrotate will configure itself to run daily, check with:

    more /etc/cron.daily/logrotate 
    vi /etc/logrotate.conf

## further reading

* https://linux.die.net/man/8/logrotate
* http://kiros.co.uk/blog/controlling-log-files-on-the-raspberry-pi-using-logrotate/