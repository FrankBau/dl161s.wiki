# dl161s

# dl-161s
sound level data logger

The protocol seems to be the same as described here:

http://www.produktinfo.conrad.com/datenblaetter/100000-124999/100032-da-01-en-Schnittstelle_DL160S_SCHALLPDATENLOGGER.pdf

see also:

https://sigrok.org/wiki/Voltcraft_DL-160S

# dependencies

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
