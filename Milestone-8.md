### Components
* TO view all openstack projects on your server run the following:
  * `sudo microstack.openstack server list --all-projects`
* Openstack has a SQL database within it. To access it first get the password with this command:
  * `sudo snap get microstack config.credentials.mysql-root-password`
* Then connect with this: 
  * `sudo microstack.mysql -u root -p`
  * `show databases;`
* To list all message queues run this command:
  * `sudo microstack.rabbitmqctl list_queues`
![](https://i.imgur.com/xP5PWPG.png)
* Log into the openstack web portal and click admin in the top right
* Click OpenStack RC File to download the file. This will be used later on.
* Now we can do the initial setup
  * `sudo snap install openstackclients`
  * `source ~/Downloads/admin-openrc.sh`
### Services
* Show all openstack services with this command:
  * `openstack --insecure catalog list`
* Get all openstack users by running this:
  * `openstack --insecure user list`
* See all images with this command:
  * `openstack --insecure image list`
* View all networks:
  * `openstack --insecure network list`
* View all hypervisors:
  * `openstack --insecure hypervisor list`
* View all volumes:
  * `openstack --insecure volume list`
### Dashboard
* To get to the web dashboard, navigate to `https://10.20.20.1` and login
* To see all running instances go to Project -> Compute -> Instances
* If you click admin on the left, you can see a bunch of information about volumes, networks, compute resources and more
* If you click identity on the left, you can view users, groups, roles and more
### Templates
* First, download an ubuntu image onto your server from [here](https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64-disk-kvm.img?_ga=2.233735388.372663867.1646753104-1625365670.1646151181)
* Run the follwoing command to create a template, replace the values and path with your desired parameters
  * `openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --public 20.04`
  * Now we can see the image in out list of images by running this:
    * `openstack --insecure image list`
  * Your ubuntu template should show up with the name you set
* This can also be done through the web ui by going to  Admin -> Compute -> Images and clicking the Create Image button on the right
  * Once you click create image, fill out the fields and then click create image
* Now we can create a new flavor to use when making vms. A flavor is essentially a compute resource template
  * `openstack --insecure flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`
  * View your flavors by running: `openstack --insecure flavor list`
* This can also be done in the dashboard by going to Admin -> Compute -> Flavors and click the Create Flavor button on the right
  * Fill out the fields with the specs you would like and then click Create Flavor
### Identities
* To start off create a new domain by running:
  * `openstack --insecure domain create --description "My domain" mydomain`
  * View all domains:
  * `openstack --insecure domain list`
* Now we can create an admin user in the new domain and add them to the admin group
  * `openstack --insecure user create --domain mydomain --password admin admin`
  * `openstack --insecure role add --domain mydomain --user-domain mydomain --user admin admin`
* To enable multidomain support in the openstack dashboard run the following:
  * `sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF`
    * `OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True`
    * `EOF`
  * sudo snap restart microstack.horizon-uwsgi
* Now after signing out, there should be a domain field on the login page
* We can now sign into mydomain with the admin account
* No projects have yet been created on the domain so ignore any errors that show up
* Create a member role:
  * `openstack --insecure role create _member_`
* View all roles:
  * `openstack --insecure role list`
* This can also be done through the dashboard by going to Identity -> Roles and clicking the Create Role button on the right
  * Then input a name and click submit
* Create a new project:
  * `openstack --insecure project create --domain mydomain myproject`
* List all projects
  * `openstack --insecure project list --domain mydomain`
* Projects can also be created in the dashboard by going to Identity -> Projects and clicking the Create Project button on the right
  * Input the project name and description, then click create project
* Create a user:
  * `openstack --insecure user create --domain mydomain --password mypassword myuser`
* List all users in domain:
  * `openstack --insecure user list --domain mydomain`
* Create a group:
  * `openstack --insecure group create --domain mydomain mygroup`
* List all groups in domain
  * `openstack --insecure group list --domain mydomain`
* Users can also be managed through the dash board by going to Identity -> Users and clicking the Create User button on the right
  * Input the username, password and password again for the user, then click Create user
* Groups can also be managed from here by going to Identity -> Groups and clicking the Create Group button on the right
  * Input a name for the group and click Create Group
* To add a user to a group run the following:
  * ` openstack --insecure group add user --group-domain mydomain --user-domain mydomain mygroup myuser`
  * This will add the user myuser to the group mygroup
* Assign a role to a group
  * `openstack --insecure role add --project myproject --project-domain mydomain --group mygroup member`
  * This will assign the member role to the mygroup group
* Group membership can also be managed in the dashboard by going to  Identity -> Groups. Then, under the Actions column beside mygroup, click the Manage Members button
  * Next, click Add Users and select a user from the list, then click Add users at the top
* To manage project users go to Identity -> Projects. Then, under the Actions column beside myproject, click the Manage Members button
  * Select the Project Groups tab and click the + button next to mygroup
  * Deselect member and select member from the drop-down menu beside mygroup and press the Save button
* To finish setting up the user account do the following:
  * `openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain member`
  * `openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain admin`
  * Logout of the openstack dashboard and log back in. You should no be able to see the Project tab on the left
  * Now, download the RC file by clicking admin in the top left and selecting OpenStack RC File
  * Rename the file `mv ~/Downloads/myproject-openrc.sh ~/Downloads/admin-openrc.sh`
  * Open a new terminal window and run `source ~/Downloads/admin-openrc.sh` When it asks for a password input admin
  * The admin user in mydomain can now run commands against openstack cloud
### Tenants
* Sign out of the admin account and login as myuser with the password mypassword
* In the top right, click myuser and click openstack rc file and save it
* `source ~/Downloads/myproject-openrc.sh`
* myuser will now be able to interact with openstack through the cli
* If you go to images in the dashboard, note that any images that were set to public are not shown in the list. This is becauase private images can only be accessed by admins
* Create a keypair:
  * `openstack --insecure keypair create --private-key ~/Downloads/mykeypair.pem --type ssh mykeypair`
* List all keypairs:
  * `openstack --insecure keypair list`
* This can also be done in the dashboard by going to Project -> Compute -> Key Pairs and clicking the Create Key Pair button on the right
  * Name the key pair and choose SSH key for the type
  * Once you click create key pair it will download the key and show up in the list
### Networking
* To start off log into the web dashboard as myuser and then make sure the terminal is logged in as my user by running `source ~/Downloads/myproject-openrc.sh`
* To display network topology, navigate to Project -> Network -> Network Topology
* Create a new network and list all networks:
  * `openstack --insecure network create mynetwork`
  * `openstack --insecure network list`
* Create a new subnet and list all subnets:
  * `openstack --insecure subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet`
  * `openstack --insecure subnet list`
* Networks can also be managed through the dashboard:
  * Navigate to Project -> Network -> Networks and click the Create Network button on the right
    * Name the network `mynetwork` then choose Subnet at the top
    * Name the subnet `mysubnet` and then input the network address `192.168.0.0/24`
    * Now, choose subnet details
    * For allocation pools input `192.168.0.101,192.168.0.200`
    * Set DNS Name Servers to `8.8.8.8`
  * Finally, click create
* Create a new router and list all routers:
  * `openstack --insecure router create myrouter`
  * `openstack --insecure router list`
* Now set the external network as a gateway for the router:
  * `openstack --insecure router set --external-gateway external myrouter`
* Attach the router to mysubnet:
  * `openstack --insecure router add subnet myrouter mysubnet`
* Routers can also be managed from the dashboard
  * Navigate to Project -> Network -> Routers and click the Create Router button on the right
  * Name the router and set the external network to external, then click create router
  * Click on its name, navigate to the Interfaces tab and click the Add Interface button on the right
  * Attach it to mysubnet and click submit
* Create a floating IP and list all floating IPs
  * `openstack --insecure floating ip create external`
  * `openstack --insecure floating ip list`
* Floting IPs can also be managed through the dashboard:
  * Navigate to Project -> Network -> Floating IPs and click the Allocate IP to Project button on the right
  * Add a description if you want and then click Allocate IP
* Create a security group and lisdt all secuirty groups
  * `openstack --insecure security group create mysecuritygroup`
  * `openstack --insecure security group list`
* Add a rule to the security group allowing port 22 inbound from anywhere
  * `openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup`
* List all rules in a security group:
  * `openstack --insecure security group rule list mysecuritygroup`
* Manage security groups in the dashboard:
  * Navigate to Project -> Network -> Security Groups and click the Create Security Group button on the right
  * Name the security group and then click the Create Security Group button
  * The security group should automatically open after creation with some default rules already present
  * At the top, click add rule
  * For the rule choose SSH, then click add
### Instances
To launch an instance run this command:
  * `openstack --insecure server create --flavor myflavor --image 20.04 --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance`
  * This will create a new instance running the ubuntu 20.04 image, assign it to mynetwork and use mykeypair for the ssh key
* To list all instances run this command:
  * `openstack --insecure server list`
  * The output should look similar to the one below \
![](https://i.imgur.com/syYUlsj.png)
* Once the instance is ready to use the Status will change from BUILD to ACTIVE
* Instances can also be created in the dashboard by doing the following:
  * Navigate to Project -> Compute -> Instances and click Launch Instance
  * Name the instance `myinstance` and set the count to 2
  * Next, click source on the left
  * Click no for Create a new volume
  * Click the arrow pointing up next to 20.04
  * Now go to flavor and click the arrow pointing up to select a flavor
  * Finally, click Launch instance
* Your instances page should now show your new instances \
![](https://i.imgur.com/shriLVz.png)
* Now that the instance is up, we can assign it a floating IP to assign a floating IP to myinstance-1 run the following commands
  * `IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`
  * `openstack --insecure server add floating ip myinstance-1 $IP`
  * A floating IP address should now be assigned to the instance, no output is shown for these commands
* This can also be done in the dashboard by preforming the following actions:
  * Navigate to Project -> Compute -> Instances. Then, under the Actions column beside myinstance-1, select Associate Floating IP from the drop-down menu
  * Now select an available IP address from the drop-down menu and click associate
  * If no floating IPs are available click the plus button and create one, then click Allocate IP. This should automatically add it to the selection in the first pop-up. Now click Associate.
* The floating IPs should now show in the IP address column as seen below
![](https://i.imgur.com/AsDxdKN.png)
* Instances can also be added to security groups by running the following commands:
  * First the permissions need to be set on the ssh key
    * `chmod 0400 ~/Downloads/mykeypair.pem`
  * Now we can add an instance to a security group:
    * `openstack --insecure server add security group myinstance-1 mysecuritygroup`
  * You should now be able to access the instance through ssh:
    * `IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`
    * `ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP`
![](https://i.imgur.com/ETf8uTT.png)
* Security groups can also be attached to instances through the dashboard by preforming the following:
  * Navigate to Project -> Compute -> Instances. Then, under the Actions column beside myinstance-2, select Edit Security Groups from the drop-down menu
  * Under All Security Groups, click the + next to the one you would like to add then click save
  * You should now be able to ssh into both instance-1 and 2 by running the commands to connect above from a terminal
* To delete an instance run this command:
  * `openstack --insecure server delete myinstance-2`
* Instances can also be delted from the dashboard by doing the following:
  * Navigate to Project -> Compute -> Instances. Then, under the Actions column beside myinstance-1, select Delete Instance from the drop-down menu
  * When the pop-up shows, click Delete Instance
  * The instance should no longer show in the list
### Teardown
* To stop and start openstack if it isn't going to be used run the following commands:
  * `sudo snap stop microstack`
  * `sudo snap start microstack`
  * These commands may take some time and will result in Stopped or Started once they have finished running
* To stop and completely delete openstack run the following commands:
  * `sudo snap stop microstack`
  * This may take some time and should output `Stopped.` once finished
  * `sudo snap remove --purge microstack`
  * `sudo snap remove --purge openstackclients`
  * `rm -rf ~/snap/microstack/`
  * `rm -rf ~/snap/openstackclients/`
  * `sudo reboot`

