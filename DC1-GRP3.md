## Set up

### Networking

I used sconfig to configure networking.

1. type 'sconfig' on the command line

2. type '8' for network settings

2a. Select 1 for the Network Adapter

2b. Select S for static

3. 10.0.17.52/24

4. confirm and return to command line

***

### Domain Controller Setup

1. Enter Powershell

> Powershell

2. Install ADDS Services

> Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

3. Install the AD Forest 

> Install-ADDSForest -DomainName *domain_name*
