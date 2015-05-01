# Console

WebVirtMgr allows to access to the VNC/SPICE instance console directly through a web browser using a HTML5 client. To connect to the console, the HTML5 client uses websocket proxy service implemented by _webvirtmgr-console_ script. This script is running in parallel of WebVirtMgr on 6080 TCP port (by default, could be configured using _WS_PORT_ variable in your _local_settings.py_ file) on act as proxy between HTML5 client and instance console socket.

## Encrypted and Unencrypted connections

The _webvirtmgr-console_ script is able to handle both encrypted and unencrypted connections. HTML5 client will try to established an encrypted connection if the console page is accessed through HTTPS. To handle encrypted connections, a valid SSL certificate has to be configured for _webvirtmgr-console_ script. This certificate has to be recognized as safe by the client web browser and has to be generated for the right domain name used to connect to _webvirtmgr-console_ script. This domain name could be configured using _WS_PUBLIC_HOST_ variable in your _local_settings.py_ file. If it's not, the domain name (or IP address) used to access to WebVirtMgr will be used.

The certificate used by _webvirtmgr-console_ script has to be configured using _WS_CERT_ variable in _local_settings.py_ file. The absolute path to the certificate file has to be used. This file must contain both private and public keys. You could find an example of file in _console/cert.pem_.

If the your certificate was issued by a certification authority, you could have to provide certification chain. According to [Python SSL documentation](https://docs.python.org/dev/library/ssl.html#certificate-chains), you have to put authorities certificates at the end of your certificate file. Be careful of the certificates orders, it matters.

## Technical details

On click console link, WebVirtMgr will detect instance console type (VNC or SPICE) and open the right HTML5 client in a popup page. This page is called with a _token_ in URL. This _token_ specifies which instance you want to connect to. It's a concatenation of host ID and instance UUID separated by dash.

This _token_ will be passed to _webvirtmgr-console_ script trough a cookie. By using the cookie value, _webvirtmgr-console_ script will retrieve instance console informations, and open socket on it :

* If console is listening on localhost (or a local UNIX socket) and this instance is running on an host which is accessed by WebVirtMgr trough a SSH connection, a SSH tunnel will be used.
* If console is listening on a local UNIX socket and the instance is running on the same host running WebVirtMgr (and access trough local UNIX socket), a connection is opened on the instance UNIX socket.
* In any other cases, console socket is opened by using visualization hostname (or IP address) and the console port.

If a connection is successfully opened to the console socket, _webvirtmgr-console_ script will proxying all traffic between its websocket and the console TCP socket.

## Troubling shoot

### "connect timeout" error

This error means your web browser failed to connect to websocket proxy server. Firstly, verify that you have properly configure _webvirtmgr-console_ script (refer to the [dedicated section](#check-webvirtmgr-console-is-properly-configured-and-running)).

Finally, check that your firewall does not block traffic on TCP 6080 port from your web browser.

### "Unexpected protocol mismatch." error

This error means that HTML5 client does not understand the server. It's most often a problem corresponding on _webvirtmgr-console_ script : Check the log files in _/var/log/supervisor/webvirtmgr-console*.log_.

In most cases, proxy failed getting valid informations of the instance's console or failed to connect to it. It could be due to an error in the configuration of the _graphics_ device of your instance (refer to the [dedicated section](#check-your-instances-console-configuration)).

### Check your installation

#### Check your instance's console configuration

Check in the XML configuration of your instance that _graphics_ device looks like :

  <graphics type='spice' autoport='yes' address='0.0.0.0'>
    <listen type='address' address='0.0.0.0'/>
  </graphics>

The listen address depends of your installation : 
* If WebVirtMgr access to your virtualization host directly trough Libvirt TCP socket, your instances's consoles have to listen to the physical host IP address (or _0.0.0.0_) otherwise, proxy can't connect to it.
* If your virtualization host is accessed trough a SSH connection, a SSH tunnel will be used and your instances's console could listen only to the loopback interface.
* If your virtualization host is the same host that running WebVirtMgr, your instances's consoles could also listen only to the loopback interface.

#### Check _webvirtmgr-console_ is properly configured and running

To known if _webvirtmgr-console_ is properly configured, check that this configuration variables are properly set :

* **WS_HOST :** the listening IP address. Must be configured with the public IP address of your WebVirtMgr host
* **WS_PORT :** the listening TCP port. By default, it's _6080_ TCP port. If you also use Nova noVNC service that using the same port, you have to change this port.
* **WS_CERT :** the SSL certificate used for encrypted connection. This parameter is particularly important if your WebVirtMgr web interface is reachable trough HTTPS, that means that console websocket connection will be encrypted. Check _Encrypted and Unencrypted connections_ section to verify that you are using a valid file.

You also have to verify that WebVirtMgr is properly configured to connect on the websocket of _webvirtmgr-console_ script. Check in particular, the _WS_PUBLIC_HOST_ variable : This variable must contain the hostname (or IP address) that clients web browser have to use to connect to the websocket. If you are using a reverse proxy, this variable must contain your reverse proxy hostname.

To known if _webvirtmgr-console_ script is running and listening, run this command :

    ~# netstat -lnp|grep 6080
    tcp        0      0 0.0.0.0:6080            0.0.0.0:*               LISTEN      15141/python

The server has to be running on _0.0.0.0_ (or the your public IP address) but not on localhost (unless if you are using a reverse proxy).