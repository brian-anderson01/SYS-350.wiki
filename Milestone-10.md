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
  * Now click add harware at the bottom and choose storage. Make the size 10gb and the bus type as SCSI, then click finish
  * Choose the NIC and set the model to virtio
  * Click add hardware again, choose storage, select `select or create custom storage` and click manage, then choose browse local and choose the driver iso then click finish
  * Set the boot options to boot to the windows server disk
  * Finally, click apply in the bottom right, then Begin installation at the top left.
* The VM should now boot up and bring you to the windows server install. 
  * Click install now and wait, then choose Windows server 2019 Standard (Desktop Experience)
  * Once you get to the install, choose `Custom: Install Windows only`
  * Now click `Load driver` in the bottom left
  * Browse to the drive with the drivers mounted on it and find the ethernet driver under `\Drivers\NetKVM\2k19\amd64\`
  * Click ok, then next to install the driver
  * Repeat this for the following drivers: `\Drivers\viostor\2k19\amd64\` and `\Drivers\vioscsi\2k19\amd64\`
  * Once all 3 drivers are installed you should see 2 drives. Click on the 15GB drive and click next to start the windows install
  * Once windows has instlled it should boot into windows server and you will need to set a password. After this log in.
  * Once logged in, open powershell and run the following commands
    * `Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`
    * `Set-ExecutionPolicy Unrestricted`
  * Next, go to setting and search for remote desktop -> choose allow remote desktop access to your computer -> Allow remote connections to this computer, click ok.
  * Open file explorer and go to my computer, find the virtio-win drive and open it. Run virtio-win-gt-x64 to install the drivers on the server.
  * Once that install finishes, run virtio-win-guest-tools from the virtio-win drive.
* Once the drivers are installed we need to install one last thing, cloudbase-init
  * Go to [this link](https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi) to download the cloudbase-init setup
  * Run the setup and leave everything default except for serial port which should be set to COM1 and check the box to run as local system.
  * Once the installation finishes, check both of the boxes and click finish
  * The VM should now shutdown and is ready to be used with OpenStack
### Import the raw image into OpenStack
* Start by copying the image from its original folder as it is only accessible to root there. Run the following commands
  * `sudo cp /var/lib/libvirt/images/win2k19raw.img /home/user/Documents`
  * `cd /home/user/Documents`
  * `sudo chown username win2k19raw.img`
* Open a browser and log into the openstack web interface
* Go to Compute -> Images -> Create image
  * Name the image Windows server 2019 or something similar to this
  * Browse for the image file and navigate to the image file that you copied earlier
  * Set format as ISO
  * Set the minimum disk to 25 GB and minimum ram to 4096 MB
  * Set the visibility as you choose and click create image then wait, this could take a while
  * Once that closes you will need to wait until the image is done queuing and is set as active
* Now we need to create an actual instance
  * Go to Compute -> Instances -> Launch Instance
  * Name the instance and click next
  * Set the boot source as Image and make the volume size 25GB
  * Click the arrow next to your windows server image to select it, then click next
  * Use m1.medium for the flavor and click next
  * Select your network and click next
  * Skip to secuurity groups and choose your security group from the list
  * Ensure your keypair is selected then click launch instance
* Now we just need to retrieve the admin password, to do this open terminal and run the following:
  * `nova --insecure get-password "server19-instance" 2>/dev/null | base64 -d | openssl rsautl -decrypt -inkey keys/sys350.pem`
  * This should output a password, use this to login as the administrator on your new server 2019 instance
### Reflection
Overall I would say that this approach to installing windows is not user friendly at all and ends up being quite time consuming. I think you would be best off creating this instance, then cloning it so that you always have a base server instance available to clone. This would negate having to do the install with KVM every time you wanted to deploy a server 2019 instance. Once it's on openstack the process is pretty easy and the same as any other OS. However, I never even got the image working so that's enough for me to likely never use openstack personally. If windows support was implemented then openstack isn't half bad, but seems like its more for personal use than enterprise.