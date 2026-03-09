# Chapter 3: Server-Side Programming with Django

## 3.1 The MVC Architectural Pattern

### 3.1.1 Introduction to MVC

MVC (Model-View-Controller) is a software architectural pattern that separates an application into three interconnected components. Originally developed for desktop graphical user interfaces, MVC has become the foundational pattern for most modern web frameworks. Its central principle is the separation of concerns: each component has a single, well-defined responsibility and should not interfere with the responsibilities of the others.

This separation yields several practical benefits: the codebase becomes easier to develop, test, and maintain; frontend and backend developers can work in parallel; individual components can be modified or replaced without affecting the rest of the application; and each component can be tested independently.

### 3.1.2 Model — The Data Layer

The Model represents the application's data and business logic. It is responsible for defining data structures (tables, fields, relationships), validating data before it is persisted, performing database queries and updates, implementing business rules (calculations, constraints, workflows), and notifying other components when data changes.

The Model is entirely independent of the user interface. It does not know or care how data will be displayed—it focuses solely on data management.

### 3.1.3 View — The Presentation Layer

The View is responsible for rendering data for the user. It handles the visual presentation: generating HTML, applying CSS, formatting data for display, and producing responses in various formats (HTML, JSON, XML). The View receives data from the Controller and renders it. Critically, the View should contain no business logic—it should only display, never process data.

### 3.1.4 Controller — The Logic Layer

The Controller acts as an intermediary between the Model and the View. It receives incoming HTTP requests from users, parses and validates user input, calls appropriate Model methods to retrieve or modify data, selects the appropriate View for the response, and returns the final HTTP response.

The Controller is the "traffic controller" of the application, directing the flow of data between the Model and the View.

![MVC Diagram](/images/unit-3/mvc.webp)

_Figure 3.1: The MVC architectural pattern showing the interaction between Model, View, and Controller._

### 3.1.5 The Request-Response Cycle in MVC

The following sequence describes how a typical request is processed in an MVC application:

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
11. The browser renders the page for the user.

### 3.1.6 Benefits of MVC

_Table 3.1: Benefits of the MVC architectural pattern._

| Benefit                    | Description                                                              |
| :------------------------- | :----------------------------------------------------------------------- |
| **Separation of Concerns** | Each component has a single responsibility, producing cleaner code       |
| **Maintainability**        | Changes in one component do not affect the others                        |
| **Testability**            | Each component can be tested independently                               |
| **Parallel Development**   | Frontend and backend developers can work simultaneously                  |
| **Reusability**            | Models and Views can be reused across different parts of the application |
| **Scalability**            | Individual components can be scaled independently                        |
| **Code Organisation**      | A clear structure makes the codebase easier to navigate                  |

### 3.1.7 MVC Implementations Across Frameworks

Different web frameworks implement the MVC pattern with varying terminology, but the core principle of separation of concerns remains consistent.

_Table 3.2: MVC implementations in popular web frameworks._

| Framework     | Language   | MVC Implementation           |
| :------------ | :--------- | :--------------------------- |
| Django        | Python     | MTV (Model-Template-View)    |
| Ruby on Rails | Ruby       | Traditional MVC              |
| ASP.NET MVC   | C#         | Traditional MVC              |
| Spring MVC    | Java       | Traditional MVC              |
| Laravel       | PHP        | Traditional MVC              |
| Express.js    | JavaScript | Flexible (can implement MVC) |

---

## 3.2 The Role of the Backend

### 3.2.1 What Is the Backend?

The backend (also called the server-side) is the part of a web application that operates on the server and is invisible to the end user. It is responsible for processing user requests, managing databases, executing business logic, authenticating and authorising users, and sending responses to the frontend.

While the frontend is what users interact with—buttons, forms, visual layout—the backend is what makes everything function behind the scenes.

### 3.2.2 Frontend versus Backend

_Table 3.3: Comparison of frontend and backend responsibilities._

| Frontend                                           | Backend                                                     |
| :------------------------------------------------- | :---------------------------------------------------------- |
| Runs in the user's browser                         | Runs on the web server                                      |
| Uses languages such as HTML, CSS, and JavaScript   | Uses languages such as Python, Java, PHP, Ruby, and Node.js |
| Is visible to the user and enables interaction     | Is hidden from the user                                     |
| Focuses on building the user interface             | Handles data processing and application logic               |
| Includes elements like buttons, forms, and layouts | Includes databases, APIs, and authentication systems        |

### 3.2.3 Core Responsibilities of the Backend

**Server Logic:** A server is a computer (or process) that listens continuously for incoming requests on a designated port (e.g., port 80 for HTTP, port 443 for HTTPS). When a request arrives, the server creates a thread or process to handle it, processes the request, generates a response, and sends the response back to the client.

![HTTP](/images/unit-3/http.webp)

_Figure 3.2: HTTP request-response communication between client and server._

**Routing:** Routing is the mechanism by which the server determines which code should execute based on the requested URL. It maps URL patterns to specific handler functions:

- `/home` → display the homepage
- `/products` → display the product list
- `/products/123` → display the product with ID 123
- `/api/users` → return user data as JSON

Routes can be static (exact URL match, such as `/about`), dynamic (URLs containing variables, such as `/users/<id>`), or wildcard (catch-all patterns, such as `/blog/*`). URL parameters may appear as path parameters (`/users/123`) or query parameters (`/search?q=python&page=2`).

**Business Logic:** Business logic is the code that implements the rules and operations specific to the application. Examples include calculating discounts and totals, checking user permissions, validating uniqueness constraints, processing transactions, and generating reports. Business logic should be separated from the presentation layer, testable in isolation, reusable across interfaces, and robust in handling edge cases.

### 3.2.4 Security Layers

Security is critical for backend applications. Multiple layers of defence protect the application and its users:

- **Authentication** (Who are you?) — Verifying user identity through login systems, multi-factor authentication, or OAuth/social login.
- **Authorisation** (What can you do?) — Checking user permissions through role-based access control (e.g., Admin, User, Guest) and resource ownership verification.
- **Input validation** — Sanitising user input to prevent SQL injection, Cross-Site Scripting (XSS), and other injection attacks.
- **Data protection** — Encrypting sensitive data, hashing passwords (never storing plain text), using HTTPS for data in transit, and implementing secure session management.
- **CSRF protection** — Preventing Cross-Site Request Forgery by requiring CSRF tokens in forms.
- **Rate limiting** — Preventing brute-force attacks and abuse by limiting API requests per user.

---

## 3.3 Introduction to Django

### 3.3.1 What Is Django?

Django is a high-level Python web framework designed for the rapid development of secure and maintainable web applications. It follows four core principles:

- **"Batteries included"** — Django ships with a comprehensive set of built-in features (authentication, ORM, admin panel, form handling, templating) so that developers do not need to assemble disparate libraries.
- **DRY (Don't Repeat Yourself)** — The framework encourages code reuse and discourages redundancy.
- **Rapid development** — Django's conventions and built-in tools dramatically accelerate the development cycle.
- **Security first** — Django provides built-in protection against common web vulnerabilities including SQL injection, XSS, CSRF, and clickjacking.

_Table 3.4: Key features of Django and their benefits._

| Feature                             | Benefit                                      |
| :---------------------------------- | :------------------------------------------- |
| **Built-in Admin Panel**            | Automatic admin interface for managing data  |
| **ORM (Object-Relational Mapping)** | Work with databases using Python, not SQL    |
| **Security**                        | Protection against SQL injection, XSS, CSRF  |
| **Scalability**                     | Powers large sites like Instagram, Pinterest |
| **Large Community**                 | Extensive documentation and packages         |
| **Authentication System**           | Built-in user management                     |

### 3.3.2 The MTV Pattern — Django's Interpretation of MVC

Django implements the MVC pattern using its own terminology: MTV (Model-Template-View). The correspondence between the two naming conventions is as follows:

_Table 3.5: Mapping between MVC and Django's MTV pattern._

| MVC        | Django MTV   | Responsibility                      |
| :--------- | :----------- | :---------------------------------- |
| Model      | **Model**    | Data structure and database access  |
| View       | **Template** | HTML presentation and rendering     |
| Controller | **View**     | Business logic and request handling |

In Django, a "View" is a Python function or class that receives an HTTP request and returns an HTTP response (analogous to a Controller in traditional MVC). A "Template" is the HTML file that renders data for the user (analogous to a View in traditional MVC).

![MTV Diagram](/images/unit-3/mtv.webp)

_Figure 3.3: Django's MTV (Model-Template-View) pattern._

### 3.3.3 Setting Up a Django Development Environment

The recommended workflow for setting up a Django project involves creating an isolated Python virtual environment, installing Django within it, and initialising the project in the current directory using the `.` (dot) syntax. This approach keeps the project directory structure clean and avoids creating a redundant nested folder.

**Step 1: Install Python**

```bash
# Verify Python installation
python --version
# or
python3 --version
```

_Listing 3.1: Verifying the Python installation._

**Step 2: Create a Project Directory and Virtual Environment**

A virtual environment isolates the project's Python dependencies from the system-wide Python installation, preventing version conflicts between different projects.

```bash
# Create and enter the project folder
mkdir challenges_project
cd challenges_project

# Create a virtual environment named 'venv'
python -m venv venv

# Activate the virtual environment
# Windows (Command Prompt):
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
```

_Listing 3.2: Creating and activating a Python virtual environment._

When the virtual environment is active, the terminal prompt is prefixed with `(venv)`, indicating that all subsequent Python and pip commands operate within the isolated environment.

**Step 3: Install Django**

```bash
pip install django
# Verify the Django version
django-admin --version
```

_Listing 3.3: Installing Django within the virtual environment._

**Step 4: Create a Django Project in the Current Directory**

```bash
# Create the project in the current directory (note the trailing dot)
django-admin startproject challenges_project .
```

_Listing 3.4: Creating a Django project in the current directory._

The trailing dot (`.`) instructs Django to place the project configuration package and `manage.py` directly in the current directory, rather than creating a redundant parent folder. The resulting directory structure is as follows:

```text
challenges_project/          # Project root (created manually)
│
├── venv/                    # Virtual environment (not part of Django)
├── manage.py                # Command-line utility for Django
│
└── challenges_project/      # Project configuration package
    ├── __init__.py          # Makes this directory a Python package
    ├── settings.py          # Project configuration
    ├── urls.py              # Root URL routing
    ├── asgi.py              # ASGI configuration (async deployment)
    └── wsgi.py              # WSGI configuration (standard deployment)
```

_Listing 3.5: Directory structure of a newly created Django project with a virtual environment._

### 3.3.4 Key Project Files

**`manage.py`** is the command-line utility for interacting with the Django project. Common commands include:

```bash
python manage.py runserver        # Start the development server
python manage.py makemigrations   # Generate migration files from model changes
python manage.py migrate          # Apply migrations to the database
python manage.py createsuperuser  # Create an admin superuser
```

_Listing 3.6: Frequently used manage.py commands._

**`settings.py`** contains all project configuration, including database settings, the list of installed applications, middleware configuration, template engine settings, static file paths, and security settings.

**`urls.py`** (at the project level) defines the root URL routing table, mapping URL patterns to view functions or to application-level URL configurations.

### 3.3.5 Setting Up the IDE

The following Visual Studio Code extensions are recommended for Django development:

1. **Python** — Core Python language support (IntelliSense, debugging, linting).
2. **Pylance** — Fast, feature-rich Python language server providing type checking and auto-completion.
3. **autopep8** — Automatic Python code formatting according to PEP 8 style guidelines.
4. **Django** — Syntax highlighting for Django template files.
5. **SQLite Viewer** — Visual browser for SQLite database files (Django's default database).

After installing the extensions, configure the Python interpreter to use the project's virtual environment:

```json
// .vscode/settings.json
{
  "python.pythonPath": "venv/Scripts/python",
  "python.languageServer": "Pylance"
}
```

_Listing 3.7: VS Code workspace configuration for Django development._

**Installing djlint.** The `djlint` tool provides linting and formatting for Django HTML templates:

```bash
pip install djlint
```

_Listing 3.8: Installing djlint for Django template formatting._

Configure djlint as the default formatter for Django HTML files in the VS Code workspace:

```json
// .vscode/settings.json
{
  "emmet.includeLanguages": {
    "django-html": "html"
  },
  "[html][django-html]": {
    "editor.defaultFormatter": "monosans.djlint"
  }
}
```

_Listing 3.9: Configuring djlint as the Django HTML formatter in VS Code._

### 3.3.6 Starting the Development Server

```bash
# Start the development server (default port 8000)
python manage.py runserver

# The server is accessible at http://127.0.0.1:8000/
# Press Ctrl+C to stop the server

# Start on a custom port
python manage.py runserver 8080
```

_Listing 3.10: Starting the Django development server._

When the server starts successfully, the terminal displays output similar to:

```text
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 18 unapplied migration(s). Your project may not work properly until
you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
March 09, 2026 - 12:00:00
Django version 5.1, using settings 'challenges_project.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

_Listing 3.11: Terminal output when starting the Django development server for the first time._

Navigating to `http://127.0.0.1:8000/` in a browser displays Django's default welcome page, confirming that the project is configured correctly. The migration warning can be resolved by running `python manage.py migrate`.

### 3.3.7 Django Apps

A Django project is composed of one or more apps. An app is a self-contained module that implements a specific piece of functionality (e.g., a blog, user authentication, an e-commerce catalogue). This modular design promotes code reuse—an app developed for one project can be installed in another.

**The distinction between a project and an app:**

- A project represents the entire web application and its configuration (settings, root URLs, deployment configuration).
- An app represents a specific feature or functional module within the project.

**Creating an app:**

```bash
python manage.py startapp challenges
```

_Listing 3.12: Creating a Django app._

This command generates the following directory structure:

```text
challenges/
├── __init__.py       # Makes this directory a Python package
├── admin.py          # Admin panel configuration
├── apps.py           # App configuration metadata
├── models.py         # Database models
├── tests.py          # Unit tests
├── views.py          # View functions/classes
└── migrations/       # Database migration files
    └── __init__.py
```

_Listing 3.13: Directory structure of a newly created Django app._

**Registering the app.** Every app must be registered in the project's `settings.py` file by adding it to the `INSTALLED_APPS` list:

```python
# challenges_project/settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'challenges',  # Register the custom app
]
```

_Listing 3.14: Registering a custom app in settings.py._

**Complete project structure with an app:**

```text
challenges_project/              # Project root
│
├── venv/                        # Virtual environment
├── manage.py                    # Command-line utility
│
├── challenges_project/          # Project configuration package
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py                  # Root URL routing
│   ├── asgi.py
│   └── wsgi.py
│
└── challenges/                  # Application package
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── views.py
    ├── urls.py                  # App-level URL routing (created manually)
    ├── tests.py
    └── migrations/
        └── __init__.py
```

_Listing 3.15: Complete project structure with one registered app._

---

## 3.4 URLs and Views

### 3.4.1 Routing in Django

Routing is the mechanism that maps incoming URLs to specific Python functions (views) that handle the request and produce a response. Django uses a URL dispatcher defined in `urls.py` files. The matching process works as follows:

1. A request arrives with a URL (e.g., `/challenges/january/`).
2. Django checks URL patterns in order, from top to bottom.
3. The first matching pattern wins.
4. The associated view function is called with the request object.
5. The view returns an HTTP response.

URLs map web addresses to views. Views are Python functions (or classes) that receive a web request and return a web response. Views contain the logic that processes requests.

### 3.4.2 The Request Object

Every view function receives a `request` object as its first argument. This object encapsulates all information about the incoming HTTP request:

- `request.method` — The HTTP method (GET, POST, PUT, DELETE, etc.).
- `request.GET` — A dictionary-like object containing query string parameters.
- `request.POST` — A dictionary-like object containing POST data.
- `request.body` — The raw request body as bytes.
- `request.headers` — A dictionary of HTTP headers.
- `request.user` — The currently authenticated user.
- `request.session` — The session data dictionary.

### 3.4.3 Handling HTTP Methods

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

_Listing 3.16: Handling multiple HTTP methods in a single view._

### 3.4.4 Query Parameters

Query parameters from the URL's query string are accessed through `request.GET`:

```python
# URL: /search/?q=python&page=2

def search(request):
    query = request.GET.get('q', '')        # 'python'
    page = request.GET.get('page', '1')     # '2'
    return HttpResponse(f"Searching: {query}, Page: {page}")
```

_Listing 3.17: Accessing query parameters from the request._

### 3.4.5 Creating Views and URL Configurations

The following walkthrough demonstrates the creation of views and URL patterns for a "Monthly Challenges" application.

**Step 1: Create the view function** in the app's `views.py`:

```python
# challenges/views.py
from django.http import HttpResponse

def index(request):
    return HttpResponse("Welcome to the Challenges App!")
```

_Listing 3.18: A simple view function returning an HTTP response._

**Step 2: Create app-level URL configuration.** Create a new file `challenges/urls.py` (this file is not generated automatically):

```python
# challenges/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
```

_Listing 3.19: App-level URL configuration._

**Step 3: Include the app URLs in the project's root URL configuration:**

```python
# challenges_project/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('challenges/', include('challenges.urls')),
]
```

_Listing 3.20: Including app-level URLs in the root URL configuration._

With this configuration, navigating to `http://127.0.0.1:8000/challenges/` invokes the `index` view.

### 3.4.6 Adding Multiple Views

Additional views are defined in `views.py` and mapped to URL patterns in the app's `urls.py`:

```python
# challenges/views.py
def january(request):
    return HttpResponse("January Challenge: Exercise daily!")

def february(request):
    return HttpResponse("February Challenge: Read a book!")
```

```python
# challenges/urls.py
urlpatterns = [
    path('', views.index, name='index'),
    path('january/', views.january, name='january'),
    path('february/', views.february, name='february'),
]
```

_Listing 3.21: Multiple views and their corresponding URL patterns._

### 3.4.7 Dynamic Path Segments and Path Converters

Django supports dynamic URL segments using angle-bracket syntax. The captured value is passed as a keyword argument to the view function:

```python
# challenges/urls.py
urlpatterns = [
    path('<month>/', views.monthly_challenge, name='monthly-challenge'),
]

# challenges/views.py
def monthly_challenge(request, month):
    return HttpResponse(f"Challenge for {month}")
```

_Listing 3.22: Dynamic path segment capturing a string parameter._

**Path converters** constrain the type of value that a dynamic segment will match:

_Table 3.6: Django path converters._

| Converter | Matches                                               | Example           |
| :-------- | :---------------------------------------------------- | :---------------- |
| `str`     | Any non-empty string (default)                        | `<str:month>`     |
| `int`     | Positive integers                                     | `<int:month>`     |
| `slug`    | Slug strings (letters, numbers, hyphens, underscores) | `<slug:title>`    |
| `uuid`    | UUID strings                                          | `<uuid:pk>`       |
| `path`    | Any string, including forward slashes                 | `<path:filepath>` |

```python
path('<str:month>/', views.monthly_challenge),
path('<int:month>/', views.monthly_challenge_by_number),
path('<slug:title>/', views.post_detail),
```

_Listing 3.23: URL patterns using path converters._

### 3.4.8 Dynamic View Logic with Data Dictionaries

The following example demonstrates a view that serves different content based on the captured URL parameter:

```python
# challenges/views.py
from django.http import HttpResponse, HttpResponseNotFound

monthly_challenges = {
    'january': 'Exercise daily for 30 minutes',
    'february': 'Read one book',
    'march': 'Learn something new each day',
    'april': 'Drink at least 2 liters of water daily',
    'may': 'Wake up early every day',
    'june': 'Practice a new skill for 20 minutes daily',
    'july': 'Avoid junk food for the entire month',
    'august': 'Write a daily journal entry',
    'september': 'Learn and revise one topic each day',
    'october': 'Limit social media usage to 30 minutes per day',
    'november': 'Express gratitude by writing one thankful note daily',
    'december': 'Reflect on the year and plan goals for next year',
}

def monthly_challenge(request, month):
    try:
        challenge_text = monthly_challenges[month.lower()]
        return HttpResponse(challenge_text)
    except KeyError:
        return HttpResponseNotFound("This month is not supported!")
```

_Listing 3.24: A view using a dictionary to serve dynamic content based on the URL._

### 3.4.9 Redirects

Django provides two mechanisms for redirecting users to a different URL:

```python
from django.http import HttpResponseRedirect
from django.shortcuts import redirect

# Method 1: HttpResponseRedirect (explicit)
def old_url(request):
    return HttpResponseRedirect('/challenges/january/')

# Method 2: redirect shortcut (preferred)
def monthly_challenge_by_number(request, month):
    months = list(monthly_challenges.keys())
    if month > len(months):
        return HttpResponse("Invalid month", status=404)
    return redirect(f'/challenges/{months[month - 1]}/')
```

_Listing 3.25: Redirecting using HttpResponseRedirect and the redirect shortcut._

### 3.4.10 The reverse() Function and Named URLs

Hardcoding URLs in view functions is fragile—if a URL pattern changes, every reference must be updated manually. The `reverse()` function resolves a URL dynamically from its name, ensuring consistency:

```python
from django.urls import reverse

def monthly_challenge_by_number(request, month):
    months = list(monthly_challenges.keys())
    redirect_month = months[month - 1]
    redirect_url = reverse('monthly-challenge', args=[redirect_month])
    return redirect(redirect_url)
```

_Listing 3.26: Using reverse() with named URLs for dynamic URL resolution._

### 3.4.11 Returning HTML from Views

Views can return HTML content directly as strings, although this approach is suitable only for simple cases. For anything beyond trivial HTML, templates should be used (covered in Section 3.5):

```python
def index(request):
    list_items = ""
    months = list(monthly_challenges.keys())

    for month in months:
        capitalized_month = month.capitalize()
        month_path = reverse("monthly-challenge", args=[month])
        list_items += f'<li><a href="{month_path}">{capitalized_month}</a></li>'

    response_data = f"<ul>{list_items}</ul>"
    return HttpResponse(response_data)
```

_Listing 3.27: Dynamically generating HTML with a list of links in a view function._

While functional, embedding HTML strings within Python code mixes presentation with logic. Django's template system, discussed in the next section, separates these concerns.

---

## 3.5 Templates and Static Files

### 3.5.1 Introduction to Templating

Templating is the process of generating dynamic HTML by combining a template (the HTML structure) with data from the view. Templates separate presentation from logic, adhering to Django's MTV architecture.

A Django template is a text file—typically HTML—that contains static content mixed with **Django Template Language (DTL)** constructs. DTL provides three primary mechanisms:

- **Variable interpolation** with `{{ variable }}` — Outputs the value of a variable.
- **Template tags** with `{% tag %}` — Provides control flow logic (conditionals, loops).
- **Filters** with `{{ variable|filter }}` — Transforms data for display (e.g., converting to uppercase, truncating text).

### 3.5.2 JSON Responses

For API endpoints, views return JSON data instead of HTML. Django provides `JsonResponse` for this purpose:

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

_Listing 3.28: Returning a JSON response from a Django view._

The resulting HTTP response contains:

```json
{
  "articles": [
    { "id": 1, "title": "First" },
    { "id": 2, "title": "Second" }
  ],
  "count": 2
}
```

### 3.5.3 Adding and Registering Templates

Templates are stored within a conventional directory structure inside each app. Django's template loader requires a specific nested folder pattern to avoid naming conflicts between apps:

```text
challenges/
└── templates/
    └── challenges/
        └── challenge.html
```

_Listing 3.29: Conventional template directory structure within a Django app._

The inner `challenges/` folder prevents naming collisions when multiple apps contain templates with the same filename. For example, `challenges/challenge.html` and `blog/challenge.html` can coexist without ambiguity.

The app must be registered in `settings.py` (as shown in Listing 3.10) for Django's template engine to discover its templates.

### 3.5.4 Rendering Templates

Django provides two approaches for rendering templates.

**Using `render_to_string`** — Renders the template to a string, which is then wrapped in an `HttpResponse`:

```python
# challenges/views.py
from django.template.loader import render_to_string
from django.http import HttpResponse, HttpResponseNotFound

def monthly_challenge(request, month):
    try:
        challenge_text = monthly_challenges[month.lower()]
        response_data = render_to_string("challenges/challenge.html")
        return HttpResponse(response_data)
    except KeyError:
        return HttpResponseNotFound("<h1>This month is not supported!</h1>")
```

_Listing 3.30: Rendering a template using render_to_string._

**Using the `render` shortcut** (preferred) — Combines template rendering and response creation in a single call:

```python
# challenges/views.py
from django.shortcuts import render
from django.http import HttpResponseNotFound

def monthly_challenge(request, month):
    try:
        challenge_text = monthly_challenges[month.lower()]
        return render(request, "challenges/challenge.html")
    except KeyError:
        return HttpResponseNotFound("<h1>This month is not supported!</h1>")
```

_Listing 3.31: Rendering a template using the render shortcut._

### 3.5.5 Template Variable Interpolation

Data is passed from the view to the template as a dictionary (the template context). Within the template, variables are output using double curly braces `{{ }}`:

```html
<pre>
<!-- challenges/templates/challenges/challenge.html -->
<h1>{{ month_name }} Challenge</h1>
<h2>{{ text }}</h2>
</pre>
```

```python
# challenges/views.py
def monthly_challenge(request, month):
    try:
        challenge_text = monthly_challenges[month.lower()]
        return render(request, "challenges/challenge.html", {
            "text": challenge_text,
            "month_name": month.capitalize()
        })
    except KeyError:
        return HttpResponseNotFound("<h1>This month is not supported!</h1>")
```

_Listing 3.32: Passing context variables to a template._

The dictionary `{"text": challenge_text, "month_name": month.capitalize()}` constitutes the template context. The keys become variable names accessible within the template.

### 3.5.6 Template Filters

Filters transform the value of a variable for display purposes. They are applied using the pipe (`|`) syntax:

```html
<pre>
{{ name|upper }}              <!-- JOHN -->
{{ name|lower }}              <!-- john -->
{{ name|title }}              <!-- John Doe -->
{{ text|truncatewords:20 }}   <!-- First 20 words... -->
{{ date|date:"Y-m-d" }}      <!-- 2026-01-17 -->
{{ price|floatformat:2 }}     <!-- 19.99 -->
{{ list|length }}             <!-- 5 -->
{{ value|default:"N/A" }}    <!-- Shows "N/A" if the value is empty -->
{{ html_content|safe }}       <!-- Renders raw HTML (use with caution) -->
</pre>
```

_Listing 3.33: Commonly used Django template filters._

The `title` filter capitalises the first letter of each word, `truncatewords` limits the output to a specified number of words, and `safe` marks content as safe for rendering without HTML escaping (this should be used only with trusted content).

```html
<pre>
<head>
  <title>{{ month_name|title }} Challenge</title>
</head>
<body>
  <h1>{{ month_name|title }} Challenge</h1>
  <h2>{{ text }}</h2>
</body>
</pre>
```

_Listing 3.34: Applying the title filter in a template._

### 3.5.7 The for Tag — Looping in Templates

The `{% for %}` tag iterates over a sequence, rendering its body once for each item. The `forloop` context variable provides iteration metadata such as `forloop.counter` (1-indexed iteration count).

```python
# challenges/views.py
def index(request):
    months = list(monthly_challenges.keys())
    return render(request, "challenges/index.html", {
        "months": months
    })
```

```html
<pre>
<!-- challenges/templates/challenges/index.html -->
<ul>
  {% for month in months %}
  <li>
    <a href="/challenges/{{ month }}">
      {{ forloop.counter }} - {{ month|title }}
    </a>
  </li>
  {% endfor %}
</ul>
</pre>
```

_Listing 3.35: Using the for tag to iterate over a list in a template._

### 3.5.8 The url Tag — Dynamic URL Generation in Templates

Hardcoding URLs in templates is fragile. The `{% url %}` tag generates URLs dynamically from their registered names, ensuring that templates remain correct even if URL patterns change:

```html
<pre>
<!-- challenges/templates/challenges/index.html -->
<ul>
  {% for month in months %}
  <li>
    <a href="{% url 'monthly-challenge' month %}">
      {{ forloop.counter }} - {{ month|title }}
    </a>
  </li>
  {% endfor %}
</ul>
</pre>
```

_Listing 3.36: Using the url tag for dynamic URL generation._

The `{% url 'monthly-challenge' month %}` expression resolves to the URL pattern named `monthly-challenge`, passing `month` as the dynamic path argument.

### 3.5.9 The if Tag — Conditional Rendering

The `{% if %}` tag conditionally includes or excludes content based on a Boolean expression:

```python
# challenges/views.py
monthly_challenges = {
    'january': 'Exercise daily for 30 minutes',
    # ...
    'december': None  # No challenge defined
}
```

```html
<pre>
<!-- challenges/templates/challenges/challenge.html -->
<h1>{{ month_name|title }} Challenge</h1>
{% if text is not None %}
  <h2>{{ text }}</h2>
{% else %}
  <p>There is no challenge for this month yet!</p>
{% endif %}
</pre>
```

_Listing 3.37: Conditional rendering with the if tag._

### 3.5.10 Template Inheritance

Template inheritance is Django's mechanism for creating a consistent page layout across an application. A **base template** defines the overall structure and declares named blocks that child templates can override.

**Step 1: Configure a global templates directory** by updating `settings.py`:

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [
            BASE_DIR / "templates"
        ],
        'APP_DIRS': True,
        # ...
    }
]
```

_Listing 3.38: Adding a global templates directory in settings.py._

**Step 2: Create the base template** (`templates/base.html`):

```html
<pre>
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{% block page_title %}My Challenges{% endblock page_title %}</title>
    {% block css_files %}{% endblock css_files %}
  </head>
  <body>
    {% block content %}{% endblock content %}
  </body>
</html>
</pre>
```

_Listing 3.39: Base template with named blocks._

**Step 3: Create child templates** that extend the base:

```html
<pre>
<!-- challenges/templates/challenges/index.html -->
{% extends "base.html" %}

{% block page_title %}
  All Challenges
{% endblock page_title %}

{% block content %}
  <ul>
    {% for month in months %}
      <li><a href="{% url 'monthly-challenge' month %}">{{ month|title }}</a></li>
    {% endfor %}
  </ul>
{% endblock content %}
</pre>
```

_Listing 3.40: Child template extending the base template._

```html
<pre>
<!-- challenges/templates/challenges/challenge.html -->
{% extends "base.html" %}

{% block page_title %}
  {{ month_name|title }} Challenge
{% endblock page_title %}

{% block content %}
  <h1>{{ month_name|title }} Challenge</h1>
  {% if text is not None %}
    <h2>{{ text }}</h2>
  {% else %}
    <p>There is no challenge for this month yet!</p>
  {% endif %}
{% endblock content %}
</pre>
```

_Listing 3.41: Another child template overriding base blocks._

The `{% extends "base.html" %}` directive must be the first tag in the child template. Each `{% block %}` in the child replaces the corresponding block in the base template.

### 3.5.11 Including Partial Template Snippets

The `{% include %}` tag inserts the content of another template file at the point of inclusion. This is useful for reusable UI components such as navigation headers and footers:

**Create a partial template** (`challenges/templates/challenges/includes/header.html`):

```html
<pre>
<header>
  <nav>
    <a href="{% url 'index' %}">All Challenges</a>
  </nav>
</header>
</pre>
```

_Listing 3.42: A reusable header partial template._

**Include the partial in other templates:**

```html
<pre>
{% block content %}
  {% include "challenges/includes/header.html" %}
  <!-- Remaining content -->
{% endblock content %}
</pre>
```

_Listing 3.43: Including a partial template._

Included templates have access to all context variables available to the parent template. Additional variables can be passed using the `with` keyword:

```html
<pre>
{% include "challenges/includes/header.html" with title="Challenges" subtitle="Monthly" %}
</pre>
```

_Listing 3.44: Passing extra variables to an included template._

### 3.5.12 Custom 404 Templates

Django allows custom error pages. To create a custom 404 page, place a `404.html` template in the global templates directory:

```html
<pre>
<!-- templates/404.html -->
{% extends "base.html" %}

{% block page_title %}
  Page Not Found
{% endblock page_title %}

{% block content %}
  <h1>We could not find that page!</h1>
  <p>Sorry, but we could not find a matching page.</p>
{% endblock content %}
</pre>
```

_Listing 3.45: Custom 404 error template._

To trigger a 404 response from a view, raise the `Http404` exception:

```python
from django.http import Http404

def monthly_challenge(request, month):
    try:
        challenge_text = monthly_challenges[month.lower()]
        return render(request, "challenges/challenge.html", {
            "text": challenge_text,
            "month_name": month
        })
    except KeyError:
        raise Http404()
```

_Listing 3.46: Raising Http404 to trigger the custom 404 template._

> **Note:** Custom error pages are displayed only when `DEBUG = False` in `settings.py`. During development (when `DEBUG = True`), Django shows its default debug error page. When setting `DEBUG = False`, you must also set `ALLOWED_HOSTS` (e.g., `ALLOWED_HOSTS = ['*']` for testing purposes).

### 3.5.13 Static Files

Static files are assets that do not change dynamically—CSS stylesheets, JavaScript files, images, and fonts. Django provides a built-in static file serving system for development.

**App-level static files** follow a directory convention similar to templates:

```text
challenges/
└── static/
    └── challenges/
        ├── css/
        │   └── challenges.css
        └── images/
            └── logo.png
```

_Listing 3.47: App-level static file directory structure._

**Loading static files in templates** requires two steps: loading the `static` template tag library with `{% load static %}` and referencing files using the `{% static %}` tag:

```css
/* challenges/static/challenges/css/challenges.css */
ul {
  list-style: none;
}
```

_Listing 3.48: A simple CSS stylesheet for the challenges app._

First, add a block for CSS files in the base template:

```html
<pre>
<!-- templates/base.html -->
<head>
  {% block css_files %}{% endblock css_files %}
</head>
</pre>
```

Then load the stylesheet in the child template:

```html
<pre>
<!-- challenges/templates/challenges/index.html -->
{% load static %}

{% block css_files %}
  <link rel="stylesheet" href="{% static 'challenges/css/challenges.css' %}" />
{% endblock css_files %}
</pre>
```

_Listing 3.49: Loading a static CSS file in a template._

### 3.5.14 Global Static Files

Static files shared across multiple apps (such as a global stylesheet or a common JavaScript library) are placed in a project-level `static/` directory. This directory must be registered in `settings.py`:

```python
# settings.py
STATIC_URL = '/static/'

STATICFILES_DIRS = [
    BASE_DIR / 'static',  # Project-level static files
]
```

_Listing 3.50: Configuring the global static files directory._

```css
/* static/styles.css */
@import url("https://fonts.googleapis.com/css2?family=Roboto+Condensed:wght@400;700&display=swap");

html {
  font-family: "Roboto Condensed", sans-serif;
}

body {
  margin: 0;
  background-color: #1a1a1a;
}
```

_Listing 3.51: A global stylesheet loaded from the project-level static directory._

The global stylesheet is loaded in the base template so that it applies to all pages:

```html
<pre>
<!-- templates/base.html -->
{% load static %}

<head>
  <link rel="stylesheet" href="{% static 'styles.css' %}" />
  {% block css_files %}{% endblock css_files %}
</head>
</pre>
```

_Listing 3.52: Loading the global stylesheet in the base template._

Individual app templates can then load their own additional stylesheets in the `css_files` block:

```html
<pre>
<!-- challenges/templates/challenges/challenge.html -->
{% extends "base.html" %}
{% load static %}

{% block css_files %}
  <link rel="stylesheet" href="{% static 'challenges/css/challenge.css' %}" />
  <link rel="stylesheet" href="{% static 'challenges/includes/header.css' %}" />
{% endblock css_files %}
</pre>
```

_Listing 3.53: Loading app-specific stylesheets alongside the global stylesheet._

```html
<pre>
<!-- challenges/templates/challenges/index.html -->
{% extends "base.html" %}
{% load static %}

{% block css_files %}
  <link rel="stylesheet" href="{% static 'challenges/css/challenges.css' %}" />
  <link rel="stylesheet" href="{% static 'challenges/includes/header.css' %}" />
{% endblock css_files %}
</pre>
```

_Listing 3.54: Loading stylesheets in the index template._

This layered approach—a global stylesheet in the base template and app-specific stylesheets in child templates—ensures visual consistency across the application while allowing per-page customisation.

---

## 3.6 Data and Models

### 3.6.1 Introduction to Object-Relational Mapping (ORM)

Object-Relational Mapping (ORM) is a programming technique that provides a bridge between a relational database and an object-oriented programming language. Instead of writing raw SQL queries, developers interact with the database through the language's native objects and methods. The ORM translates these high-level operations into the appropriate SQL statements automatically.

The advantages of using an ORM are significant. First, developers write Python (or another host language) instead of SQL, which keeps the codebase uniform and easier to maintain. Second, ORM-generated queries are database-agnostic—the same Python code can target SQLite during development and PostgreSQL in production without modification. Third, the ORM automatically parameterises queries, providing built-in protection against SQL injection attacks. Finally, an object-oriented interface to the database is inherently more readable and more consistent with the rest of the application code.

![Class to Table Mapping](/images/unit-3/class-to-table-mapping.webp)

_Figure 3.4: Mapping between Python classes and relational database tables in an ORM._

Django supports several database backends:

- **SQLite** — The default, file-based database. Suitable for development and small-scale applications.
- **PostgreSQL** — The recommended database for production deployments.
- **MySQL** — Widely used in the web hosting industry.
- **Oracle** — Used in enterprise environments.

### 3.6.2 Django's Built-In ORM

Django includes a powerful ORM as part of its "batteries included" philosophy. Models are defined as Python classes that inherit from `django.db.models.Model`. Each class maps to a database table, and each class attribute maps to a table column.

To demonstrate the ORM, consider a fresh project for a book catalogue application:

```bash
# Create a new project and app
django-admin startproject book_store .
python manage.py startapp book_outlet
```

_Listing 3.55: Creating the book_store project and book_outlet app._

After creating the app, register it in `settings.py`:

```python
# book_store/settings.py
INSTALLED_APPS = [
    # ... default apps ...
    'book_outlet',
]
```

_Listing 3.56: Registering the book_outlet app._

**Defining a model.** Models are defined in the app's `models.py` file. The following model defines a `Book` table with `title` and `rating` columns:

```python
# book_outlet/models.py
from django.db import models

class Book(models.Model):
    title = models.CharField(max_length=50)
    rating = models.IntegerField()
```

_Listing 3.57: A simple Book model._

Django automatically adds an `id` field as the primary key. The model above is equivalent to the following SQL:

```sql
CREATE TABLE book_outlet_book (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title VARCHAR(50) NOT NULL,
    rating INTEGER NOT NULL
);
```

_Listing 3.58: SQL equivalent of the Book model._

### 3.6.3 Common Model Field Types

Django provides a comprehensive set of field types, each mapping to an appropriate database column type.

_Table 3.7: Common Django model field types._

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
| `URLField`        | URL with validation              | `website = URLField()`                |
| `ForeignKey`      | Many-to-one relationship         | `author = ForeignKey(Author)`         |
| `ManyToManyField` | Many-to-many relationship        | `tags = ManyToManyField(Tag)`         |

### 3.6.4 Field Options

Field options are keyword arguments passed to field constructors to control their behaviour at both the database and form levels.

_Table 3.8: Common field options._

| Option         | Description                                                 |
| :------------- | :---------------------------------------------------------- |
| `max_length`   | Maximum character length (required for CharField)           |
| `default`      | Default value when none is provided                         |
| `null=True`    | Allow NULL values in the database                           |
| `blank=True`   | Allow empty values in forms                                 |
| `unique=True`  | Enforce unique values across all rows                       |
| `choices`      | Restrict the field to a predefined set of values            |
| `auto_now_add` | Automatically set to the current timestamp on creation      |
| `auto_now`     | Automatically update to the current timestamp on every save |

> **Note:** `null=True` and `blank=True` serve different purposes. `null` controls the database constraint (whether a NULL value is permitted in the column), while `blank` controls form validation (whether the field may be left empty when submitting a form). For string-based fields, Django convention is to use `blank=True` with `default=""` rather than `null=True`, because Django stores empty strings rather than NULL for text fields.

### 3.6.5 Migrations

After defining or modifying models, the changes must be propagated to the database through Django's migration system. Migrations are version-controlled files that describe incremental changes to the database schema.

```bash
# Step 1: Generate migration files based on model changes
python manage.py makemigrations

# Step 2: Apply the migrations to the database
python manage.py migrate
```

_Listing 3.59: Creating and applying migrations._

The migration workflow performs the following operations:

1. **Detection** — Django compares the current model definitions against the previous migration files and identifies the changes.
2. **Generation** — A new migration file is created in the app's `migrations/` directory, containing the SQL operations needed to update the schema.
3. **Versioning** — Each migration is numbered sequentially, enabling Django to track which migrations have been applied.
4. **Application** — Running `migrate` executes the pending migration files against the database, altering its schema accordingly.
5. **Reversal** — Migrations can be reversed to undo schema changes, which is useful during development.

### 3.6.6 CRUD Operations via the Django Shell

The Django interactive shell provides a convenient environment for performing database operations directly. It is invoked with:

```bash
python manage.py shell
```

_Listing 3.60: Opening the Django interactive shell._

**Creating records.** New records can be created by instantiating a model object and calling its `save()` method, or by using the `create()` shortcut on the model's manager:

```python
from book_outlet.models import Book

# Method 1: Instantiate and save
harry_potter = Book(title="Harry Potter 1 – The Philosopher's Stone", rating=5)
harry_potter.save()

# Method 2: Use the create() shortcut (saves automatically)
Book.objects.create(title="Lord of the Rings", rating=4, author="J.R.R. Tolkien", is_bestselling=True)
```

_Listing 3.61: Creating records using the Django ORM._

The `save()` method generates and executes an `INSERT` statement:

```sql
INSERT INTO book_outlet_book (title, rating)
VALUES ('Harry Potter 1 – The Philosopher''s Stone', 5);
```

_Listing 3.62: SQL equivalent of the ORM create operation._

**Reading records.** The `all()` method retrieves all records from the table as a `QuerySet`:

```python
Book.objects.all()
# <QuerySet [<Book: Harry Potter 1 (5)>, <Book: Lord of the Rings (4)>]>
```

_Listing 3.63: Retrieving all records._

**Updating records.** To update a record, modify its attributes and call `save()`:

```python
harry_potter = Book.objects.all()[0]
harry_potter.author = "J.K. Rowling"
harry_potter.is_bestselling = True
harry_potter.save()
```

_Listing 3.64: Updating a record._

**Deleting records.** The `delete()` method removes a record from the database:

```python
book = Book.objects.all()[0]
book.delete()
# (1, {'book_outlet.Book': 1})
```

_Listing 3.65: Deleting a record._

**Adding a `__str__` method.** By default, model instances are displayed as `Book object (1)`. Defining a `__str__` method provides a human-readable representation:

```python
# book_outlet/models.py
from django.db import models
from django.core.validators import MinValueValidator, MaxValueValidator

class Book(models.Model):
    title = models.CharField(max_length=50)
    rating = models.IntegerField(
        validators=[MinValueValidator(1), MaxValueValidator(5)])
    author = models.CharField(null=True, max_length=100)
    is_bestselling = models.BooleanField(default=False)

    def __str__(self):
        return f"{self.title} ({self.rating})"
```

_Listing 3.66: Enhanced Book model with validators and a string representation._

After modifying the model, migrations must be regenerated and applied:

```bash
python manage.py makemigrations
python manage.py migrate
```

_Listing 3.67: Regenerating migrations after model changes._

### 3.6.7 Retrieving Data — get, filter, and QuerySet Methods

The Django ORM provides several methods for querying data with varying levels of specificity.

**The `get()` method** retrieves a single record matching the given conditions. It raises `DoesNotExist` if no match is found and `MultipleObjectsReturned` if more than one record matches:

```python
Book.objects.get(title="My Story")
# <Book: My Story (2)>

Book.objects.get(is_bestselling=True)
# Raises MultipleObjectsReturned if more than one bestseller exists
```

_Listing 3.68: Using the get() method._

**The `filter()` method** returns a QuerySet containing all records that match the specified conditions. Multiple conditions are combined with AND logic:

```python
Book.objects.filter(is_bestselling=True)
# <QuerySet [<Book: Lord of the Rings (4)>, <Book: Harry Potter 1 (5)>]>

Book.objects.filter(is_bestselling=False, rating=2)
# <QuerySet [<Book: My Story (2)>]>
```

_Listing 3.69: Using the filter() method with multiple conditions._

_Table 3.9: Summary of common QuerySet methods._

| Method       | Description                                                                 |
| :----------- | :-------------------------------------------------------------------------- |
| `all()`      | Returns all records                                                         |
| `get()`      | Returns a single record (raises an error if not found or if multiple exist) |
| `filter()`   | Returns records matching the specified conditions                           |
| `exclude()`  | Returns records NOT matching the specified conditions                       |
| `order_by()` | Sorts records by the specified field(s)                                     |
| `first()`    | Returns the first record in the QuerySet                                    |
| `last()`     | Returns the last record in the QuerySet                                     |
| `count()`    | Returns the number of records                                               |
| `exists()`   | Returns `True` if records exist, `False` otherwise                          |
| `values()`   | Returns dictionaries instead of model instances                             |
| `distinct()` | Removes duplicate rows from the result                                      |

### 3.6.8 Lookup Expressions (Field Lookups)

Django's field lookups enable comparison operators within queries. Lookups are appended to field names using double underscores (`__`):

```python
# Standard Python comparison operators do not work in filter()
Book.objects.filter(rating < 3)    # SyntaxError!

# Use Django's lookup syntax instead
Book.objects.filter(rating__lt=3)
# <QuerySet [<Book: My Story (2)>, <Book: Some random book (1)>]>

Book.objects.filter(rating__lt=3, title__contains="Story")
# <QuerySet [<Book: My Story (2)>]>
```

_Listing 3.70: Using field lookups in filter queries._

_Table 3.10: Django field lookup expressions._

| Lookup       | Description               | Example                             |
| :----------- | :------------------------ | :---------------------------------- |
| `exact`      | Exact match               | `filter(name__exact='John')`        |
| `iexact`     | Case-insensitive exact    | `filter(name__iexact='john')`       |
| `contains`   | Contains substring        | `filter(title__contains='Python')`  |
| `icontains`  | Case-insensitive contains | `filter(title__icontains='python')` |
| `startswith` | Starts with               | `filter(name__startswith='J')`      |
| `endswith`   | Ends with                 | `filter(email__endswith='.com')`    |
| `gt`         | Greater than              | `filter(age__gt=18)`                |
| `gte`        | Greater than or equal     | `filter(age__gte=18)`               |
| `lt`         | Less than                 | `filter(price__lt=100)`             |
| `lte`        | Less than or equal        | `filter(price__lte=100)`            |
| `in`         | In a list of values       | `filter(id__in=[1, 2, 3])`          |
| `isnull`     | Is NULL                   | `filter(bio__isnull=True)`          |

### 3.6.9 Complex Queries with Q Objects

By default, multiple keyword arguments passed to `filter()` are combined with AND logic. To construct OR queries or negate conditions, Django provides the `Q` object from `django.db.models`:

```python
from django.db.models import Q

# OR query: rating < 3 OR is_bestselling = True
Book.objects.filter(Q(rating__lt=3) | Q(is_bestselling=True))
# <QuerySet [<Book: Lord of the Rings (4)>, <Book: Harry Potter 1 (5)>,
#            <Book: My Story (2)>, <Book: Some random book (1)>]>

# Combining Q objects with keyword arguments (AND logic with OR inside)
Book.objects.filter(Q(rating__lt=3) | Q(is_bestselling=True), author="J.K. Rowling")
# <QuerySet [<Book: Harry Potter 1 (5)>]>
```

_Listing 3.71: Constructing OR queries using Q objects._

> **Important:** When mixing `Q` objects with keyword arguments in a `filter()` call, all `Q` objects must appear before any keyword arguments. Placing keyword arguments before `Q` objects results in a `SyntaxError`, because Python requires positional arguments to precede keyword arguments.

**Case-insensitive lookups.** The `icontains` lookup performs case-insensitive substring matching, which is reliable across all database backends (unlike `contains`, whose case sensitivity depends on the database collation):

```python
Book.objects.filter(rating__lt=3, title__icontains="story")
# <QuerySet [<Book: My Story (2)>]>
```

_Listing 3.72: Case-insensitive filtering with icontains._

### 3.6.10 QuerySet Chaining, Lazy Evaluation, Ordering, and Aggregation

**Lazy evaluation.** QuerySets are lazily evaluated—Django does not execute a database query until the QuerySet is actually consumed (e.g., iterated over, sliced, printed, or converted to a list). This allows queries to be chained and refined without incurring additional database hits:

```python
bestsellers = Book.objects.filter(is_bestselling=True)        # No DB query yet
amazing_bestsellers = bestsellers.filter(rating__gt=4)         # Still no DB query
print(amazing_bestsellers)  # DB query executes HERE
# <QuerySet [<Book: Harry Potter 1 (5)>]>
```

_Listing 3.73: Demonstrating lazy evaluation by chaining QuerySet filters._

The original `bestsellers` QuerySet remains unmodified. Chaining produces a new QuerySet at each step.

**Ordering.** The `order_by()` method sorts records. A field name prefixed with `-` (hyphen) specifies descending order:

```python
Book.objects.order_by('title')   # Ascending by title
Book.objects.order_by('-title')  # Descending by title
```

_Listing 3.74: Ordering QuerySets._

**Aggregation.** Aggregate functions compute a single summary value across a QuerySet:

```python
from django.db.models import Count, Avg

Book.objects.aggregate(Avg('rating'))
# {'rating__avg': 3.0}

Book.objects.aggregate(total=Count('id'))
# {'total': 4}
```

_Listing 3.75: Aggregate queries using Avg and Count._

### 3.6.11 Integrating Models with Views and Templates

With models and CRUD operations understood, the next step is to connect the data layer to the presentation layer. The following walkthrough demonstrates how to build a book catalogue that lists all books and provides a detail page for each.

**Step 1: Create the base template** (`book_outlet/templates/book_outlet/base.html`):

```html
<pre>
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{% block title %}{% endblock title %}</title>
  </head>
  <body>
    {% block content %} {% endblock content %}
  </body>
</html>
</pre>
```

_Listing 3.76: Base template for the book outlet app._

**Step 2: Create the index view and template.** The view retrieves all books from the database and passes them to the template:

```python
# book_outlet/views.py
from django.shortcuts import render
from .models import Book

def index(request):
    books = Book.objects.all()
    return render(request, "book_outlet/index.html", {
        "books": books
    })
```

_Listing 3.77: Index view passing all books to the template._

```html
<pre>
{% extends "book_outlet/base.html" %}

{% block title %}
  All Books
{% endblock title %}

{% block content %}
  <ul>
    {% for book in books %}
      <li>
        <a href="{% url 'book-detail' book.id %}">
          {{ book.title }}
        </a>
        (Rating: {{ book.rating }})
      </li>
    {% endfor %}
  </ul>
{% endblock content %}
</pre>
```

_Listing 3.78: Index template listing all books with links to detail pages._

**Step 3: Create the detail view and template.** The `get_object_or_404` shortcut retrieves a single record or raises a 404 error if it does not exist:

```python
# book_outlet/views.py
from django.shortcuts import get_object_or_404, render

def book_detail(request, id):
    book = get_object_or_404(Book, pk=id)
    return render(request, "book_outlet/book_detail.html", {
        "title": book.title,
        "author": book.author,
        "rating": book.rating,
        "is_bestseller": book.is_bestselling
    })
```

_Listing 3.79: Detail view using get_object_or_404._

```html
<pre>
{% extends "book_outlet/base.html" %}

{% block title %}
  {{ title }}
{% endblock %}

{% block content %}
  <h1>{{ title }}</h1>
  <h2>{{ author }}</h2>
  <p>The book has a rating of {{ rating }}
  {% if is_bestseller %}
    and is a bestseller.
  {% else %}
    but is not a bestseller.
  {% endif %}
  </p>
{% endblock %}
</pre>
```

_Listing 3.80: Book detail template with conditional rendering._

**Step 4: Configure URLs.** Register the app's URL patterns at both the project and app levels:

```python
# book_store/urls.py (project level)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path("", include("book_outlet.urls"))
]
```

```python
# book_outlet/urls.py (app level)
from django.urls import path
from . import views

urlpatterns = [
    path("", views.index),
    path("<int:id>", views.book_detail, name="book-detail")
]
```

_Listing 3.81: URL configurations for the book outlet app._

This example demonstrates the complete data flow in Django's MTV architecture: the Model defines the data structure, the View retrieves data from the database and prepares it for display, and the Template renders the HTML presentation. The `{% url %}` tag generates links to named URL patterns, and the `{% if %}` tag provides conditional rendering based on model attributes.

> **Reference:** The official Django documentation provides exhaustive references for [Model Fields](https://docs.djangoproject.com/en/5.0/ref/models/fields/), [Validators](https://docs.djangoproject.com/en/5.0/ref/validators/), [QuerySets](https://docs.djangoproject.com/en/5.0/ref/models/querysets/), and [Field Lookups](https://docs.djangoproject.com/en/5.0/ref/models/lookups/).

---

## 3.7 The Django Admin Interface

### 3.7.1 Creating a Superuser

Django includes a built-in administration interface that provides a web-based GUI for managing application data. Before accessing the admin panel, a superuser account must be created:

```bash
python manage.py createsuperuser
```

_Listing 3.82: Creating an admin superuser._

The command prompts for a username, email address, and password. Once the superuser is created, start the development server and navigate to `http://127.0.0.1:8000/admin/` in a browser to access the admin panel.

### 3.7.2 Registering Models

By default, the admin panel only displays Django's built-in models (Users, Groups). To manage custom models through the admin interface, they must be explicitly registered in the app's `admin.py` file:

```python
# book_outlet/admin.py
from django.contrib import admin
from .models import Book

admin.site.register(Book)
```

_Listing 3.83: Registering the Book model with the admin site._

After refreshing the admin panel, the `Book` model appears under the app's section, providing a full CRUD interface for managing book records.

### 3.7.3 Customising the Admin Panel

The default admin interface can be customised by creating a `ModelAdmin` subclass. Common customisations include filtering options, column display, and search functionality:

```python
# book_outlet/admin.py
from django.contrib import admin
from .models import Book

class BookAdmin(admin.ModelAdmin):
    list_filter = ("author", "rating",)
    list_display = ("title", "author",)
    search_fields = ['title',]

admin.site.register(Book, BookAdmin)
```

_Listing 3.84: Customising the admin panel with filters, column display, and search._

The `list_filter` attribute adds filtering widgets to the sidebar, `list_display` controls which columns are shown in the list view, and `search_fields` adds a search bar that queries the specified fields.

---

## 3.8 Forms

### 3.8.1 HTML Forms and HTTP Methods

HTML forms are the primary mechanism through which users submit data to a web server. A form collects user input—text, selections, file uploads—and transmits it to the server for processing.

Forms use one of two HTTP methods to transmit data:

_Table 3.11: HTTP methods used with HTML forms._

| Method   | Usage                               | Data Location                      |
| :------- | :---------------------------------- | :--------------------------------- |
| **GET**  | Retrieving data, search forms       | URL query string (`?name=value`)   |
| **POST** | Submitting data, creating resources | Request body (hidden from the URL) |

**GET** is appropriate for search forms, filters, and any operation where the resulting URL should be bookmarkable. **POST** is appropriate for login forms, registration, file uploads, and any operation that modifies server-side state or transmits sensitive data.

A basic HTML form in Django includes the CSRF token (discussed in Section 3.8.3):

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

_Listing 3.85: A basic HTML form with CSRF protection._

The key attributes of the `<form>` element are `method` (the HTTP method), `action` (the URL to which the data is sent), and `name` on each input field (the key used to access the submitted data on the server).

### 3.8.2 Processing Form Data in Django

**Accessing POST data.** When a form is submitted via POST, the submitted values are available through the `request.POST` dictionary-like object:

```python
from django.http import HttpResponse
from django.shortcuts import render

def register(request):
    if request.method == 'POST':
        username = request.POST.get('username')
        email = request.POST.get('email')
        # Process the data (e.g., save to database)
        return HttpResponse(f"Welcome, {username}!")

    # Show empty form for GET request
    return render(request, 'register.html')
```

_Listing 3.86: Processing POST data in a view._

**Accessing GET data.** Query parameters from the URL are accessed through `request.GET`:

```python
def search(request):
    query = request.GET.get('q', '')       # Default to empty string
    page = request.GET.get('page', '1')
    return HttpResponse(f"Searching for: {query}")
```

_Listing 3.87: Accessing GET query parameters._

_Table 3.12: Methods for accessing form data._

| Method                                 | Description                                              |
| :------------------------------------- | :------------------------------------------------------- |
| `request.POST.get('field')`            | Returns the value, or `None` if the field is missing     |
| `request.POST.get('field', 'default')` | Returns the value, or the specified default              |
| `request.POST['field']`                | Returns the value; raises `KeyError` if missing          |
| `request.POST.getlist('field')`        | Returns a list of values (for checkboxes, multi-selects) |

### 3.8.3 CSRF Protection

Cross-Site Request Forgery (CSRF) is a class of attack in which a malicious website tricks a user's browser into submitting a request to another site where the user is authenticated. Consider the following attack scenario:

1. A user logs into their bank's website.
2. Without logging out, the user visits a malicious website in another tab.
3. The malicious website contains a hidden form that submits a transfer request to the bank.
4. Because the user's browser automatically includes the bank's session cookie, the bank processes the request as if it were legitimate.
5. Funds are transferred without the user's knowledge.

**Django's CSRF protection mechanism.** Django mitigates CSRF attacks by generating a unique, unpredictable token for each user session. The protection flow is as follows:

1. The user requests a page containing a form.
2. Django generates a unique CSRF token and embeds it in the response.
3. The token is included in the form as a hidden input field.
4. When the user submits the form, the token is sent along with the form data.
5. Django validates that the submitted token matches the one stored in the user's session.
6. If the token is valid, the request is processed; if it is invalid or missing, Django returns a `403 Forbidden` response.

**Using the CSRF token in templates.** The `{% csrf_token %}` template tag must be placed inside every `<form>` element that uses the POST method:

```html
<form method="POST" action="/submit/">
  {% csrf_token %}
  <input type="text" name="username" />
  <button type="submit">Submit</button>
</form>
```

_Listing 3.88: Including the CSRF token in a form._

The `{% csrf_token %}` tag renders a hidden input field containing the token:

```html
<input type="hidden" name="csrfmiddlewaretoken" value="abc123xyz..." />
```

_Listing 3.89: HTML output of the csrf_token template tag._

### 3.8.4 The Django Forms API

While it is possible to build forms using raw HTML and process the submitted data manually, Django provides a Forms API that automates form rendering, validation, and error handling.

_Table 3.13: Benefits of using the Django Forms API._

| Benefit                 | Description                                    |
| :---------------------- | :--------------------------------------------- |
| **Automatic Rendering** | Forms can render themselves as HTML            |
| **Validation**          | Built-in and custom validation support         |
| **Security**            | CSRF protection and XSS prevention             |
| **Data Binding**        | Easy binding of form data to Python objects    |
| **Error Handling**      | Automatic error message generation and display |

Django provides two types of form classes:

1. **`forms.Form`** — A standard form where fields are defined manually. Used for forms not directly tied to a database model (e.g., contact forms, search forms).
2. **`forms.ModelForm`** — A form automatically generated from a database model. Fields, labels, and validation rules are derived from the model definition.

**Defining a form.** A form class inherits from `forms.Form` and declares fields as class attributes:

```python
# forms.py
from django import forms

class ContactForm(forms.Form):
    name = forms.CharField(max_length=100)
    email = forms.EmailField()
```

_Listing 3.90: Defining a Django form._

**Processing the form in a view.** The view creates a form instance—either empty (for GET requests) or populated with submitted data (for POST requests). The `is_valid()` method triggers validation and populates `cleaned_data` with the sanitised values:

```python
# views.py
from django.http import HttpResponse
from django.shortcuts import render
from .forms import ContactForm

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

_Listing 3.91: Processing a Django form in a view._

**Rendering the form in a template.** Django provides several methods for rendering forms:

```html
<pre>
<form method="POST" action="{% url 'contact' %}">
  {% csrf_token %}

  {# Option 1: Render each field as a paragraph #}
  {{ form.as_p }}

  {# Option 2: Render as table rows #}
  {{ form.as_table }}

  {# Option 3: Render as list items #}
  {{ form.as_ul }}

  {# Option 4: Manual rendering (provides full control over layout) #}
  <div class="form-group">
    <label for="{{ form.name.id_for_label }}">Name:</label>
    {{ form.name }} {{ form.name.errors }}
  </div>

  <button type="submit">Send</button>
</form>
</pre>
```

_Listing 3.92: Form rendering options in templates._

### 3.8.5 Form Fields, Field Arguments, and Widgets

**Common form field types.** Django provides field types that map to corresponding HTML input elements:

_Table 3.14: Common Django form field types._

| Field Type            | Description                  | HTML Element                    |
| :-------------------- | :--------------------------- | :------------------------------ |
| `CharField`           | Text input                   | `<input type="text">`           |
| `EmailField`          | Email input with validation  | `<input type="email">`          |
| `IntegerField`        | Integer input                | `<input type="number">`         |
| `FloatField`          | Decimal number input         | `<input type="number">`         |
| `DateField`           | Date input                   | `<input type="date">`           |
| `DateTimeField`       | Date and time input          | `<input type="datetime-local">` |
| `BooleanField`        | Checkbox                     | `<input type="checkbox">`       |
| `ChoiceField`         | Dropdown select              | `<select>`                      |
| `MultipleChoiceField` | Multiple selection           | `<select multiple>`             |
| `FileField`           | File upload                  | `<input type="file">`           |
| `ImageField`          | Image upload with validation | `<input type="file">`           |

**Common field arguments.** Field constructors accept keyword arguments that control validation and rendering behaviour:

```python
from django import forms

class ExampleForm(forms.Form):
    # required — Whether the field is mandatory (default: True)
    name = forms.CharField(required=True)

    # max_length — Maximum permitted character length
    username = forms.CharField(max_length=50)

    # min_length — Minimum required character length
    password = forms.CharField(min_length=8)

    # initial — Pre-populated default value
    country = forms.CharField(initial='Nepal')

    # help_text — Descriptive text displayed alongside the field
    email = forms.EmailField(help_text='Enter a valid email address')

    # label — Custom label text (overrides the default field name)
    dob = forms.DateField(label='Date of Birth')

    # error_messages — Custom error messages for specific validation errors
    phone = forms.CharField(
        error_messages={
            'required': 'Phone number is required',
            'max_length': 'Phone number too long'
        }
    )

    # disabled — Renders the field as read-only
    id_number = forms.CharField(disabled=True)
```

_Listing 3.93: Common form field arguments._

**Widgets.** Widgets control how a form field is rendered as HTML. Each field type has a default widget (e.g., `CharField` uses `TextInput`), but this can be overridden:

```python
name = forms.CharField(
    widget=forms.TextInput(attrs={'class': 'form-control', 'placeholder': 'Enter Name'})
)

password = forms.CharField(
    widget=forms.PasswordInput()     # Renders as <input type="password">
)

birth_date = forms.DateField(
    widget=forms.DateInput(attrs={'type': 'date'})   # HTML5 date picker
)
```

_Listing 3.94: Customising field rendering with widgets._

The `attrs` dictionary adds HTML attributes (such as `class`, `placeholder`, and `type`) to the rendered input element.

### 3.8.6 Form Validation

Validation occurs when `form.is_valid()` is called. Django performs validation in three stages:

**A. Built-in validation** — Enforced automatically based on field type and arguments:

- `required=True` ensures the field is not empty.
- `max_length` and `min_length` constrain string length.
- `EmailField` validates the email format; `URLField` validates URL format.

**B. Custom field validation (`clean_<fieldname>`)** — A method named `clean_<fieldname>` validates a single field and can raise `ValidationError` if the value is invalid:

```python
def clean_email(self):
    email = self.cleaned_data['email']
    if not email.endswith('@example.com'):
        raise forms.ValidationError("Only example.com emails are allowed!")
    return email
```

_Listing 3.95: Custom single-field validation._

**C. Cross-field validation (`clean`)** — The `clean()` method validates relationships between multiple fields:

```python
def clean(self):
    cleaned_data = super().clean()
    password = cleaned_data.get("password")
    confirm_password = cleaned_data.get("confirm_password")

    if password != confirm_password:
        raise forms.ValidationError("Passwords do not match")
```

_Listing 3.96: Cross-field validation in the clean method._

**Displaying non-field errors** (errors raised in the `clean()` method) in the template:

```html
<pre>
{% if form.non_field_errors %}
<div class="errors">
  {% for error in form.non_field_errors %}
  <p>{{ error }}</p>
  {% endfor %}
</div>
{% endif %}
</pre>
```

_Listing 3.97: Displaying non-field validation errors in a template._

### 3.8.7 Comprehensive Form Validation — A Complete Walkthrough

This section presents a complete registration form application that demonstrates server-side validation for a variety of input types. The form collects a user's name, gender, hobbies, appointment date and time, country, résumé file, email, phone number, password, and password confirmation. The validation requirements are as follows:

- All fields are required.
- The appointment date and time must not be in the past.
- The résumé file must be in PDF, Microsoft Word, or image format, with a maximum size of 2 MB.
- The email must be valid.
- The phone number must match the pattern `9*********` (10 digits starting with 9) or `01*******` (8 digits starting with 01).
- The password must be at least 8 characters long and contain at least one lowercase letter, one uppercase letter, one digit, and one symbol.
- The password and confirmation password must match.

**Project setup:**

```bash
mkdir django-form-validation
cd django-form-validation
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS/Linux
pip install django
django-admin startproject config .
python manage.py startapp registration
```

_Listing 3.98: Setting up the form validation project._

**Project structure:**

```text
django-form-validation/
├── config/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── registration/
│   ├── migrations/
│   ├── static/
│   │   └── registration/
│   │       └── css/
│   │           └── styles.css
│   ├── templates/
│   │   └── registration/
│   │       ├── form.html
│   │       └── success.html
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── media/
│   └── resumes/
├── manage.py
└── venv/
```

_Listing 3.99: Directory structure of the form validation project._

**Step 1: Register the app and configure media settings** in `config/settings.py`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'registration',
]
```

```python
# At the bottom of config/settings.py
import os

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

_Listing 3.100: App registration and media configuration._

**Step 2: Define the model** in `registration/models.py`:

```python
from django.db import models


class Registration(models.Model):
    GENDER_CHOICES = [
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
    ]

    HOBBY_CHOICES = [
        ('football', 'Football'),
        ('tableTennis', 'Table Tennis'),
        ('basketball', 'Basketball'),
    ]

    COUNTRY_CHOICES = [
        ('', '-- Select --'),
        ('Nepal', 'Nepal'),
        ('India', 'India'),
        ('USA', 'USA'),
    ]

    name = models.CharField(max_length=100)
    gender = models.CharField(max_length=1, choices=GENDER_CHOICES)
    hobbies = models.JSONField(default=list)
    appointment = models.DateTimeField()
    country = models.CharField(max_length=50, choices=COUNTRY_CHOICES)
    email = models.EmailField(unique=True)
    phone = models.CharField(max_length=15)
    resume = models.FileField(upload_to='resumes/')
    password = models.CharField(max_length=128)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.name

    class Meta:
        ordering = ['-created_at']
```

_Listing 3.101: Registration model with choice fields and file upload._

Run the migrations after defining the model:

```bash
python manage.py makemigrations
python manage.py migrate
```

_Listing 3.102: Applying migrations for the Registration model._

**Step 3: Create the form with validation** in `registration/forms.py`:

```python
from django import forms
from django.utils import timezone
from .models import Registration
import re


class RegistrationForm(forms.Form):
    """Registration form with comprehensive validation."""

    GENDER_CHOICES = [
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
    ]

    HOBBY_CHOICES = [
        ('football', 'Football'),
        ('tableTennis', 'Table Tennis'),
        ('basketball', 'Basketball'),
    ]

    COUNTRY_CHOICES = [
        ('', '-- Select --'),
        ('Nepal', 'Nepal'),
        ('India', 'India'),
        ('USA', 'USA'),
    ]

    name = forms.CharField(max_length=100)

    gender = forms.ChoiceField(
        choices=GENDER_CHOICES,
        widget=forms.RadioSelect,
        error_messages={'required': 'Please select gender'}
    )

    hobbies = forms.MultipleChoiceField(
        choices=HOBBY_CHOICES,
        widget=forms.CheckboxSelectMultiple,
        error_messages={'required': 'Please select at least one hobby'}
    )

    appointment = forms.DateTimeField(
        widget=forms.DateTimeInput(attrs={'type': 'datetime-local'}),
        error_messages={'required': 'Please select an appointment date and time'}
    )

    country = forms.ChoiceField(
        choices=COUNTRY_CHOICES,
        error_messages={'required': 'Please select a country'}
    )

    email = forms.EmailField(
        error_messages={
            'required': 'Email is required',
            'invalid': 'Please enter a valid email address'
        }
    )

    phone = forms.CharField(
        max_length=15,
        widget=forms.NumberInput,
        error_messages={'required': 'Phone number is required'}
    )

    resume = forms.FileField(
        widget=forms.FileInput(attrs={
            'accept': '.pdf,.jpg,.jpeg,.png,.doc,.docx',
        }),
        error_messages={'required': 'Please upload a résumé'}
    )

    password = forms.CharField(
        widget=forms.PasswordInput,
        error_messages={'required': 'Password is required'}
    )

    confirm_password = forms.CharField(
        widget=forms.PasswordInput,
        error_messages={'required': 'Password confirmation is required'}
    )

    def clean_appointment(self):
        """Validate that the appointment is not in the past."""
        appointment = self.cleaned_data.get('appointment')
        if appointment < timezone.now():
            raise forms.ValidationError(
                'Appointment date and time cannot be in the past'
            )
        return appointment

    def clean_phone(self):
        """Validate phone number format."""
        phone = self.cleaned_data.get('phone')
        phone_regex = r'^(?:9\d{9}|01\d{7})$'
        if not re.match(phone_regex, phone):
            raise forms.ValidationError(
                'Please enter a valid phone number (9_________ or 01_______)'
            )
        return phone

    def clean_resume(self):
        """Validate résumé file type and size."""
        resume = self.cleaned_data.get('resume')
        allowed_extensions = ['pdf', 'jpg', 'jpeg', 'png', 'doc', 'docx']
        extension = resume.name.split('.')[-1].lower()
        if extension not in allowed_extensions:
            raise forms.ValidationError('Unsupported file format')

        max_size = 2 * 1024 * 1024  # 2 MB in bytes
        if resume.size > max_size:
            raise forms.ValidationError('File size must be less than 2 MB')
        return resume

    def clean_password(self):
        """Validate password strength."""
        password = self.cleaned_data.get('password')
        password_regex = r'^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^a-zA-Z\d\s]).{8,}$'
        if not re.match(password_regex, password):
            raise forms.ValidationError(
                'Password must be at least 8 characters long and include '
                'one uppercase letter, one lowercase letter, one digit, '
                'and one symbol'
            )
        return password

    def clean(self):
        """Validate that the confirmation password matches the password."""
        cleaned_data = super().clean()
        password = cleaned_data.get('password')
        confirm_password = cleaned_data.get('confirm_password')

        if password != confirm_password:
            self.add_error(
                'confirm_password',
                'Confirmation password does not match the password'
            )
        return cleaned_data
```

_Listing 3.103: Complete registration form with field-level and cross-field validation._

**Step 4: Create the view** in `registration/views.py`:

```python
from django.shortcuts import render, redirect
from django.contrib import messages
from django.contrib.auth.hashers import make_password
from .forms import RegistrationForm
from .models import Registration


def registration_form(request):
    """Handle registration form display and submission."""
    if request.method == 'POST':
        form = RegistrationForm(request.POST, request.FILES)

        if form.is_valid():
            data = form.cleaned_data
            registration = Registration(
                name=data['name'],
                gender=data['gender'],
                hobbies=data['hobbies'],
                appointment=data['appointment'],
                country=data['country'],
                email=data['email'],
                phone=data['phone'],
                resume=data['resume'],
                password=make_password(data['password']),
            )
            registration.save()

            messages.success(request, 'Registration submitted successfully!')
            return redirect('registration:form')
    else:
        form = RegistrationForm()

    return render(request, 'registration/form.html', {'form': form})
```

_Listing 3.104: Registration view handling both GET and POST requests._

Note the use of `request.FILES` as the second argument to the form constructor. This is required for forms that include file upload fields (`enctype="multipart/form-data"`). The `make_password()` function from `django.contrib.auth.hashers` securely hashes the password before storing it in the database.

**Step 5: Configure URLs.** Create `registration/urls.py` and update `config/urls.py`:

```python
# registration/urls.py
from django.urls import path
from . import views

app_name = 'registration'

urlpatterns = [
    path('', views.registration_form, name='form'),
]
```

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('registration/', include('registration.urls')),
]

# Serve media files during development
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

_Listing 3.105: URL configurations for the registration app._

The `app_name` variable enables URL namespacing, allowing URLs to be referenced as `'registration:form'` rather than just `'form'`. The `static()` helper at the bottom of the project URLs serves uploaded media files during development (in production, media files are served by the web server directly).

**Step 6: Create the template** (`registration/templates/registration/form.html`):

```html
<pre>
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <title>Form Validation (Django)</title>
        <style>
            .errorlist {
                color: red;
            }
            .alert {
                padding: 1rem;
                border-radius: 4px;
                margin-bottom: 1rem;
                text-align: center;
            }
            .alert-success {
                background: #d1fae5;
                color: #065f46;
            }
            .alert-error {
                background: #fee2e2;
                color: #991b1b;
            }
        </style>
    </head>
    <body>
        <div class="container">
            <h1>Registration Form</h1>
            {% if messages %}
                {% for message in messages %}<div class="alert alert-{{ message.tags }}">{{ message }}</div>{% endfor %}
            {% endif %}
            <form id="registrationForm"
                  method="POST"
                  action="{% url 'registration:form' %}"
                  enctype="multipart/form-data"
                  onsubmit="return handleSubmit();">
                {% csrf_token %}
                {{ form.as_p }}
                <button type="submit" class="btn">Submit</button>
            </form>
        </div>
        <script>
            function handleSubmit() {
                const form = document.getElementById("registrationForm");
                const formData = new FormData(form);
                const name = formData.get('name');

                if (!name) {
                    alert("Name is required");
                    return false;
                }
                return true;
            }
        </script>
    </body>
</html>
</pre>
```

_Listing 3.106: Registration form template with inline styles and client-side validation._

The template combines Django's server-side form rendering (`{{ form.as_p }}`) with a simple client-side validation function using JavaScript. The `enctype="multipart/form-data"` attribute on the `<form>` element is essential for file uploads. Django's messages framework displays success or error notifications after form submission.

**Running the project:**

```bash
python manage.py runserver
```

_Listing 3.107: Starting the development server._

Navigate to `http://127.0.0.1:8000/registration/` to test the registration form. Submitting the form triggers both client-side (JavaScript) and server-side (Django form validation) checks. If validation fails, the form is re-rendered with error messages next to the invalid fields. If validation succeeds, the data is saved to the database and a success message is displayed.

---

## 3.9 Sessions and Cookies

### 3.9.1 Cookies

HTTP is a stateless protocol—each request is independent and carries no memory of previous interactions. Cookies provide one mechanism for maintaining state across requests. A cookie is a small piece of data (up to approximately 4 KB) that the server sends to the client's browser. The browser stores the cookie and automatically includes it in every subsequent request to the same domain.

Key characteristics of cookies:

- Stored on the client (in the browser).
- Automatically attached to every HTTP request to the originating domain.
- Accessible by JavaScript unless the `HttpOnly` flag is set.
- Can be configured with an expiration date or a maximum age.
- Limited to approximately 4 KB per cookie.

### 3.9.2 Cookie Attributes

_Table 3.15: Standard cookie attributes._

| Attribute    | Description                                                        |
| :----------- | :----------------------------------------------------------------- |
| `name=value` | The key-value data stored in the cookie                            |
| `Expires`    | The date and time at which the cookie expires                      |
| `Max-Age`    | The cookie's lifetime in seconds                                   |
| `Domain`     | The domain(s) that may access the cookie                           |
| `Path`       | The URL path(s) for which the cookie is valid                      |
| `Secure`     | Restricts transmission to HTTPS connections only                   |
| `HttpOnly`   | Prevents JavaScript from accessing the cookie (mitigates XSS)      |
| `SameSite`   | Controls cross-site request behaviour (`Strict`, `Lax`, or `None`) |

### 3.9.3 Working with Cookies in Django

**Setting cookies.** Cookies are set on the response object using the `set_cookie()` method. The `max_age` parameter specifies the cookie's lifetime in seconds:

```python
# views.py
from django.http import HttpResponse


def set_cookie(request):
    response = HttpResponse("Cookie Set!")

    # Set a cookie that expires in 30 days
    response.set_cookie('user', 'John Doe', max_age=86400 * 30)

    # Set additional cookies
    response.set_cookie('theme', 'dark', max_age=86400 * 30)
    response.set_cookie('language', 'en', max_age=86400 * 30)

    # Secure cookie with all security flags enabled
    # response.set_cookie(
    #     'session_token',
    #     token_value,
    #     max_age=86400 * 30,
    #     secure=True,       # Transmit only over HTTPS
    #     httponly=True,      # Inaccessible to JavaScript
    #     samesite='Strict'   # Prevents cross-site sending
    # )

    return response
```

_Listing 3.108: Setting cookies in a Django view._

**Accessing cookies.** Cookies sent by the client are available through the `request.COOKIES` dictionary:

```python
# views.py
from django.http import HttpResponse


def get_cookie(request):
    user = request.COOKIES.get('user')

    if user:
        return HttpResponse(f"Welcome {user}")
    else:
        return HttpResponse("Cookie not set.")
```

_Listing 3.109: Accessing cookies from the request._

**Deleting cookies.** A cookie is deleted by calling `delete_cookie()` on the response object, which instructs the browser to remove it:

```python
# views.py
from django.http import HttpResponse


def delete_cookie(request):
    response = HttpResponse("Cookie Deleted!")
    response.delete_cookie('user')
    return response
```

_Listing 3.110: Deleting a cookie._

### 3.9.4 Sessions

While cookies store data on the client, sessions store data on the server. A session associates a unique identifier (the session ID) with server-side data. The session ID itself is stored in a cookie on the client's browser and is sent with every request, allowing the server to retrieve the corresponding data.

Common use cases for sessions include:

- Keeping users logged in across requests.
- Storing shopping cart contents.
- Remembering user preferences and settings.
- Tracking progress through multi-step forms (wizards).

### 3.9.5 How Sessions Work

The session workflow proceeds as follows:

1. The user makes an initial request to the server.
2. The server creates a unique session ID and stores it (along with an empty data dictionary) in its session backend (database, cache, or file system).
3. The server sends the session ID to the browser in a cookie (typically named `sessionid`).
4. The browser stores the cookie and includes it in every subsequent request.
5. On each request, the server reads the session ID from the cookie and retrieves the associated data from the session backend.
6. The server can read, modify, or delete the session data as needed.

Django enables sessions by default. The `django.contrib.sessions` app and `SessionMiddleware` are included in new projects automatically.

### 3.9.6 Session Configuration

Session behaviour can be customised in `settings.py`:

```python
# settings.py

# Session lifetime in seconds (default: 2 weeks)
SESSION_COOKIE_AGE = 86400 * 30    # 30 days

# Whether the session expires when the browser closes
SESSION_EXPIRE_AT_BROWSER_CLOSE = False
```

_Listing 3.111: Configuring session settings._

### 3.9.7 Using Sessions in Django

**Storing data in a session:**

```python
request.session['username'] = username
```

**Retrieving data from a session:**

```python
username = request.session.get('username', 'Guest')
```

**Clearing all session data:**

```python
request.session.flush()    # Removes all session data and deletes the session
```

_Listing 3.112: Basic session operations — store, retrieve, and clear._

_Table 3.16: Django session methods._

| Method                                | Description                                 |
| :------------------------------------ | :------------------------------------------ |
| `request.session['key'] = value`      | Store a value in the session                |
| `request.session.get('key')`          | Retrieve a value (returns `None` if absent) |
| `request.session.get('key', default)` | Retrieve a value with a default             |
| `del request.session['key']`          | Delete a specific key from the session      |
| `request.session.flush()`             | Clear all session data                      |
| `request.session.set_expiry(seconds)` | Set the session expiration time             |

### 3.9.8 Sessions versus Cookies

_Table 3.17: Comparison of cookies and sessions._

| Aspect          | Cookies                      | Sessions                   |
| :-------------- | :--------------------------- | :------------------------- |
| **Storage**     | Client (browser)             | Server                     |
| **Size Limit**  | ~4 KB per cookie             | No practical limit         |
| **Security**    | Visible and editable by user | Hidden from user           |
| **Data Access** | Accessible by JavaScript     | Server-side access only    |
| **Use Case**    | Preferences, theme, language | User identity, cart, state |

> **Note:** In practice, sessions and cookies are used together. The session ID is stored in a cookie, while the actual session data resides on the server. This provides the convenience of cookies (automatic transmission with each request) with the security of server-side storage (the user cannot read or tamper with the data).

---

## 3.10 Authentication and Authorisation

### 3.10.1 Authentication versus Authorisation

Authentication and authorisation are related but distinct security concepts:

_Table 3.18: Authentication versus authorisation._

| Concept            | Question           | Purpose                          |
| :----------------- | :----------------- | :------------------------------- |
| **Authentication** | "Who are you?"     | Verify the user's identity       |
| **Authorisation**  | "What can you do?" | Determine the user's permissions |

Authentication must occur before authorisation—a user's identity must be established before the system can determine what actions they are permitted to perform.

### 3.10.2 The Authentication Flow

A typical authentication flow proceeds as follows:

1. The user submits credentials (username and password) via a login form.
2. The server verifies the credentials against the database.
3. If the credentials are valid, the server creates a session and stores the user's identity. If the credentials are invalid, the server returns an error message.
4. The session ID is sent to the client as a cookie.
5. The client includes the session cookie in all subsequent requests.
6. The server verifies the session on each request to confirm the user's identity.

### 3.10.3 Implementing a Login System — A Complete Walkthrough

The following walkthrough demonstrates a custom login system using Django sessions and hashed passwords. The application includes login, dashboard, logout, and registration functionality.

**Step 1: Define the Student model.**

```python
# models.py
from django.db import models


class Student(models.Model):
    username = models.CharField(max_length=100, unique=True)
    password = models.CharField(max_length=100)
    name = models.CharField(max_length=200)
    email = models.EmailField()

    def __str__(self):
        return self.username
```

_Listing 3.113: Student model for the authentication system._

```bash
python manage.py makemigrations
python manage.py migrate
```

_Listing 3.114: Running migrations for the Student model._

**Step 2: Create the login, dashboard, and logout views.** The login view uses `check_password()` from `django.contrib.auth.hashers` to verify the submitted password against the stored hash. Upon successful authentication, the student's ID and name are stored in the session:

```python
# views.py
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

_Listing 3.115: Login, dashboard, and logout views using sessions._

> **Security note:** The `check_password()` function compares a plain-text password against a hashed value. Passwords must never be stored in plain text; they should always be hashed using `make_password()` before being saved to the database.

**Step 3: Create the login template.**

```html
<!-- templates/myauthapp/login.html -->
<!DOCTYPE html>
<html>
  <head>
    <title>Student Login</title>
  </head>
  <body>
    <h1>Student Login</h1>

    {% if error %}
    <p style="color: red;">{{ error }}</p>
    {% endif %}

    <form method="POST">
      {% csrf_token %}
      <label>Username:</label>
      <input type="text" name="username" required /><br /><br />

      <label>Password:</label>
      <input type="password" name="password" required /><br /><br />

      <button type="submit">Login</button>
    </form>
  </body>
</html>
```

_Listing 3.116: Login template._

**Step 4: Create the dashboard template.**

```html
<pre>
<!-- templates/myauthapp/dashboard.html -->
<!DOCTYPE html>
<html>
  <head>
    <title>Dashboard</title>
  </head>
  <body>
    <h1>Welcome {{ name }}</h1>
    <p>You have successfully logged in.</p>
    <a href="{% url 'logout' %}">Logout</a>
  </body>
</html>
</pre>
```

_Listing 3.117: Dashboard template with logout link._

**Step 5: Configure URLs.**

```python
# app-level urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('login/', views.student_login, name='login'),
    path('dashboard/', views.dashboard, name='dashboard'),
    path('logout/', views.logout, name='logout'),
]
```

```python
# project-level urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('auth/', include('myauthapp.urls')),
]
```

_Listing 3.118: URL configurations for the authentication app._

**Step 6: Create a test user.** Use the Django shell to create a student with a hashed password:

```python
# In the Django shell (python manage.py shell)
from django.contrib.auth.hashers import make_password
from myauthapp.models import Student

Student.objects.create(
    username="b2rsp",
    password=make_password("password123"),
    name="Bidur",
    email="bidur@example.com"
)
```

_Listing 3.119: Creating a test user with a hashed password via the Django shell._

Navigate to `http://127.0.0.1:8000/auth/login/` to test the login functionality.

### 3.10.4 Adding a Registration View

A registration view allows new users to create accounts through the web interface rather than through the Django shell:

```python
# views.py
from django.contrib.auth.hashers import check_password, make_password
from .models import Student


def student_register(request):
    if request.method == 'POST':
        username = request.POST.get('username')
        password = request.POST.get('password')
        confirm_password = request.POST.get('confirm_password')
        name = request.POST.get('name')
        email = request.POST.get('email')

        # Validate required fields
        if not username or not password or not confirm_password or not name or not email:
            return render(request, 'myauthapp/register.html', {
                'error': 'All fields are required'
            })

        # Validate password confirmation
        if password != confirm_password:
            return render(request, 'myauthapp/register.html', {
                'error': 'Passwords do not match'
            })

        # Check for duplicate username
        if Student.objects.filter(username=username).exists():
            return render(request, 'myauthapp/register.html', {
                'error': 'Username already exists'
            })

        # Check for duplicate email
        if Student.objects.filter(email=email).exists():
            return render(request, 'myauthapp/register.html', {
                'error': 'Email already registered'
            })

        # Create the student with a hashed password
        Student.objects.create(
            username=username,
            password=make_password(password),
            name=name,
            email=email
        )

        return render(request, 'myauthapp/register.html', {
            'success': 'Account created successfully! You can now login.'
        })

    return render(request, 'myauthapp/register.html')
```

_Listing 3.120: Student registration view with validation._

**Registration template:**

```html
<pre>
<!-- templates/myauthapp/register.html -->
<!DOCTYPE html>
<html>
    <head>
        <title>Student Registration</title>
    </head>
    <body>
        <h1>Create Account</h1>
        {% if error %}<p style="color: red;">{{ error }}</p>{% endif %}
        {% if success %}
            <p style="color: green;">{{ success }}</p>
            <a href="{% url 'login' %}">Go to Login</a>
        {% else %}
            <form method="POST">
                {% csrf_token %}
                <label>Username:</label>
                <input type="text" name="username" required />
                <br /><br />
                <label>Full Name:</label>
                <input type="text" name="name" required />
                <br /><br />
                <label>Email:</label>
                <input type="email" name="email" required />
                <br /><br />
                <label>Password:</label>
                <input type="password" name="password" required />
                <br /><br />
                <label>Confirm Password:</label>
                <input type="password" name="confirm_password" required />
                <br /><br />
                <button type="submit">Register</button>
            </form>
            <p>
                Already have an account? <a href="{% url 'login' %}">Login here</a>
            </p>
        {% endif %}
    </body>
</html>
</pre>
```

_Listing 3.121: Registration template with conditional rendering._

**Update the URL configuration** to include the registration endpoint:

```python
# app-level urls.py
urlpatterns = [
    path('login/', views.student_login, name='login'),
    path('register/', views.student_register, name='register'),
    path('dashboard/', views.dashboard, name='dashboard'),
    path('logout/', views.logout, name='logout'),
]
```

_Listing 3.122: Updated URL configuration with registration._

---

## 3.11 Practical Exercises

This section presents a collection of practical exercises that consolidate the concepts covered in Sections 3.6 through 3.10. Each exercise specifies a problem statement, validation requirements, and a complete solution comprising the model, form, view, template, and URL configuration.

### 3.11.1 Exercise: Patient Registration Form

**Problem statement.** Create a server-side script to validate and store patient data into a `patients` table with the following fields: name, patient ID, mobile number, gender, address, date of birth, and doctor name. The validation rules are:

- Name, mobile, doctor name, gender, and date of birth are required.
- Mobile number must be 10 digits starting with 98, 97, or 96.
- Date of birth must be in `YYYY-MM-DD` format.

**Model:**

```python
# models.py
from django.db import models


class Patient(models.Model):
    GENDER_CHOICES = [
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
    ]

    name = models.CharField(max_length=200)
    patient_id = models.CharField(max_length=50, unique=True)
    mobile = models.CharField(max_length=10)
    gender = models.CharField(max_length=1, choices=GENDER_CHOICES)
    address = models.TextField(blank=True, null=True)
    dob = models.DateField()
    doctor_name = models.CharField(max_length=200)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return f"{self.name} ({self.patient_id})"
```

_Listing 3.123: Patient model._

**Form with validation:**

```python
# forms.py
from django import forms
import re


class PatientForm(forms.Form):
    GENDER_CHOICES = [
        ('', '-- Select Gender --'),
        ('M', 'Male'),
        ('F', 'Female'),
        ('O', 'Other'),
    ]

    name = forms.CharField(
        max_length=200,
        error_messages={'required': 'Name is required'}
    )

    patient_id = forms.CharField(max_length=50, required=False)

    mobile = forms.CharField(
        max_length=10,
        error_messages={'required': 'Mobile is required'}
    )

    gender = forms.ChoiceField(
        choices=GENDER_CHOICES,
        error_messages={'required': 'Gender is required'}
    )

    address = forms.CharField(widget=forms.Textarea, required=False)

    dob = forms.CharField(
        error_messages={'required': 'Date of Birth is required'}
    )

    doctor_name = forms.CharField(
        max_length=200,
        error_messages={'required': 'Doctor Name is required'}
    )

    def clean_mobile(self):
        mobile = self.cleaned_data['mobile']
        mobile_regex = r'^(98|97|96)\d{8}$'
        if not re.match(mobile_regex, mobile):
            raise forms.ValidationError(
                'Mobile must be 10 digits and start with 98, 97, or 96'
            )
        return mobile

    def clean_dob(self):
        dob = self.cleaned_data['dob']
        dob_regex = r'^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$'
        if not re.match(dob_regex, dob):
            raise forms.ValidationError(
                'Date of Birth must be in YYYY-MM-DD format'
            )
        from datetime import datetime
        try:
            dob_date = datetime.strptime(dob, '%Y-%m-%d').date()
        except ValueError:
            raise forms.ValidationError('Invalid calendar date')
        return dob_date
```

_Listing 3.124: Patient form with mobile and date-of-birth validation._

**View:**

```python
# views.py
from django.shortcuts import render, redirect
from django.contrib import messages
from .forms import PatientForm
from .models import Patient
import uuid


def patient_registration(request):
    if request.method == 'POST':
        form = PatientForm(request.POST)

        if form.is_valid():
            patient_id = form.cleaned_data.get('patient_id')
            if not patient_id:
                patient_id = 'PAT-' + str(uuid.uuid4())[:8].upper()

            patient = Patient(
                name=form.cleaned_data['name'],
                patient_id=patient_id,
                mobile=form.cleaned_data['mobile'],
                gender=form.cleaned_data['gender'],
                address=form.cleaned_data.get('address', ''),
                dob=form.cleaned_data['dob'],
                doctor_name=form.cleaned_data['doctor_name'],
            )
            patient.save()

            messages.success(request, 'Patient registered successfully!')
            return redirect('patient_list')
    else:
        form = PatientForm()

    return render(request, 'patient/patient_form.html', {'form': form})


def patient_list(request):
    patients = Patient.objects.all()
    return render(request, 'patient/patient_list.html', {'patients': patients})
```

_Listing 3.125: Patient registration and list views._

**Form template:**

```html
<pre>
<!-- templates/patient/patient_form.html -->
<!DOCTYPE html>
<html>
    <head>
        <title>Patient Registration</title>
        <style>
            .errorlist { color: red; }
            input, select, textarea { padding: 8px; width: 300px; }
        </style>
    </head>
    <body>
        <h1>Patient Registration Form</h1>
        <form method="post">
            {% csrf_token %}
            {{ form.as_p }}
            <button type="submit">Submit</button>
        </form>
    </body>
</html>
</pre>
```

_Listing 3.126: Patient registration form template._

**List template:**

```html
<pre>
<!-- templates/patient/patient_list.html -->
<!DOCTYPE html>
<html>
    <head>
        <title>Patient List</title>
        <style>
        table { margin-top: 20px; border-collapse: collapse; }
        th, td { border: 1px solid black; padding: 10px; }
        </style>
    </head>
    <body>
        <h1>Registered Patients</h1>
        <a href="{% url 'patient_register' %}">+ Add New Patient</a>
        <table>
            <tr>
                <th>Patient ID</th>
                <th>Name</th>
                <th>Mobile</th>
                <th>Gender</th>
                <th>DOB</th>
                <th>Doctor</th>
            </tr>
            {% for patient in patients %}
                <tr>
                    <td>{{ patient.patient_id }}</td>
                    <td>{{ patient.name }}</td>
                    <td>{{ patient.mobile }}</td>
                    <td>{{ patient.get_gender_display }}</td>
                    <td>{{ patient.dob }}</td>
                    <td>{{ patient.doctor_name }}</td>
                </tr>
            {% empty %}
                <tr>
                    <td colspan="6">No patients registered yet.</td>
                </tr>
            {% endfor %}
        </table>
    </body>
</html>
</pre>
```

_Listing 3.127: Patient list template with tabular display._

**URL configuration:**

```python
# app-level urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('register/', views.patient_registration, name='patient_register'),
    path('', views.patient_list, name='patient_list'),
]
```

```python
# project-level urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('patient/', include('patient.urls')),
]
```

_Listing 3.128: URL configurations for the patient app._

### 3.11.2 Exercise: User Registration with Username and Password Validation

**Problem statement.** Design a registration form and write the corresponding server-side code to store user data after satisfying the following validation rules:

- Full name must not exceed 40 characters.
- Email address must be a valid email.
- Username must start with one or more letters followed by one or more digits.
- Password must be at least 8 characters long.

**Model:**

```python
# models.py
from django.db import models


class User(models.Model):
    full_name = models.CharField(max_length=40)
    email = models.EmailField(unique=True)
    username = models.CharField(max_length=100, unique=True)
    password = models.CharField(max_length=128)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.username
```

_Listing 3.129: User model._

**Form with validation:**

```python
# forms.py
from django import forms
import re


class UserRegistrationForm(forms.Form):
    full_name = forms.CharField(
        max_length=40,
        error_messages={
            'required': 'Full name is required',
            'max_length': 'Full name must be up to 40 characters'
        }
    )

    email = forms.EmailField(
        error_messages={
            'required': 'Email is required',
            'invalid': 'Please enter a valid email address'
        }
    )

    username = forms.CharField(
        max_length=100,
        error_messages={'required': 'Username is required'}
    )

    password = forms.CharField(
        widget=forms.PasswordInput,
        error_messages={'required': 'Password is required'}
    )

    def clean_username(self):
        """Username must start with letters and end with numbers."""
        username = self.cleaned_data.get('username')
        username_regex = r'^[a-zA-Z]+\d+$'
        if not re.match(username_regex, username):
            raise forms.ValidationError(
                'Username must start with letters and end with numbers'
            )
        return username

    def clean_password(self):
        """Password must be at least 8 characters."""
        password = self.cleaned_data.get('password')
        if len(password) < 8:
            raise forms.ValidationError(
                'Password must be more than 8 characters'
            )
        return password
```

_Listing 3.130: User registration form with username pattern and password length validation._

**View:**

```python
# views.py
from django.shortcuts import render, redirect
from django.contrib import messages
from django.contrib.auth.hashers import make_password
from .forms import UserRegistrationForm
from .models import User


def user_registration(request):
    if request.method == 'POST':
        form = UserRegistrationForm(request.POST)

        if form.is_valid():
            email = form.cleaned_data['email']
            if User.objects.filter(email=email).exists():
                form.add_error('email', 'Email already registered')
                return render(request, 'user/user_form.html', {'form': form})

            username = form.cleaned_data['username']
            if User.objects.filter(username=username).exists():
                form.add_error('username', 'Username already taken')
                return render(request, 'user/user_form.html', {'form': form})

            user = User(
                full_name=form.cleaned_data['full_name'],
                email=email,
                username=username,
                password=make_password(form.cleaned_data['password']),
            )
            user.save()

            messages.success(request, 'User registered successfully!')
            return redirect('user_list')
    else:
        form = UserRegistrationForm()

    return render(request, 'user/user_form.html', {'form': form})


def user_list(request):
    users = User.objects.all()
    return render(request, 'user/user_list.html', {'users': users})
```

_Listing 3.131: User registration view with duplicate checks._

**Form template:**

```html
<pre>
<!-- templates/user/user_form.html -->
<!DOCTYPE html>
<html>
    <head>
        <title>User Registration</title>
        <style>
            .errorlist { color: red; }
            input, select, textarea { padding: 8px; width: 300px; }
        </style>
    </head>
    <body>
        <h1>User Registration Form</h1>
        <form method="post">
            {% csrf_token %}
            {{ form.as_p }}
            <button type="submit">Submit</button>
        </form>
    </body>
</html>
</pre>
```

_Listing 3.132: User registration form template._

**List template:**

```html
<pre>
<!-- templates/user/user_list.html -->
<!DOCTYPE html>
<html>
    <head>
        <title>User List</title>
        <style>
        table { margin-top: 20px; border-collapse: collapse; }
        th, td { border: 1px solid black; padding: 10px; }
        </style>
    </head>
    <body>
        <h1>Registered Users</h1>
        <a href="{% url 'user_register' %}">+ Add New User</a>
        <table>
            <tr>
                <th>ID</th>
                <th>Full Name</th>
                <th>Email</th>
                <th>Username</th>
                <th>Created At</th>
            </tr>
            {% for user in users %}
                <tr>
                    <td>{{ user.id }}</td>
                    <td>{{ user.full_name }}</td>
                    <td>{{ user.email }}</td>
                    <td>{{ user.username }}</td>
                    <td>{{ user.created_at }}</td>
                </tr>
            {% empty %}
                <tr>
                    <td colspan="5">No users registered yet.</td>
                </tr>
            {% endfor %}
        </table>
    </body>
</html>
</pre>
```

_Listing 3.133: User list template._

**URL configuration:**

```python
# app-level urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('register/', views.user_registration, name='user_register'),
    path('', views.user_list, name='user_list'),
]
```

```python
# project-level urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('user/', include('user.urls')),
]
```

_Listing 3.134: URL configurations for the user app._

### 3.11.3 Exercise: File Upload with Validation

**Problem statement.** Write a Django view to upload a file and validate:

- The file extension must be an image format (JPG, JPEG, PNG, or GIF only).
- The file size must be less than 2 MB.

**Model:**

```python
# models.py
from django.db import models


class UploadedFile(models.Model):
    file = models.FileField(upload_to='uploads/')
    uploaded_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.file.name
```

_Listing 3.135: UploadedFile model._

**Form with validation:**

```python
# forms.py
from django import forms


class FileUploadForm(forms.Form):
    file = forms.FileField(
        error_messages={'required': 'Please select a file to upload!'}
    )

    def clean_file(self):
        file = self.cleaned_data.get('file')

        # Validate file extension
        allowed_extensions = ['jpg', 'jpeg', 'png', 'gif']
        file_extension = file.name.split('.')[-1].lower()
        if file_extension not in allowed_extensions:
            raise forms.ValidationError(
                f'Invalid file type. Allowed: {", ".join(allowed_extensions)}'
            )

        # Validate file size (max 2 MB)
        max_size = 2 * 1024 * 1024
        if file.size > max_size:
            raise forms.ValidationError('File size must be less than 2 MB')

        return file
```

_Listing 3.136: File upload form with extension and size validation._

**View:**

```python
# views.py
from django.shortcuts import render, redirect
from django.contrib import messages
from .forms import FileUploadForm
from .models import UploadedFile


def upload_file(request):
    if request.method == 'POST':
        form = FileUploadForm(request.POST, request.FILES)

        if form.is_valid():
            uploaded_file = UploadedFile(
                file=form.cleaned_data['file']
            )
            uploaded_file.save()

            messages.success(request, 'File uploaded successfully!')
            return redirect('upload_success')
    else:
        form = FileUploadForm()

    return render(request, 'fileupload/upload.html', {'form': form})


def upload_success(request):
    files = UploadedFile.objects.all().order_by('-uploaded_at')
    return render(request, 'fileupload/success.html', {'files': files})
```

_Listing 3.137: File upload and success views._

**Upload template:**

```html
<pre>
<!-- templates/fileupload/upload.html -->
<!DOCTYPE html>
<html>
    <head>
        <title>File Upload</title>
        <style>
            .errorlist { color: red; }
        </style>
    </head>
    <body>
        <h1>Upload File</h1>
        <form method="post" enctype="multipart/form-data">
            {% csrf_token %}
            {{ form.as_p }}
            <p style="color: gray; font-size: 0.9em;">Allowed: JPG, JPEG, PNG, GIF (Max 2 MB)</p>
            <button type="submit">Upload</button>
        </form>
    </body>
</html>
</pre>
```

_Listing 3.138: File upload template._

> **Important:** The `enctype="multipart/form-data"` attribute on the `<form>` element is essential when the form includes file upload fields. Without it, the browser sends only the filename rather than the file contents. The view must also pass `request.FILES` as the second argument to the form constructor.

**Success template:**

```html
<pre>
<!-- templates/fileupload/success.html -->
<!DOCTYPE html>
<html>
    <head>
        <title>Upload Success</title>
    </head>
    <body>
        <h2>Uploaded Files</h2>
        <a href="{% url 'upload_file' %}">Upload Another</a>
        <ul>
            {% for file in files %}
                <li>
                    <a href="{{ file.file.url }}" target="_blank">{{ file.file.name }}</a>
                    ({{ file.uploaded_at }})
                </li>
            {% empty %}
                <li>No files uploaded yet.</li>
            {% endfor %}
        </ul>
    </body>
</html>
</pre>
```

_Listing 3.139: Upload success template listing all uploaded files._

**URL and media configuration:**

```python
# app-level urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.upload_file, name='upload_file'),
    path('success/', views.upload_success, name='upload_success'),
]
```

```python
# project-level urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('upload/', include('fileupload.urls')),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

_Listing 3.140: URL and media configurations for the file upload app._

```python
# settings.py
import os

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

_Listing 3.141: Media settings for file uploads._

---
