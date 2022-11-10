# Windows Workstation
## Initial Config
### Networking
This machine was used to configure the Firewall via the web interface so it needed some basic networking before establishing a DHCP server.
1. Enter "ncpa.cpl" into the Windows search bar.
2. Click on the adapter and select Properties > Internet Protocol Version 4 (TCP/IPv4)
3. Set a temporary IP address and configure the rest of the required information:
    * IP Address: ```172.16.1.250```
    * Subnet Mask: ```255.255.255.0```
    * Default Gateway: ```172.16.1.2```
    * DNS Server: ```172.16.1.2```
4. Revisit the [Firewall Configuration Page](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/FW-GRP3) to finish routing configuration.
### Joining the Domain
For this computer, we can join the domain using a PowerShell one-liner:
```powershell
Add-Computer -DomainName GRP3.local -Restart
```
All that is needed after running this is to provide the Domain Admin credentials.