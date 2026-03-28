Download new python direct from python.org

--------------Setup for Django ----------------------
(Virtual environment)
go termial on the folder
type below

check with py --version

********** must activate Virtual environment first **************
1)py -m venv API-VENV
2).\API-VENV\Scripts\activate  --> activate the venv
*****************************************************************
3)py -m pip install Django

* after install Django check version with below line
django-admin --version

4)cd to the folder you create API-VENV

5)type django-admin startproject api
6)cd to api

7)py .\manage.py runserver --> to run VENV server

python3 manage.py startapp reporting 

--------------Dependencies for Django ----------------------
1)touch requirements.txt
2)pip install -r requirements.txt
3)go to settings.py
add to
INSTALLED_APPS = [
...
'rest_framework',
    'reporting'
]


--------------- Data Migration with python-----------------
python3 manage.py makemigrations