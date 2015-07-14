<h3>Supported Linux distributions</h3>
<p>CentOS 6.3, RedHat 6.3 and above</p>
<p>Fedora 18 and above</p>
<p>Debian Testing, Ubuntu 12.04 and above</p>
<h3>Setup libvirt and KVM</h3>
<pre>
$ curl http://retspen.github.io/libvirt-bootstrap.sh | sudo sh
</pre>
or if haven't <code>curl</code>
<pre>
$ wget -O - http://retspen.github.io/libvirt-bootstrap.sh | sudo sh
</pre>
<h3>Configuring the firewall</h3>
<h4>CentOS 6, Fedora 18, RedHat EL6</h4>
<p>Open access to libvirt port</p>
<pre>
$ sudo iptables -I INPUT -m state --state NEW -m tcp -p tcp --dport 16509 -j ACCEPT
</pre>
<h4>CentOS 7, Fedora 19+, RedHat EL7 (and other distributions utilizing firewalld)</h4>
<p>Find your firewalld zones:</p>
<pre>
$ sudo firewall-cmd --get-active-zones
</pre>
<p>The zone for the interface which connects the libvirt host and the webvirtmgr host is in the public zone by default, so the command is:</p>
<pre>
$ sudo firewall-cmd --zone=public --add-port 16509/tcp --permanent
</pre>
<pre>
$ sudo firewall-cmd --reload
</pre>
<p> Otherwise substitute --zone=public in the above for the correct zone.</p>
<h4>Ubuntu</h4>
<pre>
$ sudo ufw allow 16509
</pre>
<h3>Common Problems</h3>
<h4>Ubuntu</h4>
<p>**Problem #1: **Libvirt-bin won't start</p>
<p>Verify that libvirt-bin won't start</p>
<pre>
$ sudo service libvirt-bin start
        libvirt-bin start/running, process 19416
$ sudo service libvirt-bin status
        libvirt-bin stop/waiting
</pre>
<p>If after starting libvirt is still in stop/waiting check the log</p>
<pre>
$ sudo tail /var/log/libvirt/libvirtd.log
       2014-02-14 20:11:46.989+0000: 18902: info : libvirt version: 0.9.8
       2014-02-14 20:11:46.989+0000: 18902: error : virNetServerMDNSStart:460 : internal error Failed to create mDNS client: Daemon not running
</pre>
<p>If you see a virNetServerMDNSStart error it means you don't have dBus installed</p>
<pre>
$ apt-get install dbus -q
</pre>
<p>Libvirt-bin should now start!</p>
<pre>
$ sudo service libvirt-bin start
        libvirt-bin start/running, process 19416
$ sudo service libvirt-bin status
        libvirt-bin start/running, process 19416
</pre>
<h3>Setup authorization</h3>
[[Setup TCP authorization]] OR [[Setup SSH authorization]]