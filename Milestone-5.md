### Access SMB file share on Xubuntu
* To get smb working I first had to install the following `sudo apt-get install gvfs-backends`
* Now from the file explorer put the following in the top bar: `smb://192.168.3.10`
* When prompted, login with your credentials
* Create a new folder, and you will now be able to add and remove files
### Add an NSF share to vCenter
* Go to the vCenter web page and right click on the datacenter in the list
* Choose storage from the list -> new datastore
* Choose NSF and click next
* Choose NFS 3 from the options and click next
* Input the name of the datastore, the path, and the IP address of the file server then click next
* Choose a host from the list and click next, then click finish
* The NFS share should be in the storage list now
### Deploy OVA template to the NFS
* Right click on the datacenter and choose deploy OVF template
* Choose the OVA you downloaded or specify the location on the network
* Name the VM and choose the datacenter
* Next, choose the compute resource and click next
* Click next after the checks, then choose the synology from the list of storage options and make sure to thin provision the VM
* Set the network then click next and finish
* Now wait a while for the OVA to deploy
### Users and roles in vCenter
* Create a new folder in vCenter names rbac
  * Create folders for 3 users and a shred-vms folder within the rbac folder
* Now create 3 AD users for the user folders you just created
* Create 2 AD Groups, named `sys350-power-user` and `sys350-restricted-user`
* Add two users to restricted and one to power user
* If you attempt to login to vcenter as any of these users it will error and say you dont have access
* To grant access do the following:
  * Click one of the folders you made ealier and choose the permissions tab
  * Click add near the top
  * Choose the AD domain in the domain dropdown, then search for the power user group
  * Then choose Virtual machine power user for the role
  * Check the propagate to children box
  * Now right click on a vm and move it to the folder
  * The user should have access to the VM when they log into vCenter
* Now make the power user role on the shared vms folder and make a new one for the restricted users with the Virtual machine console user role
* 

   
