# MGMT1-GRP3
## Initial Configuration
### Networking
Remember to change the network interface in vCenter!

Unfortunately, we ran into some issue using sconfig to configure networking so instead, follow the [Windows 10 Networking Configuration](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/Win10#networking) using the IP address ```172.16.1.14``` instead.
### Hostname/Domain Join
After changing the network settings, open powershell by right-clicking the start icon and selecting it. We will use sconfig to quickly change the server's hostname:
1. Select "2" to configure the hostname
2. Enter the preferred hostname: ```MGMT1-GRP3```
3. Do not restart the server yet!
4. Select "1" to join the server to a Domain/Workstation
5. Enter "D" to join a domain
6. Enter the domain name: ```GRP3.local```
7. Use the domain admin credentials to join the computer to the domain
8. Select "No" if asked to change the server's hostname 
9. Restart the server.

## Managing DC1 and DC2
For a more streamlined management process, we will add DC1-GRP3 and DC2-GRP3 to the list of managed servers on MGMT1-GRP3. On MGMT1-GRP3:
1. Search for and open Server Manager (if not already open)
2. In the top-right, select Manage > Add Servers
3. Add both Domain Controllers by hostname ```DC-GRP3``` and ```DC2-GRP3```

## Creating A Linux Domain Admin
1. Create a new security group on the domain by selecting the AD Server and navigating to "Active Directory Users and Computers"
2. Under Users, right-click and select "New Group"
3. Name the group linux-admins

Then, on the Linux machine:
1. Edit /etc/sudoers by entering the command ```visudo``` as root.
2. Add the following line to the end of the file:

```bash
%GRP3.local\\linux-admins ALL=(ALL) ALL
```
Any users added to the linux-admins group should now be able to elevate to root.