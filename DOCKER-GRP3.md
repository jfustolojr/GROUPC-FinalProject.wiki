Add Networking/Initialization Documentation

### Domain Join
To domain join an Ubuntu machine to a Windows Domain:
```bash
sudo apt install realmd sssd packagekit
realm join GRP3.LOCAL -U DA-GRP3@GRP3.LOCAL
```

***

### Docker Service

Steps: 

Step 1: Change hostname using hostnamectl

> hostnamectl set-hostname Docker-grp3

Step 2: Configure /etc/netplan/00-installer-config.yaml. Replicate the following image. Replace the IP, Network Adapter, search domain, NS, DNS, and Gateways to match the assigned ones. This is just the basic format you should be using to configure internet

<img width="649" alt="Screen Shot 2022-11-17 at 7 30 06 PM" src="https://user-images.githubusercontent.com/71235453/202589055-38ff938f-2392-4cd2-ac2b-cc403f1e8f25.png">

Step 3: Install Docker

I used [this](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) guide to install docker.

