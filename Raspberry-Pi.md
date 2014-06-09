# Install

We start from a fresh new Raspbian install and a user gelato who is member of the sudoers.

## Debian Packages

`
sudo apt-get install python-dev python-setuptools rabbitmq-server uzbl matchbox unclutter nodm fbi python-daemon python-webpy memcached python-memcache
`

## Python Packages

`sudo easy_install pip`

`sudo pip install evdev requests celery`


## Configure

http://blog.qruizelabs.com/2014/04/29/raspberrypi-kiosk-matchbox-uzbl/

# GPIO

* Tiroir 1 = 17
* Tiroir 2 = 27
* Tiroir 3 = 22
* Porte = 23
* Lock = 24