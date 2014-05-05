<h3>Supported Hardware</h3>
<p>Samsung Chromebook (With KVM Patches)</p>
<p>Samsung Arndale (Linaro)</p>
<h3>For ARM Host Server Setup</h3>
[[Setup ARM Host Server|Setup ARM Host Server]]
<h3>Guest Images for ARM A15</h3>
<p>Install at /var/lib/libvirt/images</p>
[ARM A15 Kernel](http://images.armcloud.us/linaro/kvm/zImage)

[ARM A15 DTB](http://images.armcloud.us/linaro/kvm/vexpress-v2p-ca15-tc1.dtb)

[Linaro 14.04 Ubuntu Nano Image](http://images.armcloud.us/linaro/kvm/kvm.qcow2.gz)

<h3>Unpack and convert qcow2 to raw</h3>
<pre>
$ gunzip kvm.qcow2.gz
</pre>
<pre>
$ qemu-img convert -O raw kvm.qcow2 kvm.img
</pre>
<h3>Add Guest</h3>
<p>New Instance -> From Template -> Use defaults</p>
<h3>Edit Guest XML</h3>
<p>This is a WIP: Need to add support to specify direct kernel boot</p>
```xml
<domain type='kvm' id='10'>
  <name>arm-kvm-01</name>
  <uuid>851826aa-6926-779f-2f17-626140141412</uuid>
  <description>None</description>
  <memory unit='KiB'>1048576</memory>
  <currentMemory unit='KiB'>1048576</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='armv7l' machine='vexpress-a15'>hvm</type>
    <kernel>/var/lib/libvirt/images/zImage</kernel>
    <cmdline>root=/dev/vda2 rw rootwait mem=1024M console=ttyAMA0 38400n8</cmdline>
    <dtb>/var/lib/libvirt/images/vexpress-v2p-ca15-tc1.dtb</dtb>
    <boot dev='hd'/>
  </os>
  <features>
    <acpi/>
    <apic/>
    <pae/>
  </features>
  <cpu>
  </cpu>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <devices>
    <emulator>/usr/bin/qemu-system-arm</emulator>
    <disk type='file' device='disk'>
      <driver name='qemu' type='raw'/>
      <source file='/var/lib/libvirt/images/kvm.img'/>
      <target dev='vda' bus='virtio'/>
      <alias name='virtio-disk0'/>
      <address type='virtio-mmio'/>
    </disk>
    <controller type='ide' index='0'>
      <alias name='ide0'/>
    </controller>
    <interface type='network'>
      <mac address='52:54:00:d2:d8:75'/>
      <source network='bridged'/>
      <target dev='vnet1'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='virtio-mmio'/>
    </interface>
    <serial type='tcp'>
      <source mode='bind' host='0.0.0.0' service='4555'/>
      <protocol type='telnet'/>
      <target port='0'/>
      <alias name='serial0'/>
    </serial>
    <console type='tcp'>
      <source mode='bind' host='0.0.0.0' service='4555'/>
      <protocol type='telnet'/>
      <target type='serial' port='0'/>
      <alias name='serial0'/>
    </console>
    <memballoon model='virtio'>
      <alias name='balloon0'/>
      <address type='virtio-mmio'/>
    </memballoon>
  </devices>
  <seclabel type='none'/>
</domain>
```