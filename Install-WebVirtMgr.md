## 1. Installation

### Fedora 17+ and 18

Run:

    $ sudo yum -y install git python-pip python-virtinst httpd mod_wsgi python-websockify
    $ sudo python-pip install Django==1.5.5

### Fedora 19+

Run:

    $ sudo yum -y install git python-pip virt-manager httpd mod_wsgi python-websockify
    $ sudo python-pip install Django==1.5.5

### CentOS 6.2, RedHat 6.2 and above

Run:

    $ sudo yum -y install http://dl.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm
    $ sudo yum -y install git python-pip python-virtinst httpd mod_wsgi python-websockify
    $ sudo python-pip install Django==1.5.5

### Debian 7, Ubuntu 12.04 and above

Run:

    $ sudo apt-get install git python-pip virtinst apache2 libapache2-mod-wsgi novnc
    $ sudo ln -s /var/run/apache2 /etc/apache2/run
    $ sudo pip install Django==1.5.5

## 2. Setup

Run: 
    
    $ git clone git://github.com/retspen/webvirtmgr.git -b anna
    $ cd webvirtmgr
    $ ./manage.py syncdb
    
Enter the user information:

    You just installed Django's auth system, which means you don't have any superusers defined.
    Would you like to create one now? (yes/no): yes (Put: yes)
    Username (Leave blank to use 'admin'): admin (Put: your username or login)
    E-mail address: username@domain.local (Put: your email)
    Password: xxxxxx (Put: your password)
    Password (again): xxxxxx (Put: confirm password)
    Superuser created successfully.

## 3. Setup Apache

Copy the folder and change owner (Debian, Ubuntu: "www-data", Fedora, Redhat, CentOS: "apache"):

    $ cd ..
    $ sudo cp -r webvirtmgr /var/www/
    $ sudo chown -R apache:apache /var/www/webvirtmgr

Add file webvirtmgr.conf in conf.d directory (Debian, Ubuntu: "/etc/apache2/conf.d" or RedHat,Fedora,CentOS: "/etc/httpd/conf.d"):

Fedora, Redhat, CentOS:

    WSGISocketPrefix run/wsgi
    <VirtualHost *:80>
        ServerAdmin webmaster@dummy-host.example.com
        ServerName dummy-host.example.com

        WSGIDaemonProcess webvirtmgr display-name=%{GROUP} python-path=/var/www/webvirtmgr
        WSGIProcessGroup webvirtmgr
        WSGIScriptAlias / /var/www/webvirtmgr/webvirtmgr/wsgi.py

        Alias /static /var/www/webvirtmgr/static/
        Alias /media /var/www/webvirtmgr/media/

        <Directory /var/www/webvirtmgr/webvirtmgr>
            <Files wsgi.py>
                Order deny,allow
                Allow from all
            </Files>
        </Directory>

        CustomLog logs/webvirtmgr-access_log common
        ErrorLog logs/webvirtmgr-error_log
    </VirtualHost>

Debian, Ubuntu:

    WSGISocketPrefix run/wsgi
    <VirtualHost *:80>
        ServerAdmin webmaster@dummy-host.example.com
        ServerName dummy-host.example.com

        WSGIDaemonProcess webvirtmgr display-name=%{GROUP} python-path=/var/www/webvirtmgr
        WSGIProcessGroup webvirtmgr
        WSGIScriptAlias / /var/www/webvirtmgr/webvirtmgr/wsgi.py

        Alias /static /var/www/webvirtmgr/static/
        Alias /media /var/www/webvirtmgr/media/

        <Directory /var/www/webvirtmgr/webvirtmgr>
            <Files wsgi.py>
                Order deny,allow
                Allow from all
            </Files>
        </Directory>

        CustomLog ${APACHE_LOG_DIR}/webvirtmgr-access_log common
        ErrorLog ${APACHE_LOG_DIR}/webvirtmgr-error_log
    </VirtualHost>


Reload apache (Debian, Ubuntu: "apache2", Fedora, Redhat, CentOS: "httpd"):

    $ sudo service httpd reload

## 4. Setup Websoket proxy (noVNC)

### CentOS, RedHat, Fedora

Run:

    $ sudo cp /var/www/webvirtmgr/conf/initd/webvirtmgr-novnc-redhat /etc/init.d/webvirtmgr-novnc
    $ sudo service webvirtmgr-novnc start
    $ sudo chkconfig webvirtmgr-novnc on

### Debian, Ubuntu

Run: 

    $ sudo service novnc stop
    $ sudo update-rc.d -f novnc remove
    $ sudo rm /etc/init.d/novnc
    $ sudo cp /var/www/webvirtmgr/conf/initd/webvirtmgr-novnc-ubuntu /etc/init.d/webvirtmgr-novnc
    $ sudo service webvirtmgr-novnc start
    $ sudo update-rc.d webvirtmgr-novnc defaults

## 5. Gunicorn and Supervisor (Only for geeks)

Install gunicorn:

    $ sudo pip install gunicorn

Add line <code>'gunicorn',</code> in file settings.py:

    INSTALLED_APPS = (
    ...
    'gunicorn',
    )

Supervisor settings for webvirtmgr (/etc/supervisor.conf):

    [program:webvirtmgr]
    command=/var/www/webvirtmgr/venv/bin/python /var/www/webvirtmgr/manage.py run_gunicorn -c /var/www/webvirtmgr/conf/gunicorn.conf.py
    directory=/var/www/webvirtmgr
    autostart=true
    autorestart=true
    stdout_logfile=/var/log/supervisor/webvirtmgr.log
    redirect_stderr=true
    
And then install and setup nginx for static files.

## 6. Update

### Read this README.md check settings (maybe something has changed) and then:

    $ cd /path to/webvirtmgr
    $ git pull

## 7. Debug

If have error or not run panel (only for DEBUG or DEVELOP):

    $ ./manage.py runserver 0:8000

Enter in your browser:

    http://x.x.x.x:8000 (x.x.x.x - your server IP address )
