### Network information
the openstack server is installed on xubuntu in SKiff. It has been assigned a static IP of 192.168.1.242 and the gateway over there is 192.168.1.250. The box is accessible from chrome remote desktop as configured by me.
### Installing OpenStack
* Run the following commands to install and configure OpenStack
* `sudo snap install microstack --devmode --beta`
* `sudo microstack init --auto --control`
* To login the username is admin and to get the password, run this command:
* `sudo snap get microstack config.credentials.keystone-password`
* Now login at `10.20.20.1` in a browser
* Once logged in you can change the admin password by clicking admin in the top left, then settings
* In the settings click change password on the left
### Reflection
Getting Xubuntu installed had its issues. Linux didn't like either the monitor or the GPU. The screen would flash and go black. I was able to resolve it by booting in safe graphics mode. Once installed it was quite smooth sailing. The installation of openstack was quite easy and required only 3 commands and some waiting to get running. I would say it was a lot easier than an ESXi install, as it is installed on an existing Linux machine as opposed to it being its own OS. The installation only took about 3 minutes and then the initialization took no more than 10 minutes. Once it was up logging in was as easy as going to the IP address and logging in with the admin credentials. In the coming weeks we will see if actually using it is as easy as the install.