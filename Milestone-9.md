### Create a new domain
* Login and initialize openstack from the command line. Ensure you are able to run commands as the default admin (see milestone 8)
* Once the command line is initialized, run the following command:
  * `openstack --insecure domain create --description "yourname's domain" yourname`
* Now create a new admin account by running the following:
  * `openstack --insecure user create --domain domainname --password Password name-adm`
  * `openstack --insecure role add --domain domainname --user-domain domainname --user name-adm admin`
* Now enable multi-domain support so that the login domain can be specified when logging into the web portal
  * `sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF`
    * `OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True`
    * `EOF`
  * `sudo snap restart microstack.horizon-uwsgi`
### Create new resources in the new domain
* First, go to Identity -> Projects -> Create Project
  * Name the new project and then Project Members at the top of the pop-up
  * Click the + next to youname-adm, then click create project
* Now we need to add the name-adm user as an admin in the new project
  * Run the following command from the command line to accomlish this:
  * `openstack --insecure role add --user name-adm --project projectname admin`
  * To check the user is an admin in the new project, naviagte to Identity -> Users -> user-adm
    * The user should have member and admin role in the SYS350 project
* Now we can create a new keypair for the project
  * Logged into the web portal as user-adm, navigate to Project -> Compute -> Key Pairs
  * Now click Create Key Pair, name it and set the type as SSH, then click create
### Setup Networking
* Create a new network by doing the following
  * Navigate to Project -> Network -> Networks
  * Now click Create Network
  * Name the network, then click subnet
  * Name the new subnet and set the network address as `172.16.99.0/24`
  * Leave gateway address blank for now and leave DHCP enabled
  * Input a public DNS server or two so that DNS works
  * Finally, click Create
* Now create a new router to connect the new network to the external network
  * Navigate to Project -> Network -> Routers and click Create Router on the right
  * Name the router, then set the External Network as `external`
  * Now click Create Router
  * After the router has been created, click on the router name in the list
  * Now click interfaces, then Add Interface
  * For subnet, choose the subnet you created earlier then click submit
* Now we need to create a security group to allow traffic in and out
  * Navigate to Project -> Network -> Security Groups and click the Create Security Group button on the right
  * Name the security group and then click the Create Security Group button
  * At the top click Add Rule
  * Click the dropdown for Rule and choose SSH, then click Add in the bottom right to create the rule
  * Add another rule, but this time select RDP instead of SSH from the dropdown
  * Finally, add one last rule, but select All ICMP from the Rule dropdown
### Create instances
* Navigate to Project -> Compute -> Instances and click Launch Instance
  * Name the new instance, then click source
  * Choose No under Create New Volume, then click the Arrow next to cirros
  * Click Flavor and then click the arrow next to m1.tiny
  * Finally, click Launch Instance
* Once the instance is created, click the down arrow next to Create Snapshot and choose Associate Floating IP
  * Click the + under IP Address
    * Make sure the Pool is set to external, then click Allocate IP
    * Finally, make sure the port is correct then click Associate
* Now we can SSH into the instance by running `ssh cirros@x.x.x.x -i sys350.pem`
* To create a new image to make instances from navigate to Project -> Compute -> Images
  * Click Create Image on the right
  * Name the image and then browse for the file and select it
  * Set the format to whatever the file type the image is and click Create Image
* Now create a new instance similar to above, except choosing the newly created image this time
### Reflection
In this lab I learned quite a bit. I already knew how to do a lot of what we did in this lab because of milestone 8. However, I got to create some actual VMs and networks not just a bunch of temporary test stuff. I learned how to get the debian image up and running as well as the cirros one. Along with that we did all of the networking, created the domain, floating IPs, routes, etc. I think OpenStack is certainly free, or at least compared to VMware equivalent software. I do think that OpenStack is simpler and not quite as in-depth and nitty gritty as VMware products, but that's expected when you are paying for the software. For many small businesses or personal use, this simplicity could be a good thing.