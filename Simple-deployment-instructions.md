# Django deployment "How To"
## Introduction

This is a _how to_ instruction to deploy a simple Django application without overkill with containers or VMs. If you just need to deploy a single project on a server this document is for you.
This tutorial is assuming that you have good command of terminal or at least understanding of what you want to do.

Also, these instructions are verified on Debian (so they are available for most of Debian-based distributions).

## Technological stack

- nginx - http proxy server for handling user requests and proxy them to an application. Also nginx is used for serving static content (such as images, stylesheets, scripts and other assets). [More details](http://nginx.org/en/docs/)
- Supervisor - client/server application for monitoring processes. Provides friendly interface to manage running processes. [More details](http://supervisord.org/)
- uWSGI - application server for Python application via WSGI specs. [More details](https://uwsgi-docs.readthedocs.org/en/latest/)
- Django - Python MVC (actually ModelViewTemplate) web framework.
- Virtualenv - tool for creating Python virtual environments. [Read more](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

## Installation 

Now, you have to install some required packages (via apt-get or aptitude), this needs sudo access.

**Server applications**

`sudo aptitude install nginx supervisor uwsgi uwsgi-plugin-python`

Note: This will install uwsgi globally, but you can also install it in project's virtualenv (in supervisor's config you can provide path to the needed uWSGI binary).

**Python packages and build tools**

`sudo aptitude install python python-dev build-essential python-virtualenv python-pip`

**Database client/development libraries**

For example:

`sudo aptitude install libpq-dev` for PostgreSQL

`sudo aptitude install libmysqlclient-dev` for MySQL

## Project setup

The easiest and fastest way to keep up to date your project is GIT. 

1. Clone/Copy your project to the server;
2. Open the project folder;
3. Create new virtual environment
`virtualenv venv`
and activate it
`source venv/bin/activate` or `. venv/bin/activate`
4. Install all needed requirements. It's good practice to keep all requirements for your projects in CVS. You can export your dependencies with to a `requirements.txt` file with the next command `pip freeze > requirements.txt`. The best practice is to separate your common, production and development requirements in different files (as in this project template).
`pip install -r production.txt` - installs all dependencies from a file.
5. Execute your django commands.
`src/manage.py migrate` - apply your migration (this will need presence of database from DATABASES settings in your django configuration),
`src/manage.py collectstatic` - collect static to STATIC_ROOT from django configuration.
Note: This folder will be created, if you have permissions.
6. Deactivate virtual environment
`deactivate`

## Server configuration
Below are listed some samples of config files for uWSGI, supervisor and nginx.

### uWSGI
Create the `uwsgi.ini` (doesn't matter where, even in root of your project) and fill it with the following content


    [uwsgi]
    ; try to automatically load plugins when unknown options are found
    autoload = true
    workers = 2
    ; automatically kill workers if master dies (can be dangerous for availability)
    no-orphans = true
    socket = /tmp/{{ project_name }}.sock
    pidfile = /var/run/{{ project_name }}.pid
    chmod-socket = 770
    chown-socket = {{ your_user }}:www-data
    ; chdir to specified directory before apps loading
    chdir = /{{ project_folder }}/src/
    virtualenv = /{{ project_folder }}/venv
    module = config.wsgi:application
    ; enable master process
    master = true
    processes = 4
    harakiri = 60
    ; Exit on SIGTERM
    ; prevents zombie processes 
    die-on-term = true

Now you have to replace some expressions from this sample with real data:

- {{ project_name }} - name of your project
- {{ project_folder }} - absolute path to your project
- {{ your_user }} - username to run this project

Note: **chdir** option should point to the folder which contains `manage.py` file for this project. For this project template it's the `src` folder.
**module** option is composed from 2 parts: pythonic path to wsgi module for the project and name of the module-level WSGI callable separated by colon (:). E.g. `config.wsgi` means that in project folder (which holds manage.py file) exists `config` package (a folder with `__init__.py` file) with `wsgi.py` file in it.

### Supervisor
Create the `supervisor.conf` file (in the same place as uwsgi config). And make a symbolic link of the created file to supervisor config folder.
`sudo ln -s {{ path_to_created_config }} /etc/supervisor/conf.d/{{ project_name }}.conf`

    [program:{{ project_name }}] 
    command={{ path_to_wsgi_binary }} --ini {{ path_to_uwsgi_config }}
    mask=022
    autostart=true
    autorestart=true
    startsecs=10
    startretries=3
    exitcodes=0,2
    stopsignal=TERM
    stopwaitsecs=10
    stdout_logfile=/var/log/supervisor/{{ project_name }}.log
    redirect_stderr=true
    user=root

- {{ path_to_created_config }} - absolute path to created config for the supervisor.
- {{ path_to_wsgi_binary }} - absolute path to uwsgi executable. Just execute `which uwsgi`.
- {{ path_to_uwsgi_config }} - absolute path to created `uwsgi.ini` created at previous step. Including filename.
- {{ project_name }} - name of the project. Will be used to restart/check status of the application.

Supervisor provides `supervisorctl` tool to manage your processes. The most useful commands:

- `supervisorctl status` - prints status of all running projects
- `supervisorctl start|stop|restart {{ project_name }}` - starts/stops/restarts a process with given name
- `supervisorctl update` - rereads configuration files and restarts a process (if needed)
- `supervisorctl reload` - reloads supervisor daemon.

### nginx
Create `{{ project_name }}.conf` config file in the `/etc/nginx/sites-available/` folder.

    server {
    
        listen   80;
        # server_name {{ project_hostname }}; Uncomment this line to enable matching by hostname
    
        location / {
            uwsgi_pass {{ project_name }}_app;
            include uwsgi_params;
        }
    
        location /static {
            alias {{ path_to_static_root }};
            gzip_static on;
        }
    
        location /media {
            alias {{ path_to_media_root }};
        }
    }
    
    upstream {{ project_name }}_app {
        server unix:///tmp/{{ project_name }}.sock;
    }

- {{ project_name }} - name of the project.
- {{ path_to_static_root }} - absolute path to STATIC_ROOT from your Django configurations.
- {{ path_to_media_root }} - absolute path to MEDIA_ROOT from your Django configuration.
- {{ project_hostname }} - domain name for you project. E.g. my-awesome-project.com

Enable created config by creating symbolic link in `/etc/nginx/sites-enabled/` folder, `ln -s /etc/nginx/sites-available/{{ project_name }}.conf /etc/nginx/sites-enabled/{{ project_name }}.conf`.
Test new config file `sudo nginx -t`.
Now if the test was passed successfully, restart nginx service `sudo service nginx restart`.

### Troubleshooting

If you're receiving **502 Bad Gateway** error in the browser, you have to check the logs by executing
`less /var/log/supervisor/{{ project_name }}.log` and press `Shift+G` to go to the end of file.

If restarting your project with supervisor you see `Error. Abnormal termination`, then you have to check your uwsgi configuration (especially paths).

If in logs you find something like this
    
    ImportError: No module named config.wsgi
    unable to load app 0 (mountpoint='') (callable not found or import error)

you have to fix `chdir` or `module` directives from your `uwsgi.ini` file.
