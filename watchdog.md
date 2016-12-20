Note: if your system is using `systemd` you might want to use the systemd watchdog festure as described here: http://0pointer.de/blog/projects/watchdog.html instead of the watchdog described here.

Build package after the image from a bitbake shell on build host

    bitbake watchdog

copy package to target 

    scp .../build/tmp/deploy/ipk/*/*watchdog*.ipk root@192.168.2.107:/home/root

and install it on target

    opkg install watchdog_5.14-r0_cortexa7hf-neon-vfpv4.ipk

configuration

    vi /etc/watchdog.conf 

restart watvchdog with new conf:

    /etc/init.d/watchdog.sh restart