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
