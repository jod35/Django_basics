# Django Setup and Basic Workflow Guide
This guide provides step-by-step instructions for setting up a Django project, creating a virtual environment, defining models, running migrations, and pushing code to GitHub. It also includes an overview of Django's MVT architecture.

## Setting Up a Virtual Environment

### Create a Virtual Environment

Create an isolated Python environment to manage dependencies.
```
python -m venv env
```

### Activate the Virtual Environment
Activate the environment to use its isolated Python interpreter and packages.
```
env\Scripts\activate
```


### Deactivate the Virtual Environment
Exit the virtual environment when done.
```
deactivate
```

## Installing and Managing Django

### Install Django
Install the Django framework in the active virtual environment.

```
pip install Django
```

### Uninstall Django

Remove Django if needed.
```
pip uninstall django
```


### Create a Requirements File

Save a list of installed packages and their versions to a file.
```
pip freeze > requirements.txt
```

## Creating and Running a Django Project

### Create a Django Project

Start a new Django project named core.

```
django-admin startproject core .
```


### Run the Development Server
Start the Django development server to test your project.
```
python manage.py runserver
```


To stop the server, press `Ctrl + C.`


### Apply Database Migrations
Apply initial migrations to set up the database.
```
python manage.py migrate
```

### Create a Superuser
Create an admin user to access the Django admin interface.

```
python manage.py createsuperuser
```

## Access the Django Admin Interface

After running the server, visit the admin interface at: `http://localhost:8000/admin` or `http://127.0.0.1:8000/admin`


## Understanding Django's MVT Architecture

Django follows the ***Model-View-Template*** (MVT) architectural pattern:

### Models (Database)  

- Define the structure of your application's data.
- Represent database tables and their relationships.


### Views (Process Requests)  

- Handle client requests and return responses.
- Contain the logic to process data and render templates.


### Templates (Presentation)  

- Define how data is presented to the user (HTML files).
- Receive data from views and display it dynamically.



### Request-Response Flow:

Client => Server: The client sends a request to the server.
Server => Client: The server processes the request and sends a response back.

## Project Structure Example:

- core (Django project)
    - auth (default app for authentication)
    - products (custom app for product management)
    - users (custom app for user management)




## Creating a Django App and Model

Create a New Django AppCreate an app named products to organize related functionality.
```
python manage.py startapp products
```


## Define a Database Model
Create a Product model in **products/models.py** to represent product data.

```py
# products/models.py
class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.IntegerField()
    specification = models.TextField(max_length=255)
    quantity_stock = models.IntegerField()
    color = models.CharField(max_length=10)
```

## Create a Database Migration

Generate migration files based on model changes.
```
python manage.py makemigrations
```


## Apply Migrations to the Database
Update the database schema with the new migrations.
```
python manage.py migrate
```


Run the Development ServerStart the server to test your changes.
```
python manage.py runserver
```


## Additional Tools

## SQLite Browser 
Use [DB Browser for SQLite](https://sqlitebrowser.org/) to inspect and manage your SQLite database


## Pushing Code to GitHub
Follow these steps to push your Django project to a GitHub repository:

### Initialize a Local Git Repository
Create a new Git repository in your project directory.
```
git init
```

### Create a .gitignore File
Exclude unnecessary files (e.g., virtual environment, cache, database) from version control.
```
env/
__pycache__/
*.sqlite3
```

### Stage Changes for a Commit
Add all files to the staging area.
```
git add .
```


### Commit Your Changes
Save the staged changes with a commit message.
```
git commit -m "initial commit"
```


### Add a Remote Repository
Link your local repository to a GitHub repository.
```
git remote add origin <copied-url-github-repo>
```


### Rename the Main Branch
Ensure the main branch is named main.
git branch -m main


### Push to GitHub
Upload your code to the remote repository.
git push -u origin main


This guide covers the essentials for setting up a Django project, creating models, applying migrations, and sharing code on GitHub. Happy coding!