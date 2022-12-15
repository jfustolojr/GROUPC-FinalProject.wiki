## Test 1: Redundant AD
### It is still possible to login to WKS1 while DC1 is shutdown
![1](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/DC1_Down_Login.png)

### It is still possible to login to WKS1 while DC2 is shutdown 
![2](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/DC2_Down_Login.png)

## Test 2: Redundant DHCP
### WKS1 can still obtain an IP when DHCP1 is shutdown
![3](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/DHCP1-Down.PNG)

### WKS2 can still obtain an IP when DHCP1 is shutdown
![4](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/DHCP2-Down.PNG)

## Test 3: Ansible on MGMT2
### Ansible running on MGMT2 is able to ping each endpoint.
![5](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/AnsibleController.PNG)

### Ansible can install vim on UTIL
![6](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/UTIL-APP.png)

## Test 4: Domain Overview
### Endpoints appear in the "Computers" OU
![7](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/AD%20Computers.png)

### Servers appear in the "Domain Controllers" OU
![8](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/AD_DCs.png)

## Test 5: Linux-Admin OU Able to Sudo
### User in the linux-admin OU is able to SSH to the linux box and elevate to root using sudo -i
![9](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/Linux-Admins%20OU.png)
![10](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/DA%20Root%20Elevation.png)

## Test 6: Profiles Moved to DFS Share
### Group Policy mounting DFS based on network location
![16](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/GP%20Mount%20DFS.png)

### Group Policy to move user profiles to mounted DFS share
![17](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/GP%20Enable%20Roaming.png)

### File created on the desktop is stored on the mounted DFS share
![18](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/DFS%20File%20Syncing.png)

### User profile is stored on the mounted DFS share
![19](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/DA%20Roaming%20Profile.png)

## Test 7: Ansible Install
### Ansible can install a package on Ubuntu-based machines with ```apt```
![20](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/ANSIBLE-APT.png)

### Ansible can install a package on CentOS-based machines with ```yum```
![21](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/ANSIBLE-YUM.png)

## Test 8: Ansible User Creation
### Ansible successfully creates a new user on ubuntu machines
![22](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/ANSIBLE-LINUX-USER.png)

### New user appears in ```/etc/passwd```
![23](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/RVTM%20Images/LINUX-USER-CAT.png)