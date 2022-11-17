## Initial Config
First, create a new, named admin user by completing the following:
1. ```adduser grp3``` - Creates the new user
2. Enter the password when prompted.
3. Either fill out the requested personal information, or leave blank.
4. ```usermod -aG sudo grp3``` - Gives the user root privileges.

Also, change the hostname using:
```bash
hostnamectl hostname DHCP1-GRP3
```
### Networking
The ubuntu images provided use netplan for networking. To configure networking on DHCP1, use the sample provided [here](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/samples/netplan_config).
  * Note: Change the IP address to ```172.16.1.10``` and remember to use ```netplan apply``` to finalize configuration.


