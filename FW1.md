### *Before starting the firewall VM, ensure that there are two network interfaces installed in vCenter and are set to different networks (the WAN and LAN).*
# pfSense Firewall
## Initial Configuration
Before performing any networking, routing, or implementing firewall rules, these changes need to be made in the pfSense terminal:
1. Select 1 to assign interfaces, and ensure that each network in vCenter is bound to the correct network adapter (i.e. if vCenter says the WAN network is on network adapter 1, make sure pfSense's WAN address is also set to adapter 1).
## Networking
The following steps will configure networking settings on both the WAN and LAN network adapters:
1. Select 2 to set the WAN interface IP address
    * Select 1 to set the WAN interface
    * Enter "n" to configure a static IP address
    * Set the IP to the provided WAN IP assignment: ```10.0.17.50```
    * Set the subnet bit count based on the subnet mask: ```24```
    * Enter the WAN default gateway: ```10.0.17.2```
    * Enter "n" to disable DHCPv6
    * Hit enter (none) to disable IPv6 networking
    * Enter "n" to keep the Web Interface as HTTPS
2. Select 2 again to set the LAN interface IP address
    * Select 2 to set the LAN interface
    * Set the IP to the provided LAN IP assignment: ```172.16.1.2```
    * Set the subnet bit count based on the subnet mask: ```24```
    * Hit enter (none) because we are configuring the LAN
    * Hit enter (none) to disable IPv6 addressing
    * Enter "n" to disable the firewall's DHCP server.
    * Enter "n" to keep the Web Interface as HTTPS
## Routing
The rest of the firewall's configuration can and should be performed using the web interface. During the LAN interface setup, a message should display showing the IP to use to connect to the web portal (should be the same as your LAN IP address). Using a web browser on another system ([WIN10-WKS](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/Win10)), access this IP and log in with the default credentials ```admin:pfsense```

Then, make the following configuration changes:
* Select the text to change the default password, and set a new password.
* Select System > General Setup to configure and forward DNS requests.
  * Set the DNS Server to the WAN gateway: ```10.0.17.2```
  * Also, set the Hostname and Domain while on this page:
    * Hostname: ```FW-GRP3```
    * Domain: ```GRP3.local```

That's all! The routing is actually set by default where anything that isn't in the 172.16.1.0 or 10.0.17.0 networks is sent to the upstream gateway at 10.0.17.2.