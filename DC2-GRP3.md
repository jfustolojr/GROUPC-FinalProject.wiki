# DC2-GRP3
This box will be used as a backup ADDS server.
## Initial Configuration
The networking and initial configuration for this device can be accomplished using the same steps as the [Setup section for DC1-GRP3](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/DC1-GRP3#set-up) except using the IP address ```172.16.1.13/24```

## Domain Join
We also need to join this server to the domain. 
1. Re-open sconfig if it was closed and enter "1" to select a Domain/Workstation to join.
2. Enter "D" to join a Domain
3. Enter the Domain Name: ```GRP3.local```
4. Provide the Domain Admin's username and password when prompted.
5. Change the hostname of the server if you have not done so already.
6. Restart the server and log in as the domain admin.