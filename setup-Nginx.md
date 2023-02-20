Welcome to the web_application wiki!

1. **Download the Ngin**x `sudo apt-get install nginx`
2. **install the** `pip3 sudo apt install python3-pip`
3. **Install Flask** `sudo pip3 install flask` 
4. Go to you directory `cd /directory`
5. Create the file main program file for example app.py `vim or vi app.py`
6. Past the code

`from flask import Flask`

`app = Flask(__name__)`

`@app.route("/")`

`def hello():`

    `return "Hello, World!"`

`if __name__ == "__main__":`

    `app.run()`
7. **Create file with your app name** sudo vim /etc/nginx/sites-available/`file_name`
9. Past the code  

