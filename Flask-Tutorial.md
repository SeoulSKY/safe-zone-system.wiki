# Flask Tutorial
## Installation
* The installation guide for flask can be found here:
  * [https://flask.palletsprojects.com/en/2.0.x/installation/](https://flask.palletsprojects.com/en/2.0.x/installation/)
* It's recommended that development be done within a virtual environment so when the app is
deployed any library dependencies are included with the project rather than just existing on a
local machine. Flask is very bare bones so many dependencies are needed.
## Basics
* The flask documentation has a simple hello world application tutorial that explains the basic
functionality of the framework here: https://flask.palletsprojects.com/en/2.0.x/quickstart/#aminimal-application
* The main idea is to use 'routes'. Routes allow easy to read, user friendly URLs that map to the
functionality of the app.
```python
@app.route('/product/<name>')
def get_product(name):
  return "The product is " + str(name)
```
html pages can be returned with the render_template library as well.
```python
from flask import render_template

@app.route('/hello/')
@app.route('/hello/<name>')
def hello(name='None'):
    return render_template('hello.html', name=name)
```

[https://pythonbasics.org/flask-tutorial-routes/](https://pythonbasics.org/flask-tutorial-routes/)
## Blueprints
* Another helpful concept with flask is the idea of 'blueprints'. Blueprints are essentially apps
within the app. They allow the app to be easily extended and assist in the organization of the
app. They also allow the re-use of code.
* There are two ways to organize the app with blueprints: Divisional and Functional. If the
individual parts are more unique it's probably better to use Divisional, and Functional if more
files are shared between components.
* [https://exploreflask.com/en/latest/blueprints.html](https://exploreflask.com/en/latest/blueprints.html)
## Databases
* Flask interfaces nicely with PostgreSQL databases with the Flask SQLAlchemy extension.
The idea is to create models that represent a table in the database. The database information
and models exist in a models.py file.
* [https://www.askpython.com/python-modules/flask/flask-postgresql](https://www.askpython.com/python-modules/flask/flask-postgresql)