### Creating an Ubuntu VM with Hyper-V
* Download an Ubuntu ISO to boot from
* Open Hyper-V manager and click New -> Virtual Machine
* Name the VM and specify the storage location
* Choose generation 2 for this vm
* Set the memory to 2 gigs
* Set the network to the WAN
* Set the hard disk to 15 GB and specify the location if needed
* Now click Install an operating system from an image and choose your ISO
* Finally, click finish
* Make sure you turn off secure boot before starting the VM
### Create a linked clone (difference disk)
* Shutdown the VM you would like to make a linked clone of
* In Hyper-V manager click New -> Virtual Hard Disk
* Choose VHDX for the disk format
* Set the type to Differencing
* Name the new disk
* Set the location of your new virtual disk
* Finally, choose the parent disk, which should be the disk of the VM you want to create a linked clone of
* Choose finish
### Hyper-V PowerShell commands
* List all VMs
  * `Get-VM`
* Shutdown VM
  * `Stop-VM -Name "vmname"`
* Boot up VM
  * `Start-VM -Name "vmname"`
* Change VM virtual switch
  * `Get-VM "vmname" | Get-VMNetworkAdapter | Connect-VMNetworkAdapter -SwitchName "virtualswitchname"`
* I also created a short script to create linked clones using powershell which can be found [here](https://github.com/brian-anderson01/SYS-350/blob/main/hyperv-linkedclone.ps1)
### Reflection
Overall, I'm really liking Hyper-V so far. It's quite easy to use with the GUI and doesn't really present many problems. I'd argue it's even easier to pickup than vCenter because there just isn't as much going on as far as submenus and stuff on the screen. I think that using PowerShell automate Hyper-V is significantly easier to use and setup than pyvmomi. Simple commands like shutting down, booting up, snapshots etc were so easy they could be done in one short line. Even creating the linked clone only ended up being 10 or so lines and half of that was user input. Pyvmomi would have been way longer and involved signing into vCenter and a bunch of other stuff. Overall, PowerShell was way easier and I look forward to doing more with Hyper-V.
### Useful resources
https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/try-hyper-v-powershell