# Setup nginx with flask

1. **Download the Ngin**x `sudo apt-get install nginx`
2. **install the** `pip3 sudo apt install python3-pip`
3. **Install Flask** `sudo pip3 install flask` 
4. Go to you directory `cd /directory`
5. Create the file main program file for example app.py `vim or vi app.py`
6. Past the code
```python 
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "Hello, World!"

if __name__ == "__main__":
    app.run()
```

7. **Create file with your app name** sudo vim /etc/nginx/sites-available/`file_name`
9. Past the code
  
```nginx
server {
    listen 80;
    server_name myapp.com;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
10. Enable the Nginx server block configuration `sudo ln -s /etc/nginx/sites-available/`file_name` /etc/nginx/sites-enabled/`
11. Test the Nginx configuration: `sudo nginx -t` and restart `sudo service nginx restart`
12. Run in background 
```bash 
export FLASK_APP=app.py
flask run --host=0.0.0.0 &
```

## Other commands that you can use when setup nginx and flask 

**Check the status of the Flask application** `jobs`

**See python run programs** `ps -ax | grep python`

**Kill the process** `kill <PID>`




