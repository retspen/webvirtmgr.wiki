This configuration is useful for situations when **webvirtmgr** is installed on the same host as KVM/libvirt hypervisor.

On webvirtmgr web page click on _Connections_, then _Add Connection_ and choose the _Local Socket_. Enter any label name and click _Add_. Your local connection is added.

### Possible issues:

Error after creating local connection in web-interface:

    Failed to connect socket to '/var/run/libvirt/libvirt-sock': Permission denied

Or in `/var/log/supervisor/webvirtmgr.log` log file:

    libvirt: XML-RPC error : Failed to connect socket to '/var/run/libvirt/libvirt-sock': Permission denied

Both errors are caused by unsufficient permissions to access the libvirt Unix socket.

```console
$ ls -l /var/run/libvirt/libvirt-sock
srwxrwx--- 1 root libvirtd 0 févr. 12 16:03 /var/run/libvirt/libvirt-sock

$ sudo usermod -a -G libvirtd $USER
# Where $USER is a user, that runs a gunicorn instance, which manages the webvirtmgr connections.
To find that user you may run:
$ ps -ef | grep run_gunicorn | awk 'NR==1{ print $1 }'
```

After adding the user to the group the supervisor service should be restarted:

### Ubuntu, Debian

    $ sudo service supervisor stop
    $ sudo service supervisor start

### CentOS, RedHat, Fedora

    $ sudo service supervisord stop
    $ sudo service supervisord start
