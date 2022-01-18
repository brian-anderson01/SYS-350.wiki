## Console redirection
* Start off at the super micro web interface at https://super-ipmi2.cyber.local
* At the top hover over remote control and choose console redirection, then launch console
  * Once the file downloads, run it and allow the connection
  * You should now be at a screen reading "boot partition not found"
  * At the top choose virtual media, then virtual storage
  * Set the drive type as ISO and put in the path, either the network path or a local one
  * Click plug in and then OK
  * Finally, reboot the server, under power control
## Installing ESXi
* Once the server starts to boot click F11 to enter the boot menu
  * Choose the UEFUI Virtual CDROM as the boot device and wait for the ESXi installer to load
  * Once the install loads click enter then F11
  * Choose the drive you want to install ESXi on, choose language, then set the root password
  * Finally, confirm the installation by clicking F11
  * Once the installation finishes, unplug the virtual disk and click enter to reboot
* After rebooting, ESXi should boot up and get a DHCP address
  * Now we want to set a static IP address for our ESXi server
  * To do this, click F2 from the remote management window
  * Log in and choose configure management network, then IPv4 Configuration
  * Choose to set a static address and set the addresses accordingly
  * Next, set the DNS server, hostname, and DNS suffixes
  * Finally, save the changes and restart the network
## Configuring and creating datastores
* Now that ESXi is working, login at https://super2.cyber.local/
* Choose storage from the left and there should be 1 datastore already present
  * right-click on the existing datastore and rename it to `datastore1-super2`
* On the same screen click "new datastore" at the top
  * Choose "Create a new VMFS datastore"
  * Choose the available disk and name it datastore2-super2
  * Use the full disk and VMFS 6
  * After all of that is done, click Finish to create the datastore
* Browse the datastore by clicking on it and choosing Datastore browser at the top
  * Make sure datastore2 is selected and click "create directory" at the top, name it isos
  * To upload ISOs to the directory choose the folder and then click Upload in the top left and select the files
## Creating and configuring a virtual network
* From the ESXi management site, choose networking on the left
  * Choose virtual switches at the top, then add a standard virtual switch
  * Name the switch "350-Internal" and remove the uplink, then click Add
  * At the top, choose port groups and add a new port group
  * Name the port group "350-Internal" and set the virtual switch to the one that was just made
## Creating and configuring mgmt VM
* From the ESXi management site, choose Virtual Machines from the left and then click "Create / Register VM"
  * Create new VM and enter a name and OS
  * Set the compatibility and OS information
  * Choose a datastore to put the VM
  * Set up the resources for the mgmt VM
  * 5 gigs of ram, 2 cpu and 30gigs of storage
  * for the initial install put the VM on "VM Network"
  * Set the CD as a datastore ISO and choose the Xubuntu ISO
  * Boot up the VM and open the console, install Xubuntu minimal
## Creating and configuring the pfSense VM
* Create a new VM and set the compatibility to ESXi6.5
  * Set the OS as FreeBSD
  * Give the vm 1 cpu, 2GB of RAM, thin provisioned disk
  * 2 network adapters, one on VM Network and one on 350-Internal
  * For the CD drive choose the pfSense ISO from the datastore
* Power on the pfSense VM and install pfSense
  * Once the installation finishes, power off the VM and disconnect the CD by switching to Host Device
  * Create a snapshot of the VM named base by right-clicking on the VM, choosing snapshot, and take a snapshot
  * Name the snapshot base and then choose "take snapshot"
  * Power the VM back on and set up the interfaces similar to the screenshot below\
![](https://i.imgur.com/vX0fJHC.png)
* Finally, set a static IP on the mgmt1 VM and acess the pfsense admin login
  * Go through the wizard and set the DNS server, hostname, domain, admin password and uncheck block RFC1918 Private networks.
* The mgmt VM should now have access to the internet and the SYS350-internal network
## Reflection
In the first lab, milestone 1 I accessed my supermicro through view portal and started by installing ESXi on it using virtual storage. Once installed, I set up a static IP address and configured DNS settings. After this, I was able to access the ESXi management directly through a web browser. Once here, I set up a management VM as well as a pfSense firewall. Getting everything working was relatively easy and without issue for this milestone. One of the only issues was getting connected to view portal, which fixed itself after a little bit. The installation of ESXi and the VM setup was relatively easy and familiar. 