## Set up

### Important things to remember

Make sure to add computer to the proper LAN!

Change the name of the computer before making it a domain controller!

### Networking

I used sconfig to configure networking.

1. type 'sconfig' on the command line

2. type '8' for network settings

3. Select 1 for the Network Adapter

4. Select S for static

5. 172.16.1.12/24

6. confirm and return to command line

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

3. Install the AD Forest 

```powershell
Install-ADDSForest -DomainName GRP3.local
```

### Domain Admin

1. Create a new AD User

```powershell
New-ADUser -Name DA-GRP3 -AccountPassword (Read-Host -AsSecureString "AccountPassword") -Enabled $true
```

2. Add user to Domain Admins

```powershell
Add-ADGroupMember -Identity "Domain Admins" -Members DA-GRP3\
```
