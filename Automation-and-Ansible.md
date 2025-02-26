### IMPORTANT!
I HATE ANSIBLE! Docker is so so so much better and I never want to touch this tool again. Not a single command in this lab worked correctly! (expert review)

### New Tools Used
* Ansible :(
* Chocolatey
* Installing OpenSSH
* Webmin

### Networking on Ubuntu
* sudo useradd -s nick.lubelczyk
* sudo passwd nick.lubelczyk
* sudo usermod -aG sudo nick.lubelczyk
* sudo useradd -s deployer
* sudo passwd deployer
* sudo usermod -aG sudo deployer
* sudo hostnamectl set-hostname controller-nick
* sudo vi /etc/netplan/00-installer-config.yaml - use the network template in previous journal
* sudo netplan apply

### Networking on Rocky
* sudo useradd deployer
* sudo passwd deployer
* sudo usermod -aG wheel deployer
* nmtui - use gui to set network settings and hostnames

### Ansible Preparation
* Create "/etc/sudoers.d/sys265" with the contents "deployer ALL=(ALL) NOPASSWD:ALL" on all systems

On controller:

* ssh-keygen -t rsa -b 4096
* eval $(ssh-agent)
* ssh-add -t 14400
* ssh-copy-id deployer@ansible1
* ssh-copy-id deployer@ansible2

### To set powershell to be the default shell for SSH
* Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
* New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
### Install OpenSSH
*  install-sshd.ps1 from the github release to install OpenSSH

### Playbooks
webmin
![image](https://github.com/user-attachments/assets/592a5a7c-6fa5-4872-9ffc-9b6884fee675)
apache
![image](https://github.com/user-attachments/assets/4979661c-3bea-4ac7-aaee-9db7109927da)
windows_software
![image](https://github.com/user-attachments/assets/9b66a54c-5167-4a26-aa1e-8c5f6f51af40)


### How to enable OpenSSH
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Start-Service sshd
* Set-Service -Name sshd -StartupType 'Automatic' -- 

### Troubleshooting
* On deliverable 4, I received a total of I think 5 different errors when trying to do passwordless SSH. I hate Ubuntu, and I'm pretty sure it hates me. On all of my Ubuntu machines I can never get my sudo users to work correctly and their permissions get all screwed up, so I just ran the rest of the lab in root and manually went into the deployer directory. I got multiple Permission denied responses from multiple different commands, the Ubuntu machine saying that directories either didn't exist or it didn't have the permission to read, and I can't even tell you what fixed it because I just kept resetting my boxes over and over again, I first tried to troubleshoot it but nothing worked, and then randomly one time I did the setup like normal and for some reason this time it decided to work, not the 4 other times. So, in my IT technician opinion, it was just mad at me.
* For some reason when ever I tried to run a playbook in ansible or ping machines, it would try to use the root account to SSH in instead of the deployer account that I had set up. No one else in my class had this problem, but I was able to remedy this by adding the 2 lines "[all:vars]" then "ansible_user=deployer" at the beginning of the inventory file, which basically tells ansible to use the deployer as the SSH user for every machine. However, once I got to the windows machines I had to change it by putting the "ansible_user=deployer" under only the linux machine groups.
* When trying to install the webmin playbook using ansible galaxy, it would give me the response "missing sudo password". I was able to quickly fix it by adding the flag "--ask-become-pass", which fixed the install.
* When it can to trying to SSH into management from linux, the OpenSSH install that was provided in the lab didn't work, so instead I installed it from a github https://github.com/PowerShell/Win32-OpenSSH/releases.
* When trying to SSH into workstation from linux, it wouldn't be able to connect to SSH on port 22 or even ping the machine. I fixed this by enabling all the ICMP rules in the firewall.
* The chocolatey auto install from ansible did not work, so instead I followed this guide https://chocolatey.org/install to install it on both windows machines.