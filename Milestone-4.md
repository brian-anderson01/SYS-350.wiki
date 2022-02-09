### Scrips
* All of the scripts written for milestone 4 can be found [here](https://github.com/brian-anderson01/SYS-350/tree/main/milestone4)
* milestone4.py is the final script with full functionality
* The others in there also work, but perform only one task and were mainly used for testing before joining everything together into one script



### Installing VMware Tools on pfsense
* Go to the pfsense web interface and log in
* Hover over System and choose package manager
* Click Available packages near the top
* Search for "vmware" and Open-VM-Tools should show up
* Click install on the right and wait for it to finish
* Finally, reboot the VM and VMware tools should be installed


### Useful links
* VM summary query options
  * https://vdc-repo.vmware.com/vmwb-repository/dcr-public/1ef6c336-7bef-477d-b9bb-caa1767d7e30/82521f49-9d9a-42b7-b19b-9e6cd9b30db1/vim.vm.Summary.ConfigSummary.html
* Mega lists of all the vSphere API options
  * https://vdc-repo.vmware.com/vmwb-repository/dcr-public/1ef6c336-7bef-477d-b9bb-caa1767d7e30/82521f49-9d9a-42b7-b19b-9e6cd9b30db1/index-properties.html
* pyvmomi github
  * https://github.com/vmware/pyvmomi/
* pyvmomi community samples
  * https://github.com/vmware/pyvmomi-community-samples/tree/master/samples
* Github directory downloader (download a directory without cloning an entire repo)
  * https://download-directory.github.io/