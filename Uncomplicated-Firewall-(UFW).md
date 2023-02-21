# Introduction
For an introduction to firewalls, please see [Firewall](https://help.ubuntu.com/community/Firewall).

## UFW - Uncomplicated Firewall
The default firewall configuration tool for Ubuntu is ufw. Developed to ease iptables firewall configuration, ufw provides a user friendly way to create an IPv4 or IPv6 host-based firewall. By default UFW is disabled.

## Commands that can help you 
1. `sudo systemctl is-enabled ufw` if you want to know is ufw is enabled or disabled on you server 
2. If you want to enable ufw you can enable it with follow command `sudo ufw enable` **be careful** by default its not allow the ssh connection. If you want to allow ssh type this `sudo ufw allow ssh` to learn more [Link](https://www.cyberciti.biz/faq/ufw-allow-incoming-ssh-connections-from-a-specific-ip-address-subnet-on-ubuntu-debian/)
3. If you want to support IPv6 you need to enabled IPV6 `sudo vim /etc/default/ufw` and set IPV6=yes
4. If you want to see the app list `sudo ufw app list` or `cd or vim /etc/ufw/applications.d/`  

 