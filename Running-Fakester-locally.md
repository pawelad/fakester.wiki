Fakester uses environment variables to manage configuration variables and you need
at least `SECRET_KEY` set (either explicitly or in `.env` file) to run it
locally.

It's run in production with the help of `dokku`, `gunicorn` and `whitenoise`,
which means it's Heroku/Foreman/Honcho (and Procfile in general) compatible
and can be run with one simple command of your choice:

```shell
$ export SECRET_KEY='...'
$ pip3 install -r requirements.txt
$ python fakester/manage.py migrate
$ heroku local web
$ ...
$ foreman start
$ ...
$ honcho start
$ ...
```

You can also run it as a regular Django project, via `manage.py runserver`:

```shell
$ export SECRET_KEY='...'
$ pip3 install -r requirements.txt
$ python fakester/manage.py migrate
$ python fakester/manage.py runserver
```

## Configuration
Fakester uses `python-decouple` and `dj-database-url` to manage configuration
variables. You can have a look at the settings file to see what values are
configurable, but for reference here are the ones that I use locally:

```shell
$ cat .env
SECRET_KEY='...'
DEBUG=True
DATABASE_URL='postgres://localhost/fakester'
RECAPTCHA_PUBLIC_KEY='...'
RECAPTCHA_PRIVATE_KEY='...'
```