# DC2-GRP3
This box will be used as a backup ADDS server.
## Initial Configuration
The networking and initial configuration for this device can be accomplished using the same steps as the [Setup section for DC1-GRP3](https://github.com/jfustolojr/GROUPC-FinalProject/wiki/DC1-GRP3#set-up) except using the IP address ```172.16.1.13/24```

***

### Domain Controller Setup

1. Enter Powershell

```powershell
Powershell
```

2. Install ADDS Services

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```