Add Networking/Initialization Documentation

### Domain Join
To domain join an Ubuntu machine to a Windows Domain:
```bash
sudo apt install realmd sssd packagekit
realm join GRP3.LOCAL -U DA-GRP3@GRP3.LOCAL
```