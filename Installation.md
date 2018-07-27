## Installation

These instructions are for setting up a "production" server on Ubuntu 16.04 LTS.  Before setting up Formation install and create a PostgreSQL database.  The [Ubuntu PostgeSQL documentation](https://help.ubuntu.com/community/PostgreSQL) should get you where you need to be. Also, to build the front-end [Node](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions) will need to be installed.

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