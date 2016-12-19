# dl161s
sound level data logger

The protocol seems to be the same as described here:

http://www.produktinfo.conrad.com/datenblaetter/100000-124999/100032-da-01-en-Schnittstelle_DL160S_SCHALLPDATENLOGGER.pdf

see also:

https://sigrok.org/wiki/Voltcraft_DL-160S

## source code dependencies

written with libusb 0.1 API, therefore
* libusb-1_0-devel
* libusb-compat-devel
need to be installed, e.g.

    sudo apt-get install libusb-dev

# how to build

## cross-compile with bitbake (Yocto) 
Install dl161s in an existing recipe layer (or create a new layer for it)

    bitbake dl161s

## native compile on the target (using autotools)

(`sudo apt-get install autoconf` needed)

    cd dl161s
    ./autogen.sh 
    ./configure 
    make
    sudo make install

## poor man's native build

    cd dl161s/src
    gcc -o dl161s dl161s.c -lusb

# test

Insert the datalogger and make sure, that the `cp210x` kernel module does not get loaded (see [[FAQ]]).

`dl161s` writes the measurment data to a file in `/www/pages/logs`. Create that folder if it does not exist. 

    sudo mkdir -p /www/pages/logs

`dl161s` writes log messages to the syslog. Check /var/log/messages or /var/log/syslog etc.. for log messages.

    sudo dl161s

The program will (hopefully) run forever. If it returns, an error occured. Check syslog:

    grep dl161s /var/log/syslog

For a longer test, you may start dl161s as a background task:

    sudo dl161s &

Now, check the measurement data:

    ls -l /www/pages/logs/

# setting up webserver

`lighttpd` with PHP support is used here, you may choose another webserver.
Install it using:

    sudo apt-get install lighttpd
    sudo apt-get install php5 php5-fpm

Edit the lighttpd conf file:

    sudo vi /etc/lighttpd/lighttpd.conf

Make sure that under `server.modules` the modules `mod_access` and `mod_fastcgi` are enabled (for file level access and PHP) and set the document root:

    server.document-root        = "/www/pages/"

Enable or add a section corresponding to PHP:

    fastcgi.server             = ( ".php" =>
                               ( "localhost" =>
                                 (
                                   "socket" => "/tmp/php-fastcgi.socket",
                                   "bin-path" => "/usr/bin/php-cgi"
                                 )
                               )
                            )

Save your edits and restart the webserver to make your changes effective:

    sudo /etc/init.d/lighttpd restart

Now, it should be possible to see the files on the web. 