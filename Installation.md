# Base System requirements

## Hardware

* 1GB of ram
* 2-4 CPU cores

## Software

* Ubuntu 14.04 
* Python 3.4
* Postgres with PostGIS

### Ubuntu 14.04 Package List

* python3-pip
* postgresql-server-dev-all
* psycopg2

Or as one command:
<pre>

</pre>

### Third Party Modules
Make sure you are installing the python 3.x version of these modules (using your distribution's package manager, pip3 or pip-python3)

* django-filter
* django-dashing
* django-guardian
* django-bootstrap3
* requests
* djangorestframework
* django-bootstrap-navtags
* django-formtools

# Getting Started
<pre>
$ git clone https://github.com/wl-net/dataview.git
</pre>
Follow the **Configuration** section to learn how to configure Dataview.

Once configured:
<pre>
$ python3 manage.py runserver 0.0.0.0:8000
</pre>

To deploy Dataview with Apache review the **Configure Apache** section. Navigate to the instance you configured, for example http://DATAVIEW:8000/ to get started.

# Configuration
1. Copy dataview/settings.dist.py to dataview/settings.py 
2. Set the SECRET_KEY directive.
3. Set the STATIC_ROOT directive to <pre>/path/to/dataview/.static</pre>
4. Configure the DATABASES section.
5. Follow the section on "Postgres Configuration"
6. run <pre>python3 manage.py syncdb</pre>
7. run <pre>echo "yes" | python3 manage.py collectstatic</pre>

Detailed documentation of core django configuration options is provided on the djangoproject website:
https://docs.djangoproject.com/en/1.7/ref/settings/

# Configure Postgres

1. Change user to the postgres user:
<pre># su postgres -</pre>
2. Create the user for dataview
<pre>$ createuser myuser</pre>
3. Run the postgres shell:
<pre>$ psql template1</pre>
4. Create the database
<pre>CREATE DATABASE dataview;</pre>
5. Allow access to the database
<pre>
GRANT ALL ON ALL TABLES IN SCHEMA public to "myuser";
GRANT ALL ON ALL SEQUENCES IN SCHEMA public to "myuser";
GRANT ALL ON ALL FUNCTIONS IN SCHEMA public to "myuser";
</pre>
Note: Press ctrl+d to escape the postgres shell.

6. Login to your new database:
<pre>$ psql dataview</pre>
7. Enable PostGIS:
<pre>
CREATE EXTENSION postgis;
CREATE EXTENSION postgis_topology;
CREATE EXTENSION fuzzystrmatch;
CREATE EXTENSION postgis_tiger_geocoder;
</pre>

# Run (in test mode):
<pre>
$ python3 manage.py runserver 0.0.0.0:8000
</pre>

# Configure Apache
<pre>
$ cp dataview/config/dataview.conf /etc/apache2/sites-available/
$ sudo a2ensite dataview
$ sudo service apache2 restart
</pre>