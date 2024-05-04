### DOCKER LAB 

DOCUMENT: https://docs.google.com/document/d/1KsSbI6IAIu_utik0P5wOEU5pC-wluc4t2Ceu4oluFW4/edit?usp=sharing

## **COMMANDS USED:**

To quit a file using vi = :!q
Control C

* Sudo -i: to change to root from champuser
* hostnamectl : to view hostname
* Hostnamectl set-hostname docker01-kc
* Apt-install cloud-init: install cloud
* Nano /etc/cloud/cloud.cfg: to save new hostname, go to file and next to ‘preserve hostname: false’ write “true”
* Go to netplan to configure static ip address:
* In root: sudo vi /etc/netplan/00-installer-config.yaml
* Change ip address in file: 10.0.5.12
* Change dhcp4 to ‘false’

* sudo apt install apt-transport-https ca-certificates curl software-properties-common
* curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -


***

COMMANDS: 

* sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
* sudo chmod +x /usr/local/bin/docker-compose
* docker-compose --version

