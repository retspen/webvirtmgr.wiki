### Stop apache service

Fedora, CentOS, RedHat:

    $ sudo service httpd stop

Fedora, CentOS, RedHat:

    $ sudo service apache stop

### Copy data from DB:

    $ cd /var/www/webvirtmgr
    $ sqlite3 webvirtmgr.sqlite3
    sqlite> select * from instance_host;
    
Ctrl + D, copy password, login fields are separated by the <code>|</code> :

    $ rm webvirtmgr.sqlite3

### Install package python-virtinst:

Fedora, CentOS, RedHat:

    $ sudo yum install python-virtinst

or Ubuntu, Debian:

    $ sudo apt-get install virtinst

### Update panel and change branch:

    $ git pull
    $ git checkout anna
    $ ./manage.py syncdb 

### Start apache service

Fedora, CentOS, RedHat:

    $ sudo service httpd start

Fedora, CentOS, RedHat:

    $ sudo service apache start