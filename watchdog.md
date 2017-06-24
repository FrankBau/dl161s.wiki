Build package after the image from a bitbake shell on build host

    bitbake watchdog

copy package to target 

    scp .../build/tmp/deploy/ipk/*/*watchdog*.ipk root@192.168.2.107:/home/root

and install it on target

    opkg install watchdog_5.14-r0_cortexa7hf-neon-vfpv4.ipk

configuration

    vi /etc/watchdog.conf 

restart watchdog with new conf:

    /etc/init.d/watchdog.sh restart

## systemd

Note: if your system is using systemd you should use the systemd watchdog feature as described here: http://0pointer.de/blog/projects/watchdog.html 