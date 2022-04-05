### Installing Windows Server on Supermicro
* Enter supermicro HTML 5 remote control
* Press delete on virtual keyboard while the system is booting to enter the BIOS
* Set the boot device as the USB drive
* The server should now boot into the windows server installation
* Continue through and choose Windows server datacenter desktop experience
* Remove all of the old partitions that were from ESXi, choose one of the drives and start the server install
* Once the install has finished, log into the server and change the hostname
* After rebooting, enable remote management.
### Installing Hyper-V
* In server manager go to Manage -> Add Roles and Features
* From here, click next until you reach server roles
* Check the box next to Hyper-V and click Add Features on the pop-up
* Click next until you reach virtual switches
  * Check the box next to your ethernet connection and click next
* Click next until you reach Confirmation and then click Install
* Once the installation is done restart the server. There should now be a Hyper-V entry in server manager
### Configuring Hyper-V Virtual Switches
* Open Server Manager and click Hyper-V
* Right click on your server in the list and choose Hyper-V Manager
* Once in the manager, click Virtual Switch Manager
  * Click on the existing network connection and rename it to HyperV-WAN. Make sure the connection type is set to External network and there is a network connection associated with it.
  * Next, click New virtual network switch towards the top and choose Internal. Click Create virtual switch.
  * Name the switch LAN-INTERNAL and make sure the connection type is Internal network
* Now we need to make a NAT switch to do this open PowerShell and run the following commands
  * `New-VMSwitch -SwitchName “NAT” -SwitchType Internal`
  * `New-NetIPAddress -IPAddress 172.25.96.1 -PrefixLength 24 -InterfaceAlias “vEthernet (NAT)”`
  * `New-NetNAT -Name “NATNetwork” -InternalIPInterfaceAddressPrefix 172.25.96.0/24`
* Now that the networks are all setup, set the WAN address to a static address on your network. If you already did this when the server first started then you can skip this step. 
### Installing Windows Admin Center
* Open a browser on your server and open [this page](https://aka.ms/WACDownload) to download the Windows admin center MSI.
* Run the MSI to install
  * Accept the terms and click next
  * Choose required diagnostic data and click next
  * Choose I don't want to use Microsoft Update, then click next and next again
  * Leave the defaults checked and click next
  * Make sure Generate a self-signed certificate is selected and leave the port as 443, then click Install
* Now open a browser and go to https://serverip
* This should prompt you with a login, use your server user's credentials to login
* Once you login, you shouild see that the add-ons are updating and your server should be in the list
* Click on your server and it should bring you to the manager
* The Virtual machine and virtual switch add-ons will install automatically and will show under tools on the left.
### Creating a pfsense VM
* Open Hyper-V manager again and click the server on the left
* Click New on the right and choose virtual machine
  * Name the new VM and if you want to choose the location where you want to store the VM, then click next
  * Choose generation 1 or 2 depending on your OS and click next
  * Set how much memory you want to give the VM and click next
  * Choose your wan network as the firewall will need access to it, we will add the LAN after
  * Now set your virtual drive size and make any other necessary adjustments, then click next
  * Now choose the ISO you downloaded that will be used to install the OS
  * Click next and then finish
* Now right click the VM and click settings
  * Click security on the left and disable secure boot by unchecking the box
  * Next, click add hardware at the top of the list, choose Network Adapter and click Add
  * Set the virtual switch as the internal LAN, then click OK
* Boot up the VM by right clicking the VM and then choosing start
* Connect to the VM by right clicking and then clicking Connect
* Finally, install and configure pfsense. When the install finishes, open the VM settings again and remove the DVD drive or set the media as none.
### Creating a Windows 11 VM with Hyper-V
* Start by downloading the VM [from here](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)
* Choose the Hyper-V VM download and wait for it to finish
* Unzip the file and move the folder to where you would like to keep it
* Return to the Hyper-V manager and choose Import Virtual Machine from the right.
* Browse for the folder that you just unzipped then click next
* Choose if you want to register, restore or copy the VM, I chose copy, then click next
* Choose where you want to store the VM then click next
* Choose where you want to store the imported virtual drives and click next
* Finally, click finish and wait
* Once the VM has finished copying right click the VM and click settings
* Choose network and set the Virtual Switch to internal LAN
* Now click ok and boot up the VM
* Your windows 11 VM should be ready to go
### Reflection
I thought that the Hyper-V setup was actually quite easy and maybe even easier than ESXi/vSphere setup. Creating new VMs and importing VMs is quite easy as well. I'd say the VM creation was of similar complexity as vSphere. The windows deployment and Linux deployment were both relatively easy and had no issues. Certainly easier to setup than OpenStack. Overall, I'm a fan of Hyper-V and I'd use it or ESXi/vCenter for sure.