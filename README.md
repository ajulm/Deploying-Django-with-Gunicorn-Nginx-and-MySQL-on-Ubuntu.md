# Deploying Django with Gunicorn, Nginx and MySQL on Ubuntu 24.04

Also works on Ubuntu 22.04. Replace `<user>`, `<domain>` and other `<placeholders>` with your own values.

## Install Prerequisites

1. Update the package index
2. Install
   1. nginx - serves the website and static files
   2. mysql-server - database
   3. python3-dev, curl - Python headers (needed to build `mysqlclient`) and curl (to install uv)
   4. build-essential, pkg-config, libmysqlclient-dev - needed to build the `mysqlclient` driver
   5. supervisor - keeps Gunicorn running and restarts it if it crashes
   6. ufw - firewall

```bash
sudo apt update
sudo apt install nginx mysql-server python3-dev curl \
    build-essential pkg-config libmysqlclient-dev supervisor ufw
```

## Setting up the firewall

Allow SSH **before** enabling the firewall, otherwise you will lock yourself out of the server.

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Nginx Full'
sudo ufw enable
sudo ufw status
```

`Nginx Full` opens ports 80 (HTTP) and 443 (HTTPS).

## Setting up the database

1. Secure the MySQL installation
2. Create a database for the application
3. Create a user for the application with access to that database only

```bash
sudo mysql_secure_installation
```

Then open the MySQL shell. On Ubuntu, `sudo mysql` logs in as root through the system socket, so no root password is needed:

```bash
sudo mysql
```

```sql
CREATE DATABASE <app_database> CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER '<app_user>'@'localhost' IDENTIFIED BY '<strong password>';
GRANT ALL PRIVILEGES ON <app_database>.* TO '<app_user>'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

MySQL 8 no longer allows `GRANT ... IDENTIFIED BY`, so the user must be created first with `CREATE USER`.

## Installing Python libraries

This guide uses [uv](https://docs.astral.sh/uv/), a fast replacement for `pip` and `venv`.

1. Install uv (as your normal user, not root)
2. Create a directory to hold the Django app (e.g. `django`)
3. Create a virtual environment
4. Install Django, the MySQL driver and Gunicorn

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.local/bin/env        # or open a new shell, so `uv` is on your PATH
uv --version

mkdir ~/django
cd ~/django
uv venv .venv
source .venv/bin/activate
uv pip install django mysqlclient gunicorn
```

You can read the installer at `https://astral.sh/uv/install.sh` before you run it.

uv installs into `~/.local/bin`, so it is installed per user. If you deploy as a different user, install uv for that user. `uv venv` uses the system Python 3. To pin another version, run `uv venv --python 3.12 .venv`, and uv downloads it if it is missing.

Also install any other dependencies your project needs. Record them with `uv pip freeze > requirements.txt`. On a fresh server, restore them with `uv pip install -r requirements.txt`.

## Setting up the Django project

In the same folder (e.g. `django`) as the `.venv` folder, create a Django project or move your existing project here.

#### Current folder structure

```
/home/<user>/django/
|
|--- .venv
|
|--- django_project
    |
    |--- manage.py
    |--- django_project
        |
        |--- __init__.py
        |--- urls.py
        |--- settings.py
        |--- wsgi.py
```

### 1. Keep secrets out of `settings.py`

Never commit the secret key or database password. Read them from environment variables instead.

```python
import os

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]

DEBUG = os.environ.get("DJANGO_DEBUG", "0") == "1"

ALLOWED_HOSTS = os.environ.get("DJANGO_ALLOWED_HOSTS", "").split(",")

# Needed for POST requests (forms, admin login) over HTTPS
CSRF_TRUSTED_ORIGINS = ["https://<domain>"]

...

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "OPTIONS": {
            "charset": "utf8mb4",
            "sql_mode": "STRICT_TRANS_TABLES",
        },
        "NAME": os.environ["DB_NAME"],
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": "localhost",
        "PORT": "3306",
    }
}

...

STATIC_URL = "/static/"
STATIC_ROOT = "/var/www/django_project/static/"

MEDIA_URL = "/media/"
MEDIA_ROOT = "/var/www/django_project/media/"
```

Static and media files live under `/var/www/` instead of your home directory. On Ubuntu 24.04 home directories are not readable by other users, so Nginx (`www-data`) could not serve files from there.

### 2. Create the environment file

```bash
sudo mkdir -p /var/www/django_project/static /var/www/django_project/media
sudo chown -R <user>:www-data /var/www/django_project

sudo nano /etc/django_project.env
```

```
DJANGO_SECRET_KEY='<long random string>'
DJANGO_ALLOWED_HOSTS='<domain>,www.<domain>,<server ip>'
DJANGO_DEBUG=0
DB_NAME=<app_database>
DB_USER=<app_user>
DB_PASSWORD='<strong password>'
```

This file is read by the shell (`source`), so keep values in single quotes. Otherwise characters like `$`, `&` or spaces in a password break it.

Generate a secret key with:

```bash
python3 -c "import secrets; print(secrets.token_urlsafe(50))"
```

Lock the file down. Only root and your user can read it:

```bash
sudo chown root:<user> /etc/django_project.env
sudo chmod 640 /etc/django_project.env
```

### 3. Run migrations

Load the environment variables into your shell, then migrate:

```bash
cd ~/django/django_project
source ../.venv/bin/activate
set -a; source /etc/django_project.env; set +a

python manage.py migrate
python manage.py collectstatic
python manage.py createsuperuser
python manage.py check --deploy
```

`migrate` creates all required tables in the new database. `collectstatic` copies static files to `STATIC_ROOT`. If you changed your models, run `makemigrations` on your development machine and commit the migration files. Do not generate them on the server.

`check --deploy` lists insecure production settings, so fix anything it reports.

## Setting up Gunicorn

1. Test Gunicorn with Django from inside the project folder (the one with `manage.py`):

```bash
gunicorn --bind 127.0.0.1:8000 django_project.wsgi:application
```

From a second terminal on the server, run `curl -I http://127.0.0.1:8000/admin/login/`. A `200` response means the app works. It will have no CSS or JS yet, because Nginx is not serving static files. Stop Gunicorn with `Ctrl+C` and leave the virtual environment with `deactivate`.

2. Run Gunicorn under Supervisor

   1. Create the Supervisor program file

      ```bash
      sudo nano /etc/supervisor/conf.d/gunicorn.conf
      ```

   2. Paste the following, with your values:

      ```ini
      [program:gunicorn]
      user=<user>
      directory=/home/<user>/django/django_project
      command=/bin/bash -c 'set -a; source /etc/django_project.env; set +a; exec /home/<user>/django/.venv/bin/gunicorn --access-logfile - --workers 3 --bind unix:/var/www/django_project/gunicorn.sock django_project.wsgi:application'
      autostart=true
      autorestart=true
      stopasgroup=true
      stdout_logfile=/var/log/supervisor/gunicorn.out.log
      stderr_logfile=/var/log/supervisor/gunicorn.err.log
      ```

      Supervisor has no `EnvironmentFile` option, so the `bash -c` wrapper loads `/etc/django_project.env` and then `exec`s Gunicorn. `exec` makes Gunicorn the main process, so Supervisor can stop and restart it properly. The socket lives in `/var/www/django_project/`, which Nginx can reach. A common rule of thumb for the worker count is `2 * CPU cores + 1`.

   3. Load the configuration and start Gunicorn

      ```bash
      sudo supervisorctl reread
      sudo supervisorctl update
      sudo supervisorctl status gunicorn
      ```

      The status should read `RUNNING`. Supervisor itself starts on boot (`sudo systemctl enable --now supervisor` if it does not).

   4. If something went wrong, read the logs:

      ```bash
      sudo tail -n 50 /var/log/supervisor/gunicorn.err.log
      ```

   5. After changing your Django code, restart Gunicorn:

      ```bash
      sudo supervisorctl restart gunicorn
      ```

      After editing `gunicorn.conf`, run `sudo supervisorctl reread && sudo supervisorctl update` instead.

That's all for Gunicorn.

## Setting up Nginx

1. Create a new configuration file

```bash
sudo nano /etc/nginx/sites-available/django_project
```

2. Paste the following, with your values:

```nginx
server {
    listen 80;
    server_name <domain> www.<domain>;

    location = /favicon.ico { access_log off; log_not_found off; }

    location /static/ {
        alias /var/www/django_project/static/;
    }

    location /media/ {
        alias /var/www/django_project/media/;
    }

    location / {
        include proxy_params;
        proxy_pass http://unix:/var/www/django_project/gunicorn.sock;
    }
}
```

`listen 80` tells Nginx which port to listen on.
`server_name` is the domain name for the site. If you have no domain yet, use the server's IP address.

3. Enable the site

```bash
sudo ln -s /etc/nginx/sites-available/django_project /etc/nginx/sites-enabled/
```

4. Check the configuration

```bash
sudo nginx -t
```

If it reports no errors, everything is fine. If not, go through the configuration again and fix it.

5. Reload Nginx

```bash
sudo systemctl reload nginx
```

You should now be able to open `http://<domain>` and see your site, with CSS and JS.

## Enabling HTTPS

Point your domain's DNS A record at the server first, then use Let's Encrypt:

```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d <domain> -d www.<domain>
```

Certbot edits the Nginx configuration to serve HTTPS and redirect HTTP to it. Renewal is automatic. Test it with:

```bash
sudo certbot renew --dry-run
```

Once HTTPS works, add these to `settings.py` so cookies are only sent over HTTPS:

```python
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_SSL_REDIRECT = True
```

If Nginx terminates TLS and proxies to Gunicorn, also add `SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")` and set `proxy_set_header X-Forwarded-Proto $scheme;` in the `location /` block. Otherwise `SECURE_SSL_REDIRECT` causes a redirect loop.

#### Final folder structure

```
/home/<user>/django/
|
|--- .venv
|
|--- django_project
    |
    |--- manage.py
    |--- django_project
         |
         |--- __init__.py
         |--- urls.py
         |--- settings.py
         |--- wsgi.py

/var/www/django_project/
|
|--- static
|
|--- media
|
|--- gunicorn.sock   (created by Gunicorn at runtime)

/etc/django_project.env
/etc/supervisor/conf.d/gunicorn.conf
/etc/nginx/sites-available/django_project
```

--------------------
