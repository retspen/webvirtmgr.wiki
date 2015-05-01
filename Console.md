# Console

WebVirtMgr permit to access to VNC/SPICE instance console directly through web browser using HTML5 client. To connect to the console, the HTML5 client use websocket proxy service implementing by _webvirtmgr-console_ script. This script is running in parallel of WebVirtMgr on 6080 TCP port (by default, could be configure using _WS_PORT_ variable in your _local_settings.py_ file) on act as proxy between HTML5 client and instance console socket.

## Encrypted and Unencrypted connections

The _webvirtmgr-console_ script is able to handle both encrypted and unencrypted connection. HTML5 client will try to established encrypted connection if the console page is accessed through HTTPS. To handle encrypted connection, a valid SSL certificate have to be configured for _webvirtmgr-console_ script. This certificate have to be recognized as safe by client web browser and have to be generated for the right domain name use to connect to _webvirtmgr-console_ script. This domain name could be configured using _WS_PUBLIC_HOST_ variable in your _local_settings.py_ file. If it's not, the domain name (or IP address) use to access to WebVirtMgr will be used.

The certificate use by _webvirtmgr-console_ script have to be configured using _WS_CERT_ variable in _local_settings.py_ file. The absolute path to the certificate file have to be used. This file must contain both private and public key. You could find an example of file in _console/cert.pem_.

If the your certificate was issued by a certification authority, you could have to provide certification chain. According to [Python SSL documentation](https://docs.python.org/dev/library/ssl.html#certificate-chains), you have to put authorities certificates at the end of your certificate file. Be careful of the certificates orders, it matters.

## Technical details

On click console link, WebVirtMgr will detect instance console type (VNC or SPICE) and open the right HTML5 client in a popup page. This page is call with a _token_ in URL. This _token_ specify to witch instance you want to connect. It's a concatenation of host ID and instance UUID separated by dash.

This _token_ will be pass to _webvirtmgr-console_ script trough a cookie. By using the cookie value, _webvirtmgr-console_ script will retrieve instance console informations, and open socket to it :

* If console is listening on localhost (or a local UNIX socket) and this instance is running on an host witch is access by WebVirtMgr trough a SSH connection, a SSH tunnel will be used.
* If console is listening on a local UNIX socket and the instance is running on the same host running WebVirtMgr (and access trough local UNIX socket), a connection is open on the instance UNIX socket.
* In another case, console socket is open by using visualization hostname (or IP) and the console port.

If a connection is successfully open to the console socket, _webvirtmgr-console_ script will proxying all traffic between it's websocket to the console TCP socket.

## Troubling shoot

### "connect timeout" error

This error mean your web browser fail to connect to websocket proxy server. Firstly, verify that you have properly configure _webvirtmgr-console_ script (refer to the [dedicated section](#check-webvirtmgr-console-is-properly-configured-and-running)).

Finally, check that your firewall does not block traffic on TCP 6080 port from your web browser.

### "Unexpected protocol mismatch." error

This error mean that HTML5 client does not understand the server. It's most often a problem corresponding to a problem on _webvirtmgr-console_ script : Check it's log files in _/var/log/supervisor/webvirtmgr-console*.log_.

In most case, proxy fail to get valid informations of the instance's console or fail to connect on it. It's could be due to an error in the configuration of the _graphics_ device of your instance (refer to the [dedicated section](#check-your-instances-console-configuration)).

### Check your installation

#### Check your instance's console configuration

Check in the XML configuration of your instance that it's _graphics_ device look like :

  <graphics type='spice' autoport='yes' address='0.0.0.0'>
    <listen type='address' address='0.0.0.0'/>
  </graphics>

The listen address depend of your installation : 
* If WebVirtMgr access to your virtualization host directly trough Libvirt TCP socket, your instances's consoles have to be listenning on the physical host IP address (or _0.0.0.0_) otherwise, proxy can't connect on it.
* If your virtualization host is access trough SSH connection, a SSH tunnel will be used and your instances's console could be listening only on the loopback interface.
* If your virtualization host is the same host that running WebVirtMgr, your instances's consoles could also be listening only on the loopback interface.

#### Check _webvirtmgr-console_ is properly configured and running

To known if _webvirtmgr-console_ is properly configured, check that this configuration variables is properly set :

* **WS_HOST :** the listening IP address. Must be configured with the public IP address of your WebVirtMgr host
* **WS_PORT :** the listening TCP port. By default, it's _6080_ TCP port. If you also use Nova noVNC service that using the same port, you have to change this port.
* **WS_CERT :** the SSL certificate used for encrypted connection. This parameter is particularly important if your WebVirtMgr web interface is reachable trough HTTPS, that mean that console websocket connection will be encrypted. Check _Encrypted and Unencrypted connections_ section to verify that you are using a valid file.

You also have to verify that WebVirtMgr is properly configure to connect on the websocket of _webvirtmgr-console_ script. Check in particular, the _WS_PUBLIC_HOST_ variable : It's variable must contain the hostname (or IP address) that clients web browser have to use to connect to the websocket. If you are using a reverse proxy, this variable must contain your reverse proxy hostname.

To known if _webvirtmgr-console_ script is running and listening, run this command :

    ~# netstat -lnp|grep 6080
    tcp        0      0 0.0.0.0:6080            0.0.0.0:*               LISTEN      15141/python

The server have to be running on _0.0.0.0_ (or the your public IP address) but not on localhost (unless if you are using a reverse proxy).