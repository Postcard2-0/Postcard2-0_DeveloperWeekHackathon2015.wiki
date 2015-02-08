### Getting started with Django and databases

* Make a module in the top level directory:
`python manage.py startapp <module name>`

* Edit `models.py` in the module directory.

* Run `python manage.py makemigrations` to create migrations for those changes.

* Run `python manage.py migrate` to apply those changes to the database.

* To generate an admin for the database, run: `python manage.py createsuperuser` <br>
The database has a superuser account with <br> `username: admin` <br> `password: post2movie`

* To run a local django server, run <br> `python manage.py runserver` <br> Point your browser to `127.0.0.1:8000\admin`
