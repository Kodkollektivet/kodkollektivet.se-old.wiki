# Welcome to the kodkollektivet.se wiki!

## This instructions guide you to set up the development environment and understand the application.

# Diagrams, flowcharts and related
[General overview](https://drive.google.com/file/d/0Bzd3vno6_BwVcTFEbHVCbzlpLWM/view?usp=sharing)

### Client
Run the client in nodejs.
* Install [nodejs](https://nodejs.org/en/).
* navigate to client folder ( client/ )
* run: npm install && npm start
* open 127.0.0.1:8000 in your web browser

### Server
Server is build on Django 1.8, Python 2.7
* Install Django via pip in a [virtualenv](http://docs.python-guide.org/en/latest/dev/virtualenvs/)
* navigate to server folder ( server/ )
* run: python manage.py makemigrations
* run: python manage.py migrate
* run: python manage.py createsuperuser
* run: python manage.py runserver 0.0.0.0:8001

