## Initial Config
First, create a new, named admin user by completing the following:
1. ```adduser grp3``` - Creates the new user
2. Enter the password when prompted.
3. Either fill out the requested personal information, or leave blank.
4. ```usermod -aG sudo grp3``` - Gives the user root privileges.

Also, change the hostname using:
```bash
hostnamectl hostname MGMT2-GRP3
```
### Networking
The ubuntu images provided use netplan for networking. To configure networking on MGMT2, use the sample provided [here](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/samples/netplan_config).
  * Note: Change the IP address to ```172.16.1.18``` and remember to use ```netplan apply``` to finalize configuration.

## Ansible
MGMT2 will act as our Ansible controller:
1. Run ```sudo apt install ansible sshpass python3-paramiko```
2. On each machine create a sudo user named `deployer`
3. On each machine create a file in /etc/sudoers.d/sys265
4. To this file add ```deployer     ALL=(ALL)     NOPASSWD: ALL```


### RSA Keypair
1. As the deployer user on MGMT2, create an RSA keypair
2. ```ssh-keygen -t rsa -C "sys265"```
3. Enter the passphrase ```ansible```
4. Run ```eval $(ssh-agent)```
5. Run ```ssh-add -t 14400```
6. Run ```ssh-copy-id deployer@UTIL-GRP3```

## Playbooks

### Install Tree apt-package
```
---
- name: Install tree apt package
 hosts: all
 become: true
 tasks:
 - name: Install tree package
 apt:
 name: tree
 state: present
```

### Install Tree yum package
```
---
- name: Install tree yum package
 hosts: all
 become: true
 tasks:
 - name: Install tree package
 yum:
 name: tree
 state: present
```

### Add Linux local user
```
---
- name: Add new local user
 hosts: all
 become: true
 tasks:
 - name: Create new local user
 user:
 name: "{{ username }}"
 password: "{{ password }}"
 state: present
```

### Add Windows Domain User
```
---
- name: Add Windows domain user
 hosts: windows
 become: true
 tasks:
 - name: Create domain user
 win_domain_user:
 name: "{{ username }}"
 password: "{{ password }}"
 state: present
 groups: "Domain users"
```

### How to pass variables
```ansible-playbook playbook.yml -e "username=newuser password=newpassword"```