<h3>Supported Linux distributions</h3>
<p>CentOS 6.3, RedHat 6.3 and above</p>
<p>Fedora 18 and above</p>
<p>Debian 7, Ubuntu 12.04 and above</p>
<h3>Setup libvirt and KVM</h3>
<pre>
$ curl http://retspen.github.io/libvirt-bootstrap.sh | sudo sh
</pre>
or if not have <code>curl</code>
<pre>
$ wget -O - http://retspen.github.io/libvirt-bootstrap.sh | sudo sh
</pre>
<h3>Configuring the firewall</h3>
<h4>CentOS, Fedora, RedHat</h4>
<p>Open access to ports libvirt</p>
<pre>
$ sudo iptables -I INPUT -m state --state NEW -m tcp -p tcp --dport 16509 -j ACCEPT
</pre>
<h4>Ubuntu</h4>
<pre>
$ sudo ufw allow 16509
</pre>
<h3>Setup authorization</h3>
[[Setup TCP authorization]] OR [[Setup SSH authorization]]