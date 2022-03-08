### Components
* TO view all openstack projects on your server run the following:
  * `microstack.openstack server list --all-projects`
* Openstack has a SQL database within it. To access it first get the password with this command:
  * `sudo snap get microstack config.credentials.mysql-root-password`
* Then connect with this: 
  * `sudo microstack.mysql -u root -p`
  * `show databases;`
* To list all message queues run this command:
  * `sudo microstack.rabbitmqctl list_queues`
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
* 