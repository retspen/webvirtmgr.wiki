### Create SSH public key (Where installed WebVirtMgr)

Create .ssh directory for user Apache:

    $ sudo mkdir /var/www/.ssh
    $ sudo chomod 700 /var/www/.ssh
    $ sudo vi /var/www/.ssh/config

File <code>/var/www/.ssh/config</code> must contains:

    StrictHostKeyChecking=no
    UserKnownHostsFile=/dev/null 
   
Create SSH public key in folder <code>/var/www/.ssh/id_rsa</code>:

    $ sudo ssh-keygen
    Enter file in which to save the key (/root/.ssh/id_rsa): /var/www/.ssh/id_rsa

Change owner and permissions to folder <code>/var/www/.ssh</code> (Ubuntu: "www-data."; Fedora,CentOS: "apache."):

    $ sudo chmod -R 0600 /var/www/.ssh/*
    $ sudo chown -R apache. /var/www/.ssh
