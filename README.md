# Flask Todo Application - Task Master

A simple web-based todo list application built with Flask and SQLAlchemy that allows users to create, read, update, and delete tasks.

## Project Structure

```
Flaskintroduction/
├── instance/
│   └── test.db              # SQLite database file
├── static/
│   └── css/
│       └── main.css         # CSS styling
├── templates/
│   ├── base.html           # Base HTML template
│   ├── index.html          # Main page template
│   └── update.html         # Update task template
├── app.py                  # Main Flask application
├── init_db.py             # Database initialization script
├── requirements.txt        # Python dependencies
└── README.md              # This file
```

## Installation & Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Initialize the database:
```bash
python init_db.py
```

3. Run the application:
```bash
python app.py
```

The application will be available at `http://localhost:5001`

## Code Explanation

### app.py - Main Application File

#### Imports and Setup
```python
from flask import Flask, render_template, url_for, request, redirect
```
- `Flask`: Main Flask class for creating the web application
- `render_template`: Function to render HTML templates with data
- `url_for`: Generates URLs for Flask routes
- `request`: Object containing HTTP request data (form data, query parameters)
- `redirect`: Function to redirect users to different routes

```python
from flask_sqlalchemy import SQLAlchemy
```
- Imports SQLAlchemy extension for Flask to handle database operations

```python
from datetime import datetime
```
- Imports datetime module to handle timestamp creation for tasks

```python
app = Flask(__name__)
```
- Creates a Flask application instance using the current module name

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///test.db'
```
- Configures the database connection to use SQLite database named 'test.db' in the instance folder

```python
db = SQLAlchemy(app)
```
- Creates SQLAlchemy database instance bound to the Flask app

#### Database Model
```python
class Todo(db.Model):
```
- Defines a database model class that inherits from SQLAlchemy's Model class

```python
    id = db.Column(db.Integer, primary_key=True)
```
- Creates an integer column 'id' that serves as the primary key (auto-incrementing)

```python
    content = db.Column(db.String(200), nullable=False)
```
- Creates a string column 'content' with max 200 characters, cannot be null (required field)

```python
    completed = db.Column(db.Integer, default=0)
```
- Creates an integer column 'completed' with default value 0 (0 = not completed, 1 = completed)

```python
    date_created = db.Column(db.DateTime, default=datetime.utcnow)
```
- Creates a datetime column that automatically sets to current UTC time when record is created

```python
    def __repr__(self):
        return '<Task %r>' % self.id
```
- Defines string representation of the Todo object for debugging (shows task ID)

#### Routes and Views

##### Home Route (Index)
```python
@app.route('/', methods=['POST', 'GET'])
```
- Decorator that maps the root URL ('/') to the index function, accepts both GET and POST requests

```python
def index():
```
- Function that handles requests to the home page

```python
    if request.method == 'POST':
```
- Checks if the request is a POST request (form submission)

```python
        task_content = request.form['content']
```
- Extracts the 'content' field value from the submitted form data

```python
        new_task = Todo(content=task_content)
```
- Creates a new Todo object with the content from the form

```python
        try:
            db.session.add(new_task)
            db.session.commit()
            return redirect('/')
        except:
            return 'There was an issue adding your task'
```
- Attempts to add the new task to database session and commit the transaction
- If successful, redirects back to home page
- If error occurs, returns error message

```python
    else:
        tasks = Todo.query.order_by(Todo.date_created).all()
        return render_template('index.html', tasks=tasks)
```
- For GET requests, queries all tasks ordered by creation date
- Renders the index.html template passing the tasks data

##### Delete Route
```python
@app.route('/delete/<int:id>')
```
- Maps URL pattern '/delete/[number]' to delete function, captures ID as integer

```python
def delete(id):
```
- Function that handles task deletion, receives task ID as parameter

```python
    task_to_delete = Todo.query.get_or_404(id)
```
- Queries database for task with given ID, returns 404 error if not found

```python
    try:
        db.session.delete(task_to_delete)
        db.session.commit()
        return redirect('/')
    except:
        return 'There was a problem deleting that task'
```
- Attempts to delete the task from database and commit changes
- Redirects to home page if successful, shows error message if failed

##### Update Route
```python
@app.route('/update/<int:id>', methods=['GET', 'POST'])
```
- Maps '/update/[number]' URL to update function, accepts GET and POST methods

```python
def update(id):
    task = Todo.query.get_or_404(id)
```
- Retrieves the task to be updated, returns 404 if not found

```python
    if request.method == 'POST':
        task.content = request.form['content']
        
        try:
            db.session.commit()
            return redirect('/')
        except:
            return 'There was an issue updating your task'
```
- For POST requests (form submission):
  - Updates the task content with form data
  - Commits changes to database
  - Redirects to home page or shows error

```python
    else:
        return render_template('update.html', task=task)
```
- For GET requests, renders update form with current task data

##### Application Runner
```python
if __name__ == "__main__":
    app.run(debug=True, port=5001)
```
- Runs the Flask application only if script is executed directly (not imported)
- Enables debug mode for development and sets port to 5001

### init_db.py - Database Initialization

```python
from app import app, db
```
- Imports the Flask app instance and database object from main application

```python
with app.app_context():
```
- Creates application context required for database operations outside of request handling

```python
    db.create_all()
    print("Database tables created successfully!")
```
- Creates all database tables defined in models
- Prints confirmation message

### Templates

#### base.html - Base Template
```html
<!DOCTYPE html>
<html lang="en">
```
- Standard HTML5 document declaration and opening HTML tag with English language

```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
```
- Meta tags for character encoding, responsive design, and IE compatibility

```html
    <link rel="stylesheet" href="{{ url_for('static', filename='css/main.css') }}">
```
- Links to CSS file using Flask's url_for function to generate correct static file URL

```html
    {% block head %}{% endblock %}
```
- Jinja2 template block that child templates can override to add custom head content

```html
<body>
    {% block body %}{% endblock %}
</body>
```
- Body section with template block for main content

#### index.html - Main Page Template
```html
{% extends 'base.html' %}
```
- Inherits from base.html template

```html
{% block head %}
<style>
table { border-collapse: collapse; width: 100%; }
th, td { border: 1px solid black; padding: 8px; text-align: left; }
.content { text-align: center; max-width: 800px; margin: 0 auto; padding: 20px; }
h1 { margin-bottom: 30px; }
table { margin-bottom: 30px; }
form { margin-top: 30px; }
</style>
{% endblock %}
```
- Adds custom CSS styles for table formatting and layout

```html
<div class="content">
    <h1>Task Master</h1>
```
- Main content container with application title

```html
    <table>
        <tr>
            <th>Task</th>
            <th>Added</th>
            <th>Actions</th>
        </tr>
```
- Table header with columns for task content, creation date, and actions

```html
        {% for task in tasks %}
        <tr>
            <td>{{ task.content }}</td>
            <td>{{ task.date_created.date() }}</td>
            <td>
                <a href="/delete/{{ task.id }}">Delete</a>
                <br>
                <a href="/update/{{ task.id }}">Update</a>
            </td>
        </tr>
        {% endfor %}
```
- Jinja2 loop that iterates through tasks list
- Displays task content, creation date (date only), and action links
- Creates dynamic URLs for delete and update actions using task ID

```html
    <form action="/" method="POST">
        <input type="text" name="content" id="content">
        <input type="submit" value="Add Task">
    </form>
```
- Form for adding new tasks, submits to home route via POST method
- Text input for task content and submit button

#### update.html - Update Task Template
```html
{% extends 'base.html' %}
```
- Inherits from base template

```html
<title>Task Master</title>
```
- Sets page title

```html
<form action="/update/{{task.id}}" method="POST">
    <input type="text" name="content" id="content" value="{{task.content}}">
    <input type="submit" value="Update Task">
</form>
```
- Form that submits to update route with task ID
- Pre-fills input field with current task content
- Submit button to save changes

### static/css/main.css - Styling
```css
body {
     margin: 0;
     font-family: sans-serif;
}
```
- Removes default body margin and sets font to sans-serif

### requirements.txt - Dependencies
Lists all Python packages required for the application:
- `Flask==3.1.3`: Web framework
- `Flask-SQLAlchemy==3.1.1`: Database ORM extension
- `SQLAlchemy==2.0.48`: Database toolkit
- `Jinja2==3.1.6`: Template engine
- `Werkzeug==3.1.6`: WSGI utility library
- Other supporting packages for functionality and deployment

## Features

- **Create Tasks**: Add new todo items via the main form
- **View Tasks**: Display all tasks in a table with creation dates
- **Update Tasks**: Edit existing task content
- **Delete Tasks**: Remove tasks from the list
- **Persistent Storage**: SQLite database stores all data
- **Responsive Design**: Basic responsive layout

## Database Schema

**Todo Table:**
- `id`: Primary key (Integer, Auto-increment)
- `content`: Task description (String, 200 chars max, Required)
- `completed`: Completion status (Integer, Default: 0)
- `date_created`: Creation timestamp (DateTime, Auto-generated)

## Usage

1. **Add Task**: Enter task description in the input field and click "Add Task"
2. **View Tasks**: All tasks are displayed in the main table
3. **Update Task**: Click "Update" next to any task to edit its content
4. **Delete Task**: Click "Delete" next to any task to remove it

## Development Notes

- Application runs in debug mode on port 5001
- Database file is created in the `instance/` directory
- Templates use Jinja2 templating engine
- Basic error handling for database operations
- No user authentication or task completion functionality implemented