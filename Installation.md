# Base System requirements

## Hardware

* 4GB of ram
* 2-4 CPU cores

## Software

* Ubuntu 14.04 
* Python 3.4

### Third Party Modules

* django-guardian
* django-bootstrap3
*

# Installation steps
<pre>
$ git clone https://github.com/wl-net/dataview.git
$ cd dataview
$ cp dataview/config/dataview.conf /etc/apache2/sites-available/
$ sudo a2ensite dataview
</pre>