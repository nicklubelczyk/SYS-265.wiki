### Notes
Docker is pretty awesome! I like it a lot better than having virtual machines designated to do only one job, instead you can just have a docker container.

### Problems I Ran Into
* When I tried running the command "docker version" to display the docker version info, it displayed the client info but not the server and said I denied permissions. I fixed it by running the command "newgrp docker".
* When trying to install docker, the provided instructions did not work. I instead used these instructions to install the service. https://www.geeksforgeeks.org/how-to-install-and-configure-docker-in-ubuntu/

### New Commands Used
hostnamectl set-hostname "new hostname": sets the hostname for the pc

### Configuring Network on Ubuntu Using Netplan
1. sudo netplan generate: generates a netplan config file if it doesn't already exist
2. change the config file found at /etc/netplan/ with your network settings (template can be found here: https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux)
3. sudo bash -c 'echo "network: {config: disabled}" > /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg': command to stop overriding the settings
4. sudo netplan apply: apply the network settings

### How to Make a User Sudo in Ubuntu
sudo adduser "username" sudo

### Frequently Used Docker Commands
* docker run: pulls the specified docker image using a python web application, first it will try to find it locally and if not will pull it from docker hub.
* docker-compose: Allows you to pull and install a docker container based on a provided .yml file with the configurations inside.
* docker images: displays the current docker images installed on the machine
* docker ps: displays the currently running docker containers on the machine
