# Deploy the application on Compute Canada VM with nginx, gunicorn and redis

## Install tools used for the setup. 
    
Update apt-get

    `sudo apt-get update` 

Upgrade all upgradable packages

    `sudo apt upgrade`

Install build dependencies for python pakcages

    `sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
    libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev \
    libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl `

Install build dependencies for R pakcages

    `sudo apt-get install -y libcurl4-openssl-dev libxml2-dev`


## Install Python (reference: [https://realpython.com/intro-to-pyenv/](https://realpython.com/intro-to-pyenv/))

Install pyenv

`curl https://pyenv.run | bash`

Add the following to .bashrc after installing pyenv:

`   export PATH="$HOME/.pyenv/bin:$PATH"
    eval "$(pyenv init -)"
    eval "$(pyenv virtualenv-init -)`

Install Python version 3.8.0

`pyenv install -v 3.8.0`

Make Python 3.8.0 active in system by default

`pyenv global 3.8.0`

## Install R 4.* (reference: [https://rtask.thinkr.fr/installation-of-r-4-0-on-ubuntu-20-04-lts-and-tips-for-spatial-packages/](https://rtask.thinkr.fr/installation-of-r-4-0-on-ubuntu-20-04-lts-and-tips-for-spatial-packages/))

Get keys for the repository

`sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E298A3A825C0D65DFD57CBB651716619E084DAB9`

Add repository

`sudo add-apt-repository --enable-source --yes "ppa:marutter/rrutter4.0"`\
`sudo add-apt-repository --enable-source --yes "ppa:c2d4u.team/c2d4u4.0+"`\
`sudo apt update`

Install R

`sudo apt install -y r-base r-base-core`

### If you want to install a specific version of R: [Install R from pre-compiled binaries](https://docs.posit.co/resources/install-r/)

## If not already installed, install git to clone the app repository

`sudo apt install git`

## Clone the PredictIO-webapp repository

`git clone https://github.com/bhklab/PredictIO-webapp.git`

After this, use SCP to transfer untracked files (.env and RData files in `r-scripts/data/{biomarker_eval,predictio`}) 
Also make `r-scripts/data/tmp` dir to temporarily store user uploaded files for the predictIO feature.

`scp -i <path to the key> <path to file or dir> <username>@<hostname>:/<path>`

## Install Python dependencies

`pip install -r requirements.txt`

## Install R dependencies

`sudo Rscript requirements.R # this takes a while`

## Create front-end build

`cd client
sudo npm run build`

Set up Nginx and Gunicorn to run the app (Reference: [https://blog.miguelgrinberg.com/post/how-to-deploy-a-react--flask-project](https://blog.miguelgrinberg.com/post/how-to-deploy-a-react--flask-project))

Install and configure nginx to serve react front end

`sudo apt-get install -y nginx`

Check if nginx is running by going to the URL -> you should see a default Nginx page.

Disable the default website

`sudo rm /etc/nginx/sites-enabled/default`

Create predictio.nginx file under /etc/nginx/sites-available directory, and add the following:

     
    server {
        client_max_body_size 20M;
        listen 80;
        root /home/ubuntu/PredictIO/client/build; # Sets the root directory to React's build file.
        index index.html; # The index file in the build directory.

        location / {
            try_files $uri $uri/ =404;
            add_header Cache-Control "no-cache"; # caching directives
        }

        location /static {
            expires 1y;
            add_header Cache-Control "public"; # caching directives
        }

        location /api { # reverse proxy for the API service - all the URLs that begin with /api follows this proxy 
        	include proxy_params;
        	proxy_pass http://localhost:5000;
        }
    }


Reload nginx so the changes take effect

`sudo systemctl reload nginx`

Install and configure Gunicorn to run the Flask API

`pip install gunicorn`

Add iodb.service file to /etc/systemd/system directory with the following content:

`   [Unit]
    Description=PredictIO Flask API
    After=network.target

    [Service]
    User=ubuntu
    WorkingDirectory=/home/ubuntu/PredictIO # root of the web app
    ExecStart=/home/ubuntu/.pyenv/shims/gunicorn -b 127.0.0.1:5000 app:app 
        /home/ubuntu/.pyenv/shims/gunicorn is the path to Gunicorn.
        127.0.0.1:5000 localhost IP and port to start the API service.
        app:app points to the "app" variable in app.py `
    Restart=always

    [Install]
    WantedBy=multi-user.target
`

Reload systemd to reflect that change.

`sudo systemctl daemon-reload`

Start the predictio API

`sudo systemctl start predictio # name of the .service file.`

Ensure that the API is running
 
`sudo systemctl status predictio `

You should see "Active: active (running)" you can find around the third line of the output.

Set firewall with Uncomplicated Firewall (ufw) to allow only ssh, http and https connections to the server.

`sudo ufw allow ssh http https`

## Get a domain name and register it with the IP address

Reference: Option #3 of this tutorial: [https://www.namecheap.com/support/knowledgebase/article.aspx/9837/46/how-to-connect-a-domain-to-a-server-or-hosting/](https://www.namecheap.com/support/knowledgebase/article.aspx/9837/46/how-to-connect-a-domain-to-a-server-or-hosting/)

## Turn on https
Create SSL certificates with certbot
Reference: [https://dev.to/ope/securing-your-azure-web-app-with-let-s-encrypt-4g99](https://dev.to/ope/securing-your-azure-web-app-with-let-s-encrypt-4g99) (up to the point where you add the certificate to app service)

Upload fullchain.pem and privkey.pem to the server using scp as done in Step 4.
Currently the .pem files are uploaded to `/home/ubuntu/certs` directory.

Disallow http connection to the server

`sudo ufw delete allow http`

Change the nginx config as follows (Reference: [https://blog.miguelgrinberg.com/post/running-your-flask-application-over-https](https://blog.miguelgrinberg.com/post/running-your-flask-application-over-https)):
    
     server {
        server_name predictio.ca www.predictio.ca; # Domain name set as server name
        client_max_body_size 20M;
        listen 443 ssl; # Port changed to 443
        root /home/ubuntu/PredictIO/client/build; # Sets the root directory to React's build file.
        index index.html; # The index file in the build directory.
        
        # Location of the certificate files.
        ssl_certificate /home/ubuntu/certs/fullchain.pem;
        ssl_certificate_key /home/ubuntu/certs/privkey.pem;

        location / {
            try_files $uri /index.html;
            add_header Cache-Control "no-cache"; # caching directives
        }

        location /static {
            expires 1y;
            add_header Cache-Control "public"; # caching directives
        }

        location /api { # reverse proxy for the API service - all the URLs that begin with /api follows this proxy 
            include proxy_params;
            proxy_pass http://localhost:5000;
        }
    }


Add another server block to redirect http connections to https

    server {
        listen 80;
        server_name predictio.ca www.predictio.ca;
        location / {
            return 301 https://$host$request_uri;
        }
    }


## Install Redis to run task queue

`sudo apt update`
`sudo apt install redis-server` 

Check if redis server is running properly by running 

`sudo systemctl status redis # Status should show active(running)`

Setup supervisor to persistently run RQ worker to establish communication between tha app and Redis

`sudo apt-get install supervisor`

Create supervisor configuration file for supervisor. Those directory for that is /etc/supervisor/conf.d

`touch /etc/supervisor/conf.d/predictio.conf`

Add following to the configuration file (predictio.conf):

    [program:rq-worker]
    directory=/home/ubuntu/PredictIO-webapp/
    command=/home/ubuntu/.pyenv/versions/3.8.0/bin/python worker.py
    stderr_logfile=/var/log/Predictio-worker.log
    stdout_logfile=/var/log/Predictio-worker.log
    autostart=true
    autorestart=true


Load configuration file for your RQ worker into supervisor

`sudo supervisorctl reread`

Enable execution of the supervisor process

`sudo supervisorctl update`

If any script executed with worker was changed or moved to another directory, you need to restart supervisor, so the new changes take place:

`sudo supervisorctl restart rq-worker`
