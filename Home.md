Set-up instructions:

Delete old DB files and migrations files
(ModdleEnv) H:\Moddle\moddle_project>python manage.py migrate
(ModdleEnv) H:\Moddle\moddle_project>python manage.py createsuperuser
(ModdleEnv) H:\Moddle\moddle_project>python manage.py migrate --run-syncdb
(ModdleEnv) H:\Moddle\moddle_project>python manage.py makemigrations moddle
(ModdleEnv) H:\Moddle\moddle_project>python populate_moddle.py
(ModdleEnv) H:\Moddle\moddle_project>python manage.py makemigrations moddle
(ModdleEnv) H:\Moddle\moddle_project>python manage.py runserver