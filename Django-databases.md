### Getting started with Django and databases

* Make a module in the top level directory:
`python manage.py startapp <module name>`

* Edit `models.py` in the module directory.

* Run `python manage.py makemigrations` to create migrations for those changes.

* Run `python manage.py migrate` to apply those changes to the database.

* To generate an admin for the database: `python manage.py createsuperuser`
The database has a superuser account with `username: admin` and `password: post2movies`