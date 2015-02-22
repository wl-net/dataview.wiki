# Base System requirements

## Hardware

* 4GB of ram
* 2-4 CPU cores

## Software

* Ubuntu 14.04 
* Python 3.4

### Third Party Modules
Make sure you are installing the python 3.x version of these modules (using your distribution's package manager, pip3 or pip-python3)

* django-guardian
* django-bootstrap3
* requests

# Run (in test mode):
<pre>
$ git clone https://github.com/wl-net/dataview.git
</pre>

Edit dataview/settings.py to set SECRET_KEY.

<pre>
$ python3 manage.py runserver 0.0.0.0:8000
</pre>

# Installation steps
<pre>
$ git clone https://github.com/wl-net/dataview.git
$ cd dataview
$ cp dataview/config/dataview.conf /etc/apache2/sites-available/
$ sudo a2ensite dataview
</pre>