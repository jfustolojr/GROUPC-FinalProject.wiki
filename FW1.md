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
    * Set the IP to the provided WAN IP assignment: ```10.0.17.50``` - Note: This is not best practice to use the same subnet for both the WAN and LAN interfaces. However, our lab environment ensured that there would not be any duplicate addresses and was a requirement of the project.
    * Set the subnet bit count based on the subnet mask: ```24```
    * Enter the WAN default gateway: ```10.0.17.2```
    * Enter "n" to disable DHCPv6
    * Hit enter (none) to disable IPv6 networking
    * Enter "n" to keep the Web Interface as HTTPS
2. Select 2 again to set the LAN interface IP address
    * Select 2 to set the LAN interface
    * Set the IP to the provided LAN IP assignment: ```10.0.17.51```
    * Set the subnet bit count based on the subnet mask: ```24```
    * Hit enter (none) because we are configuring the LAN
    * Hit enter (none) to disable IPv6 addressing
    * Enter "n" to disable the firewall's DHCP server.
    * Enter "n" to keep the Web Interface as HTTPS
## Routing
The rest of the firewall's configuration can and should be performed using the web interface. During the LAN interface setup, a message should display showing the IP to use to connect to the web portal (should be the same as your LAN IP address). Using a web browser on another system (WIN10-WKS), access this IP and log in with the default credentials ```pfsense:pfsense```