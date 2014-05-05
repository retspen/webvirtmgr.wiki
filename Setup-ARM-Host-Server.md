<h3>Supported Hardware</h3>
<p>Samsung Chromebook (With KVM Patches)</p>
<p>Samsung Arndale (Linaro)</p>
<h3>Setup Arndale</h3>
[Install Linaro Image to Arndale](http://releases.linaro.org/14.04/ubuntu/boards/arndale)
<h3>Setup Chromebook</h3>
<p>Install Guide</p>
[KVM on Chromebook](http://www.virtualopensystems.com/en/solutions/guides/kvm-on-chromebook/)
<p>Install Notes</p>
<p> * Check that is dev_boot_signed_only is set to zero. Press 'tab' when at OS check screen to display variables.</p>
<p> * Build uboot from source, then use the sdcard.sh utility to create the required partitions.</p>
<pre>
$ git clone git://github.com/virtualopensystems/u-boot.git
</pre>
<pre>
$ cd u-boot
</pre>
<pre>
$ ./scripts/build.sh
</pre>
<pre>
$  ./scripts/sdcard.sh /dev/sdX
</pre>
<p> * Debootstrap Debian sid from ARM Host</p>
<pre>
$  mount /dev/sdX4 tmp/
</pre>
<pre>
$  debootstrap --arch=armhf sid tmp/
</pre>
<pre>
$  chroot tmp/
</pre>
<pre>
$  passwd
</pre>
<h3>Supported Linux distributions</h3>
<p>Debian 7, Ubuntu 12.04 and above</p>
<h3>Setup libvirt and KVM</h3>
<pre>
$ apt-get install qemu-system libvirt-bin sasl2-bin
</pre>
<h3>Configure libvirt</h3>
<p>Add options -d and -l to /etc/default/libvirt-bin</p>
<pre>
$ libvirtd_opts="-d -l"
</pre>
<p>Uncomment the following from /etc/libvirt/libvirtd.conf</p>
<pre>
$ listen_tls = 0
$ listen_tcp = 1
</pre>
<p>Restart libvirt-bin</p>
<pre>
$ sudo service libvirt-bin restart
</pre>
<h3>Setup authorization</h3>
[[Setup TCP authorization]] OR [[Setup SSH authorization]]