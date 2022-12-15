Welcome to the GROUPC-FinalProject wiki!
***
## RVTM
| Requirement | Description | Test |
| --- | --- | --- |
| 1 | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | [Test 1](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-1-redundant-ad) |
| 2 | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. | [Test 2](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-2-redundant-dhcp) |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | [Test 3](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-3-ansible-on-mgmt2) |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | [Test 3](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-3-ansible-on-mgmt2) |
| 5 | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems. | [Test 4](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-4-domain-overview) | 
| 6 | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [Test 5](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-5-linux-admin-ou-able-to-sudo) |
| 7 | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) |
| 8 | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. |
| 9 | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. |
| 10 | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [Test 6](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-6-profiles-moved-to-dfs-share) |
| 11 | Use Ansible to install an apt-package. | [Test 7](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-7-ansible-install) |
| 12 | Use Ansible to install a yum package. | [Test 7](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-7-ansible-install) |
| 13 | Use Ansible to add a new Linux local user can be an SSH user or one with a password. | [Test 8](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/RVTM-Tests#test-8-ansible-user-creation) |
| 14 | Use Ansible to add a new Windows domain user. |
## Division of Labor
### Milestone 1
| Group Member | Tasks Completed |
| -- | -- |
| Joe | FW/Routing \| MGMT1 Configuration \| RVTM/Network Diagram |
| Jibreel | Primary AD Server \| Device Networking |
| Nico | Backup AD Server \| Windows Workstations Domain Join |

### Milestone 2
| Group Member | Tasks Completed |
| -- | -- |
| Joe | Both devices in Redundant DHCP \| linux-admins OU to sudo \| RVTM/Network Diagram  |
| Jibreel | MGMT02 \| Util Domain Join |
| Nico | Ansible Configuration |

### Milestone 3
| Group Member | Tasks Completed |
| -- | -- |
| Joe | DFS w/ Roaming Profiles \| RVTM/Network Diagram |
| Jibreel | Docker Config and Deployment \| Group Policies |
| Nico | Ansible Config and Deployment |

## Network Diagram
![See "Milestone 3 Network Diagram in files](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/Milestone%203%20Network%20Diagram.png)

## Important Information

### Usernames and Passwords for Computer Accounts

Domain Admin: User=DA-GRP3 Pass=DomainAdmin321!

Ansible: User=deployer Pass=deployer

DC1/2-GRP3: User=Administrator Pass=Admin321!

MGMT1-GRP3: User=Administrator Pass=Admin321!

FW-GRP3: User=admin Pass=D3ploy3r

UTIL-GRP3: User=grp3 Pass=Admin321!

DHCP1/2-GRP3: User=grp3 Pass=Admin321!

MGMT2-GRP3: User=grp3 Pass=Admin321!

Docker: User=grp3 Pass=Admin321!

Win1 and Win2: User=Administrator Pass=Admin321!