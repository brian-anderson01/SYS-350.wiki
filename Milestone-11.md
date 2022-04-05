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
