### New Commands Used
hostnamectl set-hostname "new hostname": sets the hostname for the pc

### Configuring Network on Ubuntu Using Netplan
1. sudo netplan generate: generates a netplan config file if it doesn't already exist
2. change the config file found at /etc/netplan/
template:
`#network:`
  `version: 2`
  `renderer: networkd`
  `ethernets:`
    `enp0s3:`
      `dhcp4: false`
      `dhcp6: false`
      `addresses:`
      `- 192.168.1.122/24`
      `routes:`
      `- to: default`
        `via: 192.168.1.1`
      `nameservers:`
       `addresses: [8.8.8.8,8.8.4.4]`

### How to Make a User Sudo in Ubuntu
sudo adduser "username" sudo

### Frequently Used Docker Commands
* docker run: pulls the specified docker image using a python web application, first it will try to find it locally and if not will pull it from docker hub.
* docker-compose: Allows you to pull and install a docker container based on a provided .yml file with the configurations inside.
* docker images: displays the current docker images installed on the machine
* docker ps: displays the currently running docker containers on the machine
