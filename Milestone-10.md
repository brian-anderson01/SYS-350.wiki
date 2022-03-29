### Install KVM
* To use Windows in openstack we need to install KVM. Run the following command to install it:
  * `sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager`
* Once installed, make sure its running and add your user to the group:
  * `sudo systemctl is-active libvirtd`
  * `sudo usermod -a -G libvirt username`
* Log out and log back in to apply the group membership
* Now upon opening virtual machine manager you should see KVM
### Get windows 10 image setup
* Download a windows 10 image and the driver image from [here](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso)
* Next open virtual machine manager and choose File -> New VM
  * Choose ISO then click next
  * Browse for your iso by clicking browse, then browse local. Choose your windows server 2019 iso
  * Near the bottom, uncheck Automatically detect media and search for windows server 2019 and select it, the click next
  * If you get a warning about permissions, click yes
  * Set memory to 4096 and CPUs to 2 then click next
  * Next, click select or create custom storage and click manage
  * Click the little + next to volumes
  * Set the format as raw and name the image, then set the capacity to 15GB. Click finish
  * The click choose volume with the raw image selected
  * Finally, click next
  * Check the box to customize config before install and click finish
  * In the customization click SATA Disk 1, the source path should be the raw img. Set the Disk bus to Virtio
  * Now click add harware at the bottom and choose storage. Make the size 10gb and the bus tpye as SCSI, then click finish
  * Choose the NIC and set the model to virtio
  * Click add hardware again, choose storage, select `select or create custom storage` and click manage, then choose browse local and choose the driver iso then click finish
  * Set the boot options to boot to the windows server disk
  * Finally, click apply in the bottom right, then Begin installation at the top left.

  