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
