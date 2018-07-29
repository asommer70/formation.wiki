# Base Installation

These instructions are for setting up a "production" server on Ubuntu 16.04 LTS.  Before setting up Formation install and create a PostgreSQL database.  The [Ubuntu PostgeSQL documentation](https://help.ubuntu.com/community/PostgreSQL) should get you where you need to be. Also, to build the front-end [Node](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions) will need to be installed.

# Python, Django, and Formation 

Clone the source:

```
git clone https://github.com/asommer70/bookpila.git
cd bookpila
```

Setup Python3 venv:

```
sudo apt-get update
sudo apt-get install python3-venv
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create, or edit, **formation/.env** for your database connection. For example:

```
DB_HOST=127.0.0.1
DB_USER=dbuser
DB_PASS=coolstuff100
DB_NAME=formation
```

Apply the Django migrations with:

```
./manage migrate
```

Create a Super User:

```
./manage createsuperuser
```

This will create a Django super user for the currently logged in user.

# SASS and JavaScript

Next, install **libsass** which includes the sassc utility used to create the CSS for the web app.  The **sassc** utility needs to be manually compiled on Ubuntu 16.04, but later distro versions have a package in the repository.  From a command line enter:

```
sudo apt-get install build-essential
cd /usr/local/lib/
sudo git clone https://github.com/sass/sassc.git --branch 3.4.2 --depth 1
sudo git clone https://github.com/sass/libsass.git --branch 3.4-stable --depth 1
sudo git clone https://github.com/sass/sass-spec.git --depth=1
echo 'SASS_LIBSASS_PATH="/usr/local/lib/libsass"' | sudo tee -a /etc/environment
source /etc/environment
sudo make -C libsass
sudo make -C sassc
sudo make -C sassc install
```

Install and build the front-end JavaScript components:

```
cd components
npm install
npm run vendor
npm run sass:ubu
```

Run the dev server if you'd like:

```
./manage.py runserver 0.0.0.0:3000
```

# Gunicorn and Nginx

Next, install **gunicorn**:

```
pip install gunicorn
```

For more info on gunicorn and Django see [this page](https://docs.djangoproject.com/en/2.0/howto/deployment/wsgi/gunicorn/).

Make a systemd config file for Formation by creating the file **/etc/systemd/system/formation.service** with:

```
[Unit]
Description=Formation daemon
After=network.target

[Service]
User=adam
Group=www-data
WorkingDirectory=/srv/formation
ExecStart=/srv/formation/venv/bin/gunicorn --access-logfile - --workers 3 --bind unix:/srv/formation/formation.sock formation.wsgi:application

[Install]
WantedBy=multi-user.target
```

**Note:** change the ```User=adam``` to whatever username you'd like.

After that's done enable the *formation service* with:

```
sudo systemctl enable formation.service
```

And start the service:

```
sudo systemctl start formation
```

Lastly, **nginx** needs to be installed and configured for serving the HTTP site:

```
sudo apt-get install nginx
```

And edit **/etc/nginx/sites-available/default** change the following to be:

```
  server_name formation;

  location = /favicon.ico { access_log off; log_not_found off; }

  location /assets/ {
    root /srv/formation;
  }

  location /media/ {
    root /srv/formation;
  }

  location / {
    include proxy_params;
    proxy_pass http://unix:/srv/formation/formation.sock;
  }


```

Then restart nginx:

```
sudo systemctl restart nginx
```

Pro tip: you can test the nginx config for problems with:

```
sudo nginx -t
```

Any errors with the config files will show up on the console.

Congrats Formation should now be installed.  Point your browser to the new Formation server and enjoy some online forms!