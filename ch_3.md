# Chapter 3: Server-Side Web Programming

## 3.1 Introduction to MVC Architecture

**_What is MVC architecture? [2] (2082 Chaitra, Regular - BEI)_**

**_Explain the MVC architecture in web development with a neat diagram. [2] (2082 Chaitra, Regular - BCT)_**

**_Explain Model-View-Controller (MVC) architecture with a labeled diagram. [4] (Model Question)_**

MVC (Model-View-Controller) is a software architectural pattern that separates an application into three interconnected components. Its central principle is the separation of concerns, where each component has a single, well-defined responsibility. This separation makes the codebase easier to develop, test, and maintain. Frontend and backend developers can work in parallel, and individual components can be modified or replaced without affecting the rest of the application.

**Model** represents the application's data and business logic. It is responsible for defining data structures, validating data before it is persisted, performing database queries and updates, and implementing business rules. The Model is entirely independent of the user interface.

**View** is responsible for rendering data for the user. It handles the visual presentation such as generating HTML, applying CSS, and formatting data for display. The View receives data from the Controller and renders it. The View should contain no business logic.

**Controller** acts as an intermediary between the Model and the View. It receives incoming HTTP requests from users, parses and validates user input, calls appropriate Model methods to retrieve or modify data, selects the appropriate View for the response, and returns the final HTTP response.

![MVC Diagram](/images/unit-3/mvc.webp)

**The Request-Response Cycle in MVC:**

1. The user performs an action (clicks a link, submits a form).
2. The browser sends an HTTP request to the server.
3. The server's routing system directs the request to the appropriate Controller.
4. The Controller receives the request and validates the input.
5. The Controller calls the relevant Model methods to retrieve or modify data.
6. The Model performs database operations and applies business rules.
7. The Model returns the processed data to the Controller.
8. The Controller selects the appropriate View.
9. The View receives the data and generates the response (typically HTML).
10. The response is sent back to the user's browser.

| Benefit                    | Description                                                              |
| :------------------------- | :----------------------------------------------------------------------- |
| **Separation of Concerns** | Each component has a single responsibility, producing cleaner code       |
| **Maintainability**        | Changes in one component do not affect the others                        |
| **Testability**            | Each component can be tested independently                               |
| **Parallel Development**   | Frontend and backend developers can work simultaneously                  |
| **Reusability**            | Models and Views can be reused across different parts of the application |
| **Scalability**            | Individual components can be scaled independently                        |

Different web frameworks implement the MVC pattern with varying terminology.

| Framework     | Language   | MVC Implementation           |
| :------------ | :--------- | :--------------------------- |
| Django        | Python     | MTV (Model-Template-View)    |
| Ruby on Rails | Ruby       | Traditional MVC              |
| ASP.NET MVC   | C#         | Traditional MVC              |
| Spring MVC    | Java       | Traditional MVC              |
| Laravel       | PHP        | Traditional MVC              |
| Express.js    | JavaScript | Flexible (can implement MVC) |

---

## 3.2 Role of Backend in Web Applications

The backend (also called the server-side) is the part of a web application that operates on the server and is invisible to the end user. It is responsible for processing user requests, managing databases, executing business logic, authenticating and authorising users, and sending responses to the frontend.

| Frontend                                           | Backend                                                     |
| :------------------------------------------------- | :---------------------------------------------------------- |
| Runs in the user's browser                         | Runs on the web server                                      |
| Uses languages such as HTML, CSS, and JavaScript   | Uses languages such as Python, Java, PHP, Ruby, and Node.js |
| Is visible to the user and enables interaction     | Is hidden from the user                                     |
| Focuses on building the user interface             | Handles data processing and application logic               |
| Includes elements like buttons, forms, and layouts | Includes databases, APIs, and authentication systems        |

**Server Logic:** A server is a computer (or process) that listens continuously for incoming requests on a designated port (e.g., port 80 for HTTP, port 443 for HTTPS). When a request arrives, the server creates a thread or process to handle it, processes the request, generates a response, and sends the response back to the client.

![HTTP](/images/unit-3/http.webp)

**Routing** is the mechanism by which the server determines which code should execute based on the requested URL. It maps URL patterns to specific handler functions. Routes can be static (exact URL match, such as `/about`), dynamic (URLs containing variables, such as `/users/<id>`), or wildcard (catch-all patterns, such as `/blog/*`).

**Business Logic** is the code that implements the rules and operations specific to the application, such as calculating discounts, checking user permissions, validating uniqueness constraints, processing transactions, and generating reports.

**Security Layers:**

- **Authentication** (Who are you?) verifies user identity through login systems, multi-factor authentication, or OAuth/social login.
- **Authorisation** (What can you do?) checks user permissions through role-based access control and resource ownership verification.
- **Input validation** sanitises user input to prevent SQL injection, XSS, and other injection attacks.
- **Data protection** encrypts sensitive data, hashes passwords, uses HTTPS, and implements secure session management.
- **CSRF protection** prevents Cross-Site Request Forgery by requiring CSRF tokens in forms.
- **Rate limiting** prevents brute-force attacks by limiting API requests per user.

---

## 3.3 Backend Web Framework: Django (Overview)

**_Explain Django with its features. [2] (2082 Chaitra, Regular - BEI)_**

Django is a high-level Python web framework designed for the rapid development of secure and maintainable web applications. It follows four core principles:

- **"Batteries included":** Django ships with a comprehensive set of built-in features (authentication, ORM, admin panel, form handling, templating) so that developers do not need to assemble disparate libraries.
- **DRY (Don't Repeat Yourself):** The framework encourages code reuse and discourages redundancy.
- **Rapid development:** Django's conventions and built-in tools dramatically accelerate the development cycle.
- **Security first:** Django provides built-in protection against common web vulnerabilities including SQL injection, XSS, CSRF, and clickjacking.

| Feature                             | Benefit                                      |
| :---------------------------------- | :------------------------------------------- |
| **Built-in Admin Panel**            | Automatic admin interface for managing data  |
| **ORM (Object-Relational Mapping)** | Work with databases using Python, not SQL    |
| **Security**                        | Protection against SQL injection, XSS, CSRF  |
| **Scalability**                     | Powers large sites like Instagram, Pinterest |
| **Large Community**                 | Extensive documentation and packages         |
| **Authentication System**           | Built-in user management                     |

### Django's MTV Pattern

Django implements the MVC pattern using its own terminology: MTV (Model-Template-View).

| MVC        | Django MTV   | Responsibility                      |
| :--------- | :----------- | :---------------------------------- |
| Model      | **Model**    | Data structure and database access  |
| View       | **Template** | HTML presentation and rendering     |
| Controller | **View**     | Business logic and request handling |

In Django, a "View" is a Python function or class that receives an HTTP request and returns an HTTP response (analogous to a Controller in traditional MVC). A "Template" is the HTML file that renders data for the user (analogous to a View in traditional MVC).

![MTV Diagram](/images/unit-3/mtv.webp)

### Setting Up a Django Project

```bash
# Create and enter the project folder
mkdir challenges_project
cd challenges_project

# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate    # macOS/Linux

# Install Django and create the project
pip install django
django-admin startproject challenges_project .
```

The trailing dot (`.`) instructs Django to place the project configuration package and `manage.py` directly in the current directory.

```text
challenges_project/          # Project root
├── venv/                    # Virtual environment
├── manage.py                # Command-line utility for Django
└── challenges_project/      # Project configuration package
    ├── __init__.py
    ├── settings.py          # Project configuration
    ├── urls.py              # Root URL routing
    ├── asgi.py
    └── wsgi.py
```

**Key project files:**

- **`manage.py`** is the command-line utility. Common commands include `runserver`, `makemigrations`, `migrate`, and `createsuperuser`.
- **`settings.py`** contains all project configuration including database settings, installed applications, middleware, template settings, and static file paths.
- **`urls.py`** defines the root URL routing table.

### Django Apps

A Django project is composed of one or more apps. An app is a self-contained module that implements a specific piece of functionality.

```bash
python manage.py startapp challenges
```

```text
challenges/
├── __init__.py
├── admin.py          # Admin panel configuration
├── apps.py           # App configuration metadata
├── models.py         # Database models
├── tests.py          # Unit tests
├── views.py          # View functions/classes
└── migrations/
    └── __init__.py
```

Every app must be registered in `settings.py`:

```python
INSTALLED_APPS = [
    # ... default apps ...
    'challenges',
]
```

---

## 3.4 Handling Requests and Responses

**_Explain how Django handle request and response. [2] (2082 Chaitra, Regular - BCT)_**

Every view function receives a `request` object as its first argument. This object encapsulates all information about the incoming HTTP request:

- `request.method` gives the HTTP method (GET, POST, PUT, DELETE, etc.).
- `request.GET` is a dictionary-like object containing query string parameters.
- `request.POST` is a dictionary-like object containing POST data.
- `request.body` is the raw request body as bytes.
- `request.headers` is a dictionary of HTTP headers.
- `request.user` is the currently authenticated user.
- `request.session` is the session data dictionary.

A single view function can handle different HTTP methods by inspecting `request.method`:

```python
from django.http import HttpResponse

def article_view(request):
    if request.method == 'GET':
        return HttpResponse("Showing articles")
    elif request.method == 'POST':
        return HttpResponse("Creating article")
    elif request.method == 'DELETE':
        return HttpResponse("Deleting article")
```

Query parameters are accessed through `request.GET`:

```python
# URL: /search/?q=python&page=2
def search(request):
    query = request.GET.get('q', '')
    page = request.GET.get('page', '1')
    return HttpResponse(f"Searching: {query}, Page: {page}")
```

For API endpoints, views return JSON data using `JsonResponse`:

```python
from django.http import JsonResponse

def api_articles(request):
    data = {
        'articles': [
            {'id': 1, 'title': 'First'},
            {'id': 2, 'title': 'Second'},
        ],
        'count': 2
    }
    return JsonResponse(data)
```

---

## 3.5 Form Data Handling and Sessions

**_Explain how forms data are handled in Django with suitable example. [5] (2082 Chaitra, Regular - BEI)_**

**_Explain form data handling in Django with suitable example. [4] (2082 Chaitra, Regular - BCT)_**

### HTML Forms and HTTP Methods

HTML forms are the primary mechanism through which users submit data to a web server.

| Method   | Usage                               | Data Location                      |
| :------- | :---------------------------------- | :--------------------------------- |
| **GET**  | Retrieving data, search forms       | URL query string (`?name=value`)   |
| **POST** | Submitting data, creating resources | Request body (hidden from the URL) |

A basic HTML form in Django includes the CSRF token:

```html
<form method="POST" action="/submit/">
  {% csrf_token %}
  <label for="username">Username:</label>
  <input type="text" id="username" name="username" />
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" />
  <button type="submit">Submit</button>
</form>
```

### Processing Form Data

When a form is submitted via POST, the submitted values are available through `request.POST`:

```python
def register(request):
    if request.method == 'POST':
        username = request.POST.get('username')
        email = request.POST.get('email')
        return HttpResponse(f"Welcome, {username}!")
    return render(request, 'register.html')
```

| Method                                 | Description                                              |
| :------------------------------------- | :------------------------------------------------------- |
| `request.POST.get('field')`            | Returns the value, or `None` if missing                  |
| `request.POST.get('field', 'default')` | Returns the value, or the specified default              |
| `request.POST['field']`                | Returns the value; raises `KeyError` if missing          |
| `request.POST.getlist('field')`        | Returns a list of values (for checkboxes, multi-selects) |

### CSRF Protection

Cross-Site Request Forgery (CSRF) is a class of attack in which a malicious website tricks a user's browser into submitting a request to another site where the user is authenticated. Django mitigates CSRF attacks by generating a unique, unpredictable token for each user session:

1. The user requests a page containing a form.
2. Django generates a unique CSRF token and embeds it in the response.
3. The token is included in the form as a hidden input field.
4. When the user submits the form, the token is sent along with the form data.
5. Django validates that the submitted token matches the one stored in the user's session.
6. If the token is invalid or missing, Django returns a `403 Forbidden` response.

The `{% csrf_token %}` template tag must be placed inside every `<form>` element that uses the POST method.

### The Django Forms API

Django provides a Forms API that automates form rendering, validation, and error handling.

```python
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
```

Processing the form in a view:

```python
def contact(request):
    if request.method == 'POST':
        form = ContactForm(request.POST)
        if form.is_valid():
            name = form.cleaned_data['name']
            email = form.cleaned_data['email']
            return HttpResponse("Thank you!")
    else:
        form = ContactForm()
    return render(request, 'contact.html', {'form': form})
```

Rendering the form in a template:

```html
<pre>
<form method="POST" action="{% url 'contact' %}">
  {% csrf_token %}
  {{ form.as_p }}
  <button type="submit">Send</button>
</form>
</pre>
```

Django provides rendering options: `form.as_p` (paragraphs), `form.as_table` (table rows), `form.as_ul` (list items), and manual rendering for full control.

**Common form field types:**

| Field Type     | Description                 | HTML Element              |
| :------------- | :-------------------------- | :------------------------ |
| `CharField`    | Text input                  | `<input type="text">`     |
| `EmailField`   | Email input with validation | `<input type="email">`    |
| `IntegerField` | Integer input               | `<input type="number">`   |
| `BooleanField` | Checkbox                    | `<input type="checkbox">` |
| `ChoiceField`  | Dropdown select             | `<select>`                |
| `FileField`    | File upload                 | `<input type="file">`     |
| `DateField`    | Date input                  | `<input type="date">`     |

### Form Validation

Validation occurs when `form.is_valid()` is called. Django performs validation in three stages.

**Built-in validation** is enforced automatically based on field type and arguments (e.g., `required=True`, `max_length`, `EmailField` format checks).

**Custom field validation** uses a method named `clean_<fieldname>`:

```python
def clean_email(self):
    email = self.cleaned_data['email']
    if not email.endswith('@example.com'):
        raise forms.ValidationError("Only example.com emails are allowed!")
    return email
```

**Cross-field validation** uses the `clean()` method:

```python
def clean(self):
    cleaned_data = super().clean()
    password = cleaned_data.get("password")
    confirm_password = cleaned_data.get("confirm_password")
    if password != confirm_password:
        raise forms.ValidationError("Passwords do not match")
```

### Sessions

**_Write short notes on: Middleware. [2.5] (2082 Chaitra, Regular - BEI)_**

While cookies store data on the client, sessions store data on the server. A session associates a unique identifier (the session ID) with server-side data. The session ID itself is stored in a cookie on the client's browser and is sent with every request.

**How sessions work:**

1. The user makes an initial request to the server.
2. The server creates a unique session ID and stores it in its session backend.
3. The server sends the session ID to the browser in a cookie (typically named `sessionid`).
4. The browser includes the cookie in every subsequent request.
5. The server reads the session ID and retrieves the associated data.

**Using sessions in Django:**

```python
# Store data
request.session['username'] = username

# Retrieve data
username = request.session.get('username', 'Guest')

# Clear all session data
request.session.flush()
```

| Method                                | Description                                 |
| :------------------------------------ | :------------------------------------------ |
| `request.session['key'] = value`      | Store a value in the session                |
| `request.session.get('key')`          | Retrieve a value (returns `None` if absent) |
| `del request.session['key']`          | Delete a specific key                       |
| `request.session.flush()`             | Clear all session data                      |
| `request.session.set_expiry(seconds)` | Set the session expiration time             |

**Cookies vs Sessions:**

| Feature         | Cookies                      | Sessions                   |
| :-------------- | :--------------------------- | :------------------------- |
| **Storage**     | Client (browser)             | Server                     |
| **Size Limit**  | ~4 KB per cookie             | No practical limit         |
| **Security**    | Visible and editable by user | Hidden from user           |
| **Data Access** | Accessible by JavaScript     | Server-side access only    |
| **Use Case**    | Preferences, theme, language | User identity, cart, state |

In practice, sessions and cookies are used together. The session ID is stored in a cookie, while the actual session data resides on the server.

---

## 3.6 Routing, Middleware, Templates

### Routing in Django

**_Write short notes on: Middleware. [2.5] (2082 Chaitra, Regular - BEI)_**

Routing maps incoming URLs to specific Python functions (views) that handle the request and produce a response. Django uses a URL dispatcher defined in `urls.py` files.

**Creating views and URL configurations:**

```python
# challenges/views.py
from django.http import HttpResponse

def index(request):
    return HttpResponse("Welcome to the Challenges App!")
```

```python
# challenges/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

```python
# challenges_project/urls.py (root)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('challenges/', include('challenges.urls')),
]
```

**Dynamic path segments** are captured using angle-bracket syntax:

```python
path('<str:month>/', views.monthly_challenge, name='monthly-challenge'),
```

| Converter | Matches                        | Example           |
| :-------- | :----------------------------- | :---------------- |
| `str`     | Any non-empty string (default) | `<str:month>`     |
| `int`     | Positive integers              | `<int:month>`     |
| `slug`    | Slug strings                   | `<slug:title>`    |
| `uuid`    | UUID strings                   | `<uuid:pk>`       |
| `path`    | Any string, including slashes  | `<path:filepath>` |

**The reverse() function** resolves a URL dynamically from its name:

```python
from django.urls import reverse

redirect_url = reverse('monthly-challenge', args=[redirect_month])
return redirect(redirect_url)
```

### Middleware

Middleware is a layer of software that sits between the incoming HTTP request and the outgoing HTTP response, processing each as it flows through the Django application. Middleware components form a chain. Each request passes through every middleware in order before reaching the view, and each response passes back through the same chain in reverse order.

Each middleware component can inspect or modify an incoming request, inspect or modify an outgoing response, short-circuit the request by returning a response early, or add headers, log information, and handle errors.

| Use Case               | Description                                         |
| :--------------------- | :-------------------------------------------------- |
| **Authentication**     | Verify that the user is logged in                   |
| **Logging**            | Record all requests for debugging and auditing      |
| **Security**           | Add security headers (HSTS, X-Frame-Options)        |
| **CORS**               | Handle cross-origin resource sharing                |
| **Session Management** | Read and write session data                         |
| **Error Handling**     | Catch exceptions and produce custom error responses |

**Django's default middleware stack:**

```python
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]
```

The order of middleware matters. Middleware is processed top-to-bottom for requests and bottom-to-top for responses.

**Creating custom middleware (request timing example):**

```python
import time

def request_timing_middleware(get_response):
    def middleware(request):
        start_time = time.time()
        response = get_response(request)
        duration = time.time() - start_time
        print(f"{request.path} took {duration:.2f} seconds. "
              f"Completed with status {response.status_code}.")
        return response
    return middleware
```

Register it in `settings.py` by adding the dotted path to the `MIDDLEWARE` list.

**Error handling middleware:**

```python
from django.http import JsonResponse

def error_handling_middleware(get_response):
    def middleware(request):
        return get_response(request)

    def process_exception(request, exception):
        if isinstance(exception, PermissionError):
            return JsonResponse(
                {"error": "Forbidden", "detail": str(exception)}, status=403)
        if isinstance(exception, ValueError):
            return JsonResponse(
                {"error": "Bad Request", "detail": str(exception)}, status=400)
        return JsonResponse(
            {"error": "Internal Server Error",
             "detail": "An unexpected error occurred."}, status=500)

    middleware.process_exception = process_exception
    return middleware
```

### Templates

Templating is the process of generating dynamic HTML by combining a template with data from the view. Django Template Language (DTL) provides:

- **Variable interpolation** with `{{ variable }}` to output values.
- **Template tags** with `{% tag %}` for control flow (conditionals, loops).
- **Filters** with `{{ variable|filter }}` to transform data.

**Rendering templates:**

```python
from django.shortcuts import render

def monthly_challenge(request, month):
    challenge_text = monthly_challenges[month.lower()]
    return render(request, "challenges/challenge.html", {
        "text": challenge_text,
        "month_name": month.capitalize()
    })
```

**Common template filters:**

```html
{{ name|upper }}
<!-- JOHN -->
{{ name|title }}
<!-- John Doe -->
{{ text|truncatewords:20 }}
<!-- First 20 words... -->
{{ value|default:"N/A" }}
<!-- Shows "N/A" if empty -->
```

**The for tag** iterates over a sequence:

```html
<ul>
  {% for month in months %}
  <li>{{ forloop.counter }} - {{ month|title }}</li>
  {% endfor %}
</ul>
```

**The url tag** generates URLs dynamically from named URL patterns:

```html
<a href="{% url 'monthly-challenge' month %}">{{ month|title }}</a>
```

**The if tag** provides conditional rendering:

```html
<pre>
{% if text is not None %}
  <h2>{{ text }}</h2>
{% else %}
  <p>No challenge available.</p>
{% endif %}
</pre>
```

**Template inheritance** allows creating a consistent page layout. A base template defines the overall structure with named blocks that child templates override.

```html
<!-- templates/base.html -->
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>{% block page_title %}My Challenges{% endblock page_title %}</title>
  </head>
  <body>
    {% block content %}{% endblock content %}
  </body>
</html>
```

```html
<!-- challenges/templates/challenges/index.html -->
<pre>
{% extends "base.html" %}

{% block page_title %}All Challenges{% endblock page_title %}

{% block content %}
  <ul>
    {% for month in months %}
      <li><a href="{% url 'monthly-challenge' month %}">{{ month|title }}</a></li>
    {% endfor %}
  </ul>
{% endblock content %}
</pre>
```

**The include tag** inserts the content of another template at the point of inclusion, useful for reusable UI components:

```html
{% include "challenges/includes/header.html" %}
```

**Static files** (CSS, JavaScript, images) are loaded with the `{% static %}` tag:

```html
{% load static %}
<link rel="stylesheet" href="{% static 'challenges/css/challenges.css' %}" />
```

---

## 3.7 Overview and Comparison of Backend Frameworks

A web framework is a software library that provides pre-built components for common tasks (routing, database access, authentication), a structure for organising code, tools for handling HTTP requests and responses, database integration, security features, and development utilities.

| Type           | Description                                       | Examples               |
| :------------- | :------------------------------------------------ | :--------------------- |
| **Full-Stack** | Comprehensive, includes ORM, templates, admin     | Django, Rails, Laravel |
| **Micro**      | Minimal core; developers add extensions as needed | Flask, Express.js      |
| **API-First**  | Optimised for building APIs                       | FastAPI, .NET Web API  |

**Django (Python)** is a full-stack framework following the "batteries included" philosophy, best suited for content management systems, e-commerce, and data-driven applications.

**Flask (Python)** is a micro framework with maximum flexibility. It provides Jinja2 templating and Werkzeug WSGI toolkit but does not include an ORM, form validation, or admin panel. These are added through extensions.

**FastAPI (Python)** is an API-first micro framework designed for speed and modern Python features. It supports native async/await, automatic API documentation (Swagger/OpenAPI), and type-hint-based validation.

**ASP.NET Core MVC (C#/.NET)** is a full-stack, cross-platform framework built on .NET Core, best suited for enterprise applications.

**Ruby on Rails (Ruby)** is a full-stack framework following "convention over configuration", best suited for startups and rapid prototyping.

**Spring Boot (Java)** is a full-stack framework that simplifies enterprise Java development, best suited for large-scale systems and microservices.

**Express.js (JavaScript/Node.js)** is a minimalist micro framework for Node.js, best suited for real-time applications and APIs.

| Feature         | Django    | Flask     | FastAPI   | ASP.NET Core   | Rails  | Spring Boot | Express.js |
| :-------------- | :-------- | :-------- | :-------- | :------------- | :----- | :---------- | :--------- |
| **Language**    | Python    | Python    | Python    | C#             | Ruby   | Java        | JavaScript |
| **Type**        | Full      | Micro     | API       | Full           | Full   | Full        | Micro      |
| **ORM**         | Built-in  | Extension | Extension | EF Core        | AR     | JPA         | Extension  |
| **Admin**       | Built-in  | No        | No        | No             | No     | No          | No         |
| **Learning**    | Medium    | Easy      | Easy      | Hard           | Medium | Hard        | Easy       |
| **Performance** | Good      | Good      | Excellent | Excellent      | Fair   | Excellent   | Good       |
| **Async**       | Limited   | Limited   | Native    | Native         | No     | Yes         | Native     |
| **Used By**     | Instagram | Netflix   | Microsoft | Stack Overflow | GitHub | Alibaba     | Netflix    |

---

## 3.8 Database Integration: Relational vs NoSQL, CRUD, ORM

**_Discuss CRUD operations and ORM concepts. [2+2] (2082 Chaitra, Regular - BCT)_**

### Databases

A database is an organised collection of structured data stored electronically. Databases enable applications to store data permanently, retrieve data efficiently, update and delete data, maintain data integrity, and handle concurrent access.

### Relational Databases (SQL)

Relational databases store data in tables consisting of rows and columns. Tables are related through keys (primary keys and foreign keys). They use SQL for data manipulation and are ACID compliant (Atomicity, Consistency, Isolation, Durability).

| Database       | Description                         |
| :------------- | :---------------------------------- |
| **PostgreSQL** | Advanced, open-source, feature-rich |
| **MySQL**      | Popular, fast, widely used          |
| **SQLite**     | Lightweight, file-based, embedded   |
| **Oracle**     | Enterprise, commercial              |
| **SQL Server** | Microsoft, enterprise               |

### NoSQL Databases

NoSQL databases store data in flexible formats other than traditional tables.

| Type              | Description                     | Examples         |
| :---------------- | :------------------------------ | :--------------- |
| **Document**      | Stores JSON-like documents      | MongoDB, CouchDB |
| **Key-Value**     | Simple key-value pairs          | Redis, DynamoDB  |
| **Column-Family** | Columns grouped into families   | Cassandra, HBase |
| **Graph**         | Nodes and edges (relationships) | Neo4j, ArangoDB  |

### Relational vs NoSQL

| Feature            | Relational (SQL)               | NoSQL                              |
| :----------------- | :----------------------------- | :--------------------------------- |
| **Schema**         | Fixed, predefined              | Flexible, dynamic                  |
| **Scaling**        | Vertical (larger server)       | Horizontal (more servers)          |
| **Relationships**  | Strong (foreign keys, joins)   | Weak or embedded                   |
| **Query Language** | SQL                            | Varies (e.g., MongoDB uses JSON)   |
| **Transactions**   | ACID compliant                 | Often eventually consistent        |
| **Best For**       | Structured data, relationships | Flexibility, large-scale workloads |

### CRUD Operations

CRUD represents the four basic operations for persistent storage:

| Operation  | Description          | SQL Command | HTTP Method |
| :--------- | :------------------- | :---------- | :---------- |
| **C**reate | Add new data         | INSERT      | POST        |
| **R**ead   | Retrieve data        | SELECT      | GET         |
| **U**pdate | Modify existing data | UPDATE      | PUT/PATCH   |
| **D**elete | Remove data          | DELETE      | DELETE      |

### Object-Relational Mapping (ORM)

ORM is a programming technique that provides a bridge between a relational database and an object-oriented programming language. Instead of writing raw SQL queries, developers interact with the database through Python objects and methods. The ORM translates these operations into SQL automatically. ORM-generated queries are database-agnostic and provide built-in protection against SQL injection.

![Class to Table Mapping](/images/unit-3/class-to-table-mapping.webp)

### Django ORM

Models are defined as Python classes inheriting from `django.db.models.Model`. Each class maps to a database table, and each class attribute maps to a table column.

```python
from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=50)
    rating = models.IntegerField()
```

Django automatically adds an `id` field as the primary key. This is equivalent to:

```sql
CREATE TABLE book_outlet_book (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title VARCHAR(50) NOT NULL,
    rating INTEGER NOT NULL
);
```

**Common model field types:**

| Field Type        | Description                      | Example                               |
| :---------------- | :------------------------------- | :------------------------------------ |
| `CharField`       | Short text (requires max_length) | `name = CharField(max_length=100)`    |
| `TextField`       | Long text                        | `bio = TextField()`                   |
| `IntegerField`    | Integer numbers                  | `age = IntegerField()`                |
| `FloatField`      | Decimal numbers                  | `price = FloatField()`                |
| `BooleanField`    | True/False values                | `active = BooleanField(default=True)` |
| `DateField`       | Date only                        | `birth_date = DateField()`            |
| `DateTimeField`   | Date and time                    | `created_at = DateTimeField()`        |
| `EmailField`      | Email with validation            | `email = EmailField()`                |
| `ForeignKey`      | Many-to-one relationship         | `author = ForeignKey(Author)`         |
| `ManyToManyField` | Many-to-many relationship        | `tags = ManyToManyField(Tag)`         |

**Common field options:**

| Option         | Description                                                 |
| :------------- | :---------------------------------------------------------- |
| `max_length`   | Maximum character length (required for CharField)           |
| `default`      | Default value when none is provided                         |
| `null=True`    | Allow NULL values in the database                           |
| `blank=True`   | Allow empty values in forms                                 |
| `unique=True`  | Enforce unique values across all rows                       |
| `auto_now_add` | Automatically set to the current timestamp on creation      |
| `auto_now`     | Automatically update to the current timestamp on every save |

### Migrations

After defining or modifying models, the changes must be propagated to the database:

```bash
python manage.py makemigrations   # Generate migration files
python manage.py migrate          # Apply migrations to the database
```

### CRUD Operations via Django Shell

```python
from book_outlet.models import Book

# CREATE
harry_potter = Book(title="Harry Potter", rating=5)
harry_potter.save()
# Or using create() shortcut
Book.objects.create(title="Lord of the Rings", rating=4)

# READ
Book.objects.all()

# UPDATE
harry_potter.author = "J.K. Rowling"
harry_potter.save()

# DELETE
book = Book.objects.all()[0]
book.delete()
```

**Querying data:**

| Method       | Description                                                              |
| :----------- | :----------------------------------------------------------------------- |
| `all()`      | Returns all records                                                      |
| `get()`      | Returns a single record (raises error if not found or if multiple exist) |
| `filter()`   | Returns records matching the specified conditions                        |
| `exclude()`  | Returns records NOT matching the conditions                              |
| `order_by()` | Sorts records by the specified field(s)                                  |
| `first()`    | Returns the first record                                                 |
| `count()`    | Returns the number of records                                            |
| `exists()`   | Returns `True` if records exist                                          |

**Field lookups** enable comparison operators using double underscores:

```python
Book.objects.filter(rating__lt=3)
Book.objects.filter(title__contains="Story")
```

| Lookup      | Description               | Example                             |
| :---------- | :------------------------ | :---------------------------------- |
| `exact`     | Exact match               | `filter(name__exact='John')`        |
| `icontains` | Case-insensitive contains | `filter(title__icontains='python')` |
| `gt`        | Greater than              | `filter(age__gt=18)`                |
| `lt`        | Less than                 | `filter(price__lt=100)`             |
| `in`        | In a list of values       | `filter(id__in=[1, 2, 3])`          |

**Q objects** enable OR queries:

```python
from django.db.models import Q

Book.objects.filter(Q(rating__lt=3) | Q(is_bestselling=True))
```

**Aggregation:**

```python
from django.db.models import Avg, Count

Book.objects.aggregate(Avg('rating'))    # {'rating__avg': 3.0}
Book.objects.aggregate(total=Count('id'))  # {'total': 4}
```

---

## 3.9 Authentication and Authorization

**_What is authentication and authorization? Explain. [3] (2082 Chaitra, Regular - BEI)_**

| Concept            | Question           | Purpose                          |
| :----------------- | :----------------- | :------------------------------- |
| **Authentication** | "Who are you?"     | Verify the user's identity       |
| **Authorisation**  | "What can you do?" | Determine the user's permissions |

Authentication must occur before authorisation. A user's identity must be established before the system can determine what actions they are permitted to perform.

### The Authentication Flow

1. The user submits credentials (username and password) via a login form.
2. The server verifies the credentials against the database.
3. If valid, the server creates a session and stores the user's identity. If invalid, the server returns an error message.
4. The session ID is sent to the client as a cookie.
5. The client includes the session cookie in all subsequent requests.
6. The server verifies the session on each request to confirm the user's identity.

### Cookies

HTTP is a stateless protocol. Cookies provide one mechanism for maintaining state across requests. A cookie is a small piece of data (up to approximately 4 KB) that the server sends to the client's browser. The browser stores the cookie and automatically includes it in every subsequent request to the same domain.

| Attribute    | Description                                                        |
| :----------- | :----------------------------------------------------------------- |
| `name=value` | The key-value data stored in the cookie                            |
| `Expires`    | The date and time at which the cookie expires                      |
| `Max-Age`    | The cookie's lifetime in seconds                                   |
| `Secure`     | Restricts transmission to HTTPS connections only                   |
| `HttpOnly`   | Prevents JavaScript from accessing the cookie (mitigates XSS)      |
| `SameSite`   | Controls cross-site request behaviour (`Strict`, `Lax`, or `None`) |

**Working with cookies in Django:**

```python
# Setting a cookie
response = HttpResponse("Cookie Set!")
response.set_cookie('user', 'John Doe', max_age=86400 * 30)

# Accessing a cookie
user = request.COOKIES.get('user')

# Deleting a cookie
response.delete_cookie('user')
```

### Implementing Login with Sessions

```python
from django.shortcuts import render, redirect
from django.contrib.auth.hashers import check_password
from .models import Student

def student_login(request):
    if request.method == 'POST':
        username = request.POST.get('username')
        password = request.POST.get('password')
        try:
            student = Student.objects.get(username=username)
            if check_password(password, student.password):
                request.session['student_id'] = student.id
                request.session['student_name'] = student.name
                return redirect('dashboard')
            else:
                return render(request, 'myauthapp/login.html', {
                    'error': 'Invalid username/password'
                })
        except Student.DoesNotExist:
            return render(request, 'myauthapp/login.html', {
                'error': 'Invalid username/password'
            })
    return render(request, 'myauthapp/login.html')

def dashboard(request):
    if 'student_id' not in request.session:
        return redirect('login')
    student_name = request.session.get('student_name')
    return render(request, 'myauthapp/dashboard.html', {'name': student_name})

def logout(request):
    request.session.flush()
    return redirect('login')
```

Passwords must never be stored in plain text. They should always be hashed using `make_password()` before being saved, and verified using `check_password()`.

### JSON Web Tokens (JWT)

JWT is a token-based authentication mechanism. Instead of storing session data on the server, the server issues a signed token that the client stores and sends with each request. The server verifies the token's signature to authenticate the user. JWT is commonly used in stateless APIs and single-page applications.

---

## 3.10 Middleware for Logging, Error Handling, Security

**_Write short notes on: Middleware. [2.5] (2082 Chaitra, Regular - BEI)_**

Middleware is covered in detail in Section 3.6. The key additional concepts for this topic are security-focused middleware.

**Django's SecurityMiddleware** adds security headers and can redirect HTTP to HTTPS. **CsrfViewMiddleware** validates CSRF tokens on POST requests. **XFrameOptionsMiddleware** adds X-Frame-Options header to prevent clickjacking.

**Custom logging middleware** records all requests for debugging and auditing:

```python
import time

def request_timing_middleware(get_response):
    def middleware(request):
        start_time = time.time()
        response = get_response(request)
        duration = time.time() - start_time
        print(f"{request.path} took {duration:.2f} seconds. "
              f"Completed with status {response.status_code}.")
        return response
    return middleware
```

**Custom error handling middleware** catches exceptions and returns structured JSON error responses:

```python
from django.http import JsonResponse

def error_handling_middleware(get_response):
    def middleware(request):
        return get_response(request)

    def process_exception(request, exception):
        if isinstance(exception, PermissionError):
            return JsonResponse(
                {"error": "Forbidden", "detail": str(exception)}, status=403)
        if isinstance(exception, FileNotFoundError):
            return JsonResponse(
                {"error": "Not Found", "detail": str(exception)}, status=404)
        return JsonResponse(
            {"error": "Internal Server Error",
             "detail": "An unexpected error occurred."}, status=500)

    middleware.process_exception = process_exception
    return middleware
```

---

## 3.11 Common Web Security Vulnerabilities

**_Explain about common vulnerabilities in web applications. [3] (2082 Chaitra, Regular - BEI)_**

**_Explain Cross-Site Scripting (XSS), SQL injection and Cross-Site Request Forgery (CSRF), and illustrate each with an example. [2+2+2] (2082 Chaitra, Regular - BCT)_**

**_Explain SQL Injection, XSS, and CSRF with examples. [4] (Model Question)_**

### Cross-Site Scripting (XSS)

XSS is a security vulnerability that allows attackers to inject malicious scripts into web pages viewed by other users. When a victim visits the compromised page, the injected script executes in their browser with the same privileges as legitimate scripts, potentially stealing cookies, session tokens, or other sensitive data.

Django's template engine auto-escapes variables by default, which prevents XSS. Using the `|safe` filter disables this protection. If an attacker submits `<script>alert(document.cookie)</script>` as input and it is rendered with `|safe`, the script executes in every user's browser. Django's default auto-escaping converts `<script>` tags into harmless `&lt;script&gt;` entities.

### SQL Injection

SQL injection exploits applications which construct SQL queries using unsanitised user input. It allows attackers to read, modify, or delete data in the database.

A vulnerable view constructs a SQL query using string interpolation:

```python
sql = f"""INSERT INTO notes_note (title, description)
VALUES ('{title}', '{desc}');"""
```

An attacker entering `'); DELETE FROM notes_note; --` as input causes the server to execute an unintended DELETE statement. The correct prevention is to always use Django's ORM (`Note.objects.create(...)`) or parameterised queries.

### Cross-Site Request Forgery (CSRF)

CSRF is an attack that forces authenticated users to submit unwanted requests. It exploits the browser's automatic cookie-sending behaviour.

An attacker creates a malicious page with a hidden form that auto-submits to the target application:

```html
<form
  id="evilForm"
  action="http://127.0.0.1:8000/notes/add/"
  method="POST"
  style="display:none"
>
  <input type="text" name="title" value="I was hacked!" />
  <input
    type="text"
    name="description"
    value="Attacker added this note using CSRF!"
  />
</form>
<script>
  window.onload = function () {
    document.getElementById("evilForm").submit();
  };
</script>
```

When an authenticated victim visits this page, the browser includes the session cookie, and the server processes the request as legitimate. Django's CSRF middleware blocks this by requiring a valid CSRF token with every POST request. Never disable CSRF protection by using `@csrf_exempt` on views that process state-changing requests.

---

## 3.12 Django Admin Interface

Django includes a built-in administration interface that provides a web-based GUI for managing application data.

```bash
python manage.py createsuperuser
```

Register models in `admin.py`:

```python
from django.contrib import admin
from .models import Book

class BookAdmin(admin.ModelAdmin):
    list_filter = ("author", "rating",)
    list_display = ("title", "author",)
    search_fields = ['title',]

admin.site.register(Book, BookAdmin)
```

Navigate to `http://127.0.0.1:8000/admin/` to access the admin panel.

---

## 3.13 Testing

### Unit Testing

Unit testing verifies that individual functions or methods work correctly in isolation. Django includes a test framework built on Python's `unittest` module.

```python
from django.test import TestCase
from .utils import add

class AddFunctionTestCase(TestCase):
    def test_add(self):
        self.assertEqual(add(2, 3), 5)
```

### Integration Testing

Integration testing verifies that multiple components (URLs, views, models, templates) work together correctly. Django's test client allows testing views without starting a web server.

```python
class HomePageTestCase(TestCase):
    def test_home_page_contains_homepage_text(self):
        response = self.client.get(reverse('notes:index'))
        self.assertEqual(response.status_code, 200)
        self.assertContains(response, 'Homepage')

class NotesTestCase(TestCase):
    def test_notes_can_be_created(self):
        response = self.client.post(reverse('notes:add'), {
            'title': 'Django Course1',
            'description': 'Complete course with urls, templates, models, etc'
        })
        self.assertEqual(response.status_code, 302)
```

Run tests with `python manage.py test`.

### UI Testing with Selenium

Selenium is a browser automation framework that enables tests interacting with a web application through a real browser. Unlike Django's test client, Selenium tests execute JavaScript, render the DOM, and simulate user interactions.

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

def test_notes_can_be_created():
    driver = webdriver.Chrome()
    driver.get('http://127.0.0.1:8000/notes/add/')
    driver.find_element(By.NAME, 'title').send_keys('Django Course')
    driver.find_element(By.NAME, 'description').send_keys(
        'Complete course with urls, templates, models, etc')
    driver.find_element(By.NAME, 'submit').click()
    title = driver.find_element(By.TAG_NAME, 'td').text
    assert 'Django Course' in title
    driver.quit()
```

---

## 3.14 Complete Django Request-Response Cycle

**_Write a Django flow for: URL routing, View handling form data, Template rendering, Session storage. Design the complete request to response cycle using a block diagram. [8] (Model Question)_**

The complete Django request-response cycle works as follows:

1. **Client sends HTTP request** to the server (e.g., user submits a form or clicks a link).
2. **Middleware processes the request** in order (security checks, session loading, CSRF validation).
3. **URL dispatcher** matches the URL pattern to a view function using `urls.py`.
4. **View function** receives the `request` object, processes form data via `request.POST` or `request.GET`, interacts with models for database operations, and stores/retrieves session data via `request.session`.
5. **Model** performs database queries and applies business rules.
6. **Template** receives context data from the view and renders HTML using DTL.
7. **Middleware processes the response** in reverse order (adding headers, compressing).
8. **HTTP response** is sent back to the client.

**URL Routing** maps URL patterns to view functions:

```python
urlpatterns = [
    path('register/', views.registration_form, name='form'),
]
```

**View handling form data** processes the submitted data:

```python
def registration_form(request):
    if request.method == 'POST':
        form = RegistrationForm(request.POST, request.FILES)
        if form.is_valid():
            # Save to database, set session, redirect
            request.session['user_id'] = user.id
            return redirect('dashboard')
    else:
        form = RegistrationForm()
    return render(request, 'registration/form.html', {'form': form})
```

**Template rendering** combines the HTML structure with data:

```html
<pre>
{% extends "base.html" %}
{% block content %}
  <form method="POST">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Submit</button>
  </form>
{% endblock %}
</pre>
```

**Session storage** maintains state across requests:

```python
request.session['user_id'] = user.id        # Store
user_id = request.session.get('user_id')    # Retrieve
request.session.flush()                      # Clear
```
