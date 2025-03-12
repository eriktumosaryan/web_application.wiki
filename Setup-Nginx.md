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

## Gunicorn and Nginx 

13. Firts you need to install gunicorn `pip3 install gunicorn`
14. Inside the nginx config change file the line `proxy_pass http://127.0.0.1:8000;` 
15. You need to add file inside you project directory gunicorn_config.py and add following code or just type in terminal `gunicorn app:app -w 4 -b 127.0.0.1:8000` if you add `--daemon` program start to work in background:
```python 
bind = "0.0.0.0:8000"
workers = 4
timeout = 120
````

### Other commands that can help you
`ps -ax | grep gunicorn `
Kill Process ```kill $(lsof -t -i:8000)```

[Nginx Website ](http://nginx.org/en/docs/beginners_guide.html)
