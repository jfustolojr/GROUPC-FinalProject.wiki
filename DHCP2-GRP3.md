## Initial Config
First, create a new, named admin user by completing the following:
1. ```adduser grp3``` - Creates the new user
2. Enter the password when prompted.
3. Either fill out the requested personal information, or leave blank.
4. ```usermod -aG sudo grp3``` - Gives the user root privileges.

Also, change the hostname using:
```bash
hostnamectl hostname DHCP2-GRP3
```
### Networking
The ubuntu images provided use netplan for networking. To configure networking on DHCP1, use the sample provided [here](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/samples/netplan_config).
  * Note: Change the IP address to ```172.16.1.11``` and remember to use ```netplan apply``` to finalize configuration.

## DHCP Install/Configuration
Install the DHCP service using:
```bash
sudo apt install isc-dhcp-server -y
```
Then we can begin configuring DHCP by editing the dhcpd config file located at ```/etc/dhcp/dhcpd.conf```
1. Copy or use [this file](https://github.com/jfustolojr/GROUPC-FinalProject/blob/main/samples/DHCP2) as a guide.
2. Configure DHCP1 if you haven't already (or comment out the failover configuration for now); both servers need to be active in a failover otherwise isc-dhcp-server will not start.
2. Restart the DHCP service with ```systemctl restart isc-dhcp-server```
3. Check the status of the DHCP service with ```systemctl status isc-dhcp-server```
    * If the status shows a failure, use ```journalctl -u isc-dhcp-server``` to read the logs and debug.