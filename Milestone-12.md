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
