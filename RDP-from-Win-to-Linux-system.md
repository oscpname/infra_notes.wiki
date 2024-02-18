Purpose: to establish RDP connection from Windows 10 box to Linux (Ubuntu) box

manual
https://phoenixnap.com/kb/ubuntu-remote-desktop-from-windows

**prepare OS (Linux)**
* sudo apt update
* sudo apt install xrdp -y
* sudo systemctl status xrdp

**configure**
* sudo nano /etc/xrdp/xrdp.ini
* port=49952
* sudo systemctl restart xrdp

**firewall**
* sudo ufw status
* sudo ufw enable
* sudo ufw allow 49952/tcp
* sudo ufw reload
