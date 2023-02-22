# Introduction

`systemd` is an init system and system manager that has widely become the new standard for Linux distributions. Due to its heavy adoption, familiarizing yourself with `systemd` is well worth the trouble, as it will make administering servers considerably easier. Learning about and using the tools and daemons that comprise `systemd` will help you better appreciate the power, flexibility, and capabilities it provides, or at least help you to do your job with less hassle.
To learn more you can follow to this [link](https://linuxhint.com/systemctl-ubuntu/#:~:text=systemctl%20is%20a%20robust%2C%20flexible,starting%20and%20stopping%20the%20services.)

## Create the service structure 

1. To see the status of the systemctl type `sudo systemctl status`
2. to create the file of the service s`udo systemctl --force --full edit web_application.service`
3. File need to be located `/etc/systemd/system/web_application.service`
4. if you are using venv just add this to you service file 
```bash
[Unit]
Description=Gunicorn instance to serve myapp
After=network.target

[Service]
User=ubuntu
Group=ubuntu
WorkingDirectory=/home/ubuntu/web_application/web_application_venv
Environment="PATH=/home/ubuntu/web_application/web_application_venv/bin"
ExecStart=/home/ubuntu/web_application/web_application_venv/bin/gunicorn --workers 4 --bind 127.0.0.1:8000 app:app
Restart=always

[Install]
WantedBy=multi-user.target
```
Please make sure that you change all files names with yours.
  
Total forkers you can count with this formula **vCPUs * 2 + 1**

5. Enable the service `sudo systemctl enable web_application`
6. check the status `sudo systemctl status web_application.service`
7. `sudo systemctl daemon-reload`
8. start the service `sudo systemctl status web_application.service` and check again `check the status sudo systemctl status web_application.service`
9. Restart the server to check if you nginx server is working.``

## Commands that can help you 

10. `source bin/activate` activate the virtual environment 
11. `sudo nginx -t` check the configuration file in nginx 
12. `sudo service nginx restart`
13. `diactivate` diactivate the venv




