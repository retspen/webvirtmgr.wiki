<h3>Supported Linux distributions</h3>
<p>CentOS 6.3, RedHat 6.3 and above</p>
<p>Fedora 18 and above</p>
<p>Debian 7, Ubuntu 12.04 and above</p>
<h3>Setup libvirt and KVM</h3>
<pre>
$ wget -O - https://raw.github.com/retspen/webvirtmgr/anna/conf/libvirt-bootstrap.sh | sudo sh
</pre>
<h3>Configuring authorization</h3>
<p>Adding users and setting their passwords is done with the <code>saslpasswd2</code> command. When running this command it is important to tell it that the appname is <code>libvirt</code>. As an example, to add a user <code>fred</code>, run</p>
<pre>
$ sudo saslpasswd2 -a libvirt fred
Password: xxxxxx
Again (for verification): xxxxxx
</pre>
<br>
<p>To see a list of all accounts the <code>sasldblistusers2</code> command can be used. This command expects to be given the path to the libvirt user database, which is kept in <code>/etc/libvirt/passwd.db</code></p>
<pre>
$ sudo sasldblistusers2 -f /etc/libvirt/passwd.db
fred@webvirtmgr.net: userPassword
</pre>
<p>To disable a user's access, use the command <code>saslpasswd2</code> with the <code>-d</code></p>
<pre>
$ sudo saslpasswd2 -a libvirt -d fred
</pre>
<h3>Configuring the firewall</h3>
<h4>ContOS, Fedora, RedHat</h4>
<p>Open access to ports libvirt</p>
<pre>
$ sudo iptables -I INPUT -m state --state NEW -m tcp -p tcp --dport 16509 -j ACCEPT
</pre>
<h4>Ubuntu</h4>
<pre>
$ sudo ufw allow 16509
</pre>
..and check `/etc/default/libvirt-bin` it should have -l "listen mode"
<pre>
# options passed to libvirtd, add "-l" to listen on tcp
libvirtd_opts="-d -l"
</pre>
<h3>Verify settings</h3>
<p>Before you add the ip address of your server in the control center perform the following test</p>
<pre>
$ virsh -c qemu+tcp://<strong>IP_address</strong>/system nodeinfo
Please enter your authentication name: fred
Please enter your password: xxxxxx
CPU model:           x86_64
CPU(s):              2
CPU frequency:       2611 MHz
CPU socket(s):       1
Core(s) per socket:  2
Thread(s) per core:  1
NUMA cell(s):        1
Memory size:         2019260 kB
</pre>
<p>If you have same error:</p>
<pre>
$ virsh -c qemu+tcp://<strong>IP_address</strong>/system nodeinfo
Please enter your authentication name: fred
Please enter your password:
error: authentication failed: authentication failed
error: failed to connect to the hypervisor
</pre>
<p>Try input login with domain <code>sasldblistusers2 -f /etc/libvirt/passwd.db</code></p>
<pre>
fred@webvirtmgr.net
</pre>