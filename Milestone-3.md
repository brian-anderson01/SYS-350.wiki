### Initial setup
* Start off by creating 3 new DNS records for nested one two and three.
* Next enable autostart for ad-350, mgmt1 vcenter and pfsense
  * To enable autostart, go to the ESXi web page and login as root
  * In the top left click manage, then choose the system tab
  * Then from the left choose autostart
  * Edit the settings and enable autostart, then click save
  * Now, twords the bottom choose a VM you want autostart on and click enable
  * Choose another, and repeat until you have all of the VMs you want to autostart enabled
  * Once enabled, there will be a value for autostart order, the lowest value VM will start first and the highest will start after all of the rest
  * To change the order, select a VM from the list and choose Start Later or Start Earlier
  * The VMs will now autostart in the specified order
### Setting up the nested VMs
* Start by downloading the ESXi template from http://192.168.3.110/ova/
* Next in vcenter, right click on your datacenter and choose deploy ovf template
  * Choose the file then click next
  * Name the VM nested1
  * Choose super2 as the compute resource
  * Use datastore2 for the storage and set it to be thinly provisioned
  * Set the network as 350-internal
  * On the customize template page, set the hostname, ip address, gateway, dns, dns domain, ntp and root password. Also, enable SSH, VMFS, and Follow Hardware Mac Address
  * Review that all of the setting are correct, then deploy the VM
  * Repeat 2 more times to deploy nested 2 and 3
* In order for the networking to work, we need to change some settings
  * From the vCenter web page, choose the view to see all of the datacenters
  * Click on super2, then configure, virtual switches  
  * click on sys-350 internal and choose edit settings
  * Click security on the left
  * Check the override box for Promiscuous mode and Forged transmits
  * Set the dropdown to accept
* Now, we need to license the 3 nested ESXi hosts, boot up all of the nested hosts and wait for them to fully turn on
  * Once on, right click on the sys-350 host near the top of the list in vcenter
  * Choose add host and input the ip or hostname of the nested host
  * Login with the root credentials
  * Now assign the host a license by choosing the super2 license from the table
  * Leave the rest default and save
  * Repeat the process for nested2 and 3
### Creating a VM template in vSphere
* Start by creating a VM of your choice with the desired settings
* Once created, shut down the vm and take a snapshot
* Now, right click on the VM and choose template -> convert to template
* Click on the 3 lines in the top left of the page
* Choose shortcuts
* Then choose VM Customization Specifications
  * Name it ubuntu 20.04 and set target guest OS as Linux
  * For computer name, choose Enter a name in the Clone/Deploy wizard and set the domain name as brian.local
  * Set the time zone and leave the script blank
  * For network choose manual and then choose NIC1, edit and choose Prompt the user for an IPv4 address
  * Finally, finish the customization
* Once that has been created, we can create a new VM with this template
  * Go back to the inventory and create a new VM
  * On the first page, choose Deploy from template
  * Select the template from the Data Center tab
  * Go through the creation as you normally would until the clone options section
  * Once on the clone tab, check the Customize the operating system box
  * Choose ubuntu from the list in the customize guest OS page
  * Set the hostname and IP address then finish
  * A new VM should appear and have ubuntu already installed with vmware tools, perl, and the deployer account. It should also have the IP address and hostname that were specified while creating the clone
* This template/cloning process can be repeated for any OS to create templates to easily deploy VMs in the future