Virtual machines are an excellent way to target and test the Clover Windows SDK against various configurations. All of the VM Server software we've tested works fine with the software, but not always as well with the Clover Devices. The primary consideration is USB support for communicating with the hardware across USB (the SDK's USB transport talking to the device's USB Pay Display configuration), not all VM Servers support complex USB hardware. Network connections are more universally supported, although we've seen communication problems when using VM Servers that don't occur when using direct hardware.

Setting up a virtual machine
---------------------------

VMWare Fusion for Mac
=====================
On a Macintosh, VMWare Fusion has excellent Windows Client OS and Hardware support for developing against the Clover SDK.

1.  Install [VMWare Fusion](https://www.vmware.com/products/fusion.html). (NOTE: VirtualBox will not see the device properly.)
2.  Run the driver installers.


