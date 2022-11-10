## Setup

### Things to Remember

Change the WAN to appropriate LAN

Change hostname before joining domain

***

### Setup

Create new sudo user

1. adduser grp3

2. passwd grp3

3. usermod -aG wheel grp3

Check that this has worked

1. su - grp3

2. sudo -i

If you can sudo, it worked. 

Next, connectivity

Use nmtui for network setup

1. nmtui

2. edit existing connection

3. set IPv4 addressing to manual, give it IP/SUBNET

> 172.16.1.15/24

4. DNS servers next

> 172.16.1.12, 172.16.1.13

5. Add search domain

> GRP3.local

Change system hostname in nmtui as well, then quit nmtui

Just to be safe, throw a 'systemctl restart network' in there for good measure

