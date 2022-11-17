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

## DHCP Install/Configuration
Install the DHCP service using:
```bash
sudo apt install isc-dhcp-server -y
```
Then we can begin configuring DHCP by editing the dhcpd config file located at ```/etc/dhcp/dhcpd.conf```
1. Change the ```option domain-name``` value to ```grp3.local```
2. Change the ```option domain-name-servers` value to ```DC1-GRP3.grp3.local, DC2-GRP3.grp3.local```
3. Add the following to the bottom of the file:
    ```bash
    authoritative;

    subnet 172.16.1.0 netmask 255.255.255.0 {
      range 172.16.1.100 172.16.1.150;
      option routers 172.16.1.2;
      option domain-name-servers 172.16.1.12, 172.16.1.13;
      option domain-name "grp3.local"
    }
    ```
4. Restart the DHCP service with ```systemctl restart isc-dhcp-server```
5. Check the status of the DHCP service with ```systemctl status isc-dhcp-server```