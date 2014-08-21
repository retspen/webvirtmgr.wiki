## Documentation is slightly outdated as webvirtmgr uses nginx now!
### Create SSH private key (On system where WebVirtMgr is installed)

Find directory for Apache user (Ubuntu,Debian: "www-data", Fedora,CentOS: "apache"):

    $ sudo cat /etc/passwd | grep apache | tr ":" " " | awk '{print $6}'
    /var/www

Create .ssh directory for Apache user:

    $ sudo mkdir /var/www/.ssh
    $ sudo chmod 700 /var/www/.ssh
    $ sudo vi /var/www/.ssh/config

File <code>/var/www/.ssh/config</code> must contain:

    StrictHostKeyChecking=no
    UserKnownHostsFile=/dev/null 
   
Create SSH public key in folder <code>/var/www/.ssh/id_rsa</code>:

    $ sudo ssh-keygen
    Enter file in which to save the key (/root/.ssh/id_rsa): /var/www/.ssh/id_rsa

Change owner and permissions for folder <code>/var/www/.ssh</code> (Ubuntu: "www-data."; Fedora,CentOS: "apache."):

    $ sudo chmod -R 0600 /var/www/.ssh/config
    $ sudo chown -R apache:apache /var/www/.ssh

### Set up SSH public key (On libvirt Host Server)

Create user for manager libvirt:

    $ sudo adduser webvirtmgr

Copy <code>/var/www/.ssh/id_rsa.pub</code> to folder (on server) <code>.ssh/authorized_keys</code> user <code>webvirtmgr</code>:
    
    $ sudo mkdir /home/webvirtmgr/.ssh
    $ sudo chmod 700 /home/webvirtmgr/.ssh
    $ sudo cp /var/www/.ssh/id_rsa.pub /home/webvirtmgr/.ssh/authorized_keys
    $ sudo chmod 0600 /home/webvirtmgr/.ssh/authorized_keys
    $ sudo chown -R webvirtmgr:webvirtmgr /home/webvirtmgr/.ssh

**Set up permissions to manage libvirt**

**Ubuntu:**

    $ sudo adduser webvirtmgr libvirtd

**Fedora, CentOS:**

Create file <code>/etc/polkit-1/localauthority/50-local.d/50-libvirt-remote-access.pkla</code> (permissions for user <code>webvirtmgr</code>):

    [Remote libvirt SSH access]
    Identity=unix-user:webvirtmgr
    Action=org.libvirt.unix.manage
    ResultAny=yes
    ResultInactive=yes
    ResultActive=yes