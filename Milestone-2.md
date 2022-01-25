### Enabling SSH on ESXi
* From the ESXi web interface, choose Manage from the left side
  * Now select Services, and find TSM and TSM-SSH in the list
  * Right-click on the status of both and choose start
  * To make sure the services stay enabled on reboot, right-click on the name of the service -> hover over Policy -> choose Start and stop with host
* SSH should now be on and enabled for the ESXi server
### Transferring ISOs to ESXi through SSH
* SSH in to the ESXi server as root
* View the names of the datastores by running `ls vmfs/volumes/`
* In this case the options are datastore 1 and 2
* Access the datastore by running `cd datastore2-super2`
* We can now directly download files to this datastore with wget, curl etc.
* If there are preexisting directories in the datastore those are accessible as well
* Download the two ISOs for the lab to the ISOs directory. Use wget to download them
### AD-350 setup
* Start by creating a new VM and name it AD350
* Boot the VM and install windows server
* Set a password for the local admin account at the end of the installation
* Once that's done login to the admin account and start the windows updates, as they take a while
* While that downloads, install VMware tools, set the time, install SSH and Sysprep the system with [this script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) (the script will also install ssh)
* Shut down the host, change the network to SYS-350 internal, and change the CDROM to host device. Take a snapshot named base
* Install ADDS and DNS on the server through PowerShell or the GUI
* Once those are installed, change the hostname to ad350-brian and reboot
* Promote the server to a domain controller and create a new forest
* After the server reboots, create a new admin user and add it to the domain admins group and the enterprise admins group
* Setup A and PTR DNS records for fw01, mgmt1 and ad350
* DNS and ad should all be working as expected now
### vCenter setup prerequisites
* Add an A record to the DNS server for the vcenter host, 10.0.17.3
* To start off, mount the VCSA ISO to the DVD drive of mgmt1 and connect it
* From the ESXi web management, choose manage on the left
  * Click system then choose time & date
  * Choose edit NTP settings
  * Click the circle to use NTP and input `pool.ntp.org` for the server
  * Save the changes
### vCenter installation
* With the VCSA ISO mounted to the mgmt box, double click the disk icon on the desktop to mount the image
* Now from the termainal naviage to `/media/username/VMware VCSA/vcsa-ui-installer/lin64/`
* Once here, run `./installer`
* The GUI installer should then pop up
* Choose install
* Stage 1:
  * click next, then check the box to accept the terms and click next again
  * for esxi host, input super2.brian.local
  * username and password are the same as the ESXi login
  * Once those are filled in click next
  * Set the name as vcenter and create a root password, then click next
  * Set the deployment size as small and leave the storage size as default
  * Choose datastore 2 and enable thin disk mode
  * Set the network to 350-internal
  * Set the FQDN as vcenter.brian.local
  * Set the static ip address of 10.0.17.3
  * Prefix length is 24 and the gateway is 10.0.17.2
  * DNS server is 10.0.17.4 then click next and finish
* Install stage 2:
  * Click continue when stage one is complete to begin stage 2
  * Click next and choose synchronize time with ntp server, then input `pool.ntp.org` leave ssh disabled
  * create a new sso domain
    * Set the domain name as vsphere.local and set a password
* Uncheck join CEIP
* Finally, click finish and let the process run
### Updating vCenter and adding the ESXi host
* Once it's finished click close and it will open the vcenter web page
  * Log in and then change the url to vcenter.brian.local:5480 this will bring you to the management interface
  * Log in again and choose time from the left, and make sure the ntp is set
  * If that is all good, choose update from the left then click check updates -> Check CDROM + URL
  * Once it loads, sort by release date and choose the newest one then click stage and install
  * Accept the terms and click next
  * Uncheck join CEIP
  * Check the box saying the vCenter has been backed up and click finish. Now just wait for the server to update
* Once the update is complete go back to vcenter on port 443 and log in
* Once in, right-click on vcenter.brian.local on the left and choose new datacenter then name it
  * With the datacenter made, right-click on it and choose add host
  * Input the IP address or hostname of the ESXi server
  * Now log into the root account
  * Click next
  * Skip licensing for now
  * Leave lockdown mode disabled
  * Choose the datacenter that was just created as the VM location
  * Finally, click finish
### Licensing vCenter and vSphere
* Now, to license ESXi and vCenter, click manage your licenses at the top
  * Click add in the top left
  * Enter the license key into the text box and click next
  * Name the license, according to which one it is
  * Click next, then finish
  * Now choose Assets from the top and check the box next to vcenter.brian.local
  * Click assign license right above it and choose the license you just added
  * vCenter should now be licensed
  * Return back to the licences tab and add the license for vsphere
  * Go back to assets again, and choose hosts from the top
  * Choose super2 from the list and assign the vSphere license to it
  * vCenter and vSphere should now be functioning and licensed
### Integrating SSO into vCenter
* Before integrating SSO into vCenter, ensure the AD server is using ntp
  * To check if the server is using ntp run the following as admin `w32tm /query /source`
  * If the server is not using NTP run the following:
  * `w32TM /config /syncfromflags:manual /manualpeerlist:pool.ntp.org`
  * `w32tm /config /update`
  * `w32tm /resync`
  * Now check again, and the server should be using NTP
* From the vCenter web interface click the 3 lines in the top left
  * Choose administration
  * Then choose Configuration under single sign on
  * With identity provider selected at the top, choose active directory domain from the left
  * Choose join AD
    * Input your domain name (brian.local)
    * login with your domain admin credentials then click join
    * Now the vCenter host needs to be rebooted from the management interface at port 5480
    * Log in to the management interface and click actions in the top left, then reboot
  * Once the server has rebooted log back into the site on port 443 and return to the sso settings
  * With identity sources selected, click Add above the table
  * Set the source type to Active Directory and input the domain name then click add
  * From the list, select the AD authentication item and choose set as default
  * On the left choose Users and Groups, then groups
  * Click on the Administrators group and click add members
  * From the dropdown, select brian.local
  * Search for Domain Admins and select it from the list, then save
* You should now be able to log in to vCenter with your domain admin account