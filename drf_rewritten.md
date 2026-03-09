# Chapter 4: Web Services and APIs

## 4.1 API Fundamentals

### 4.1.1 What Is an API?

An API (Application Programming Interface) is a set of rules, protocols, and tools that allows different software applications to communicate with one another. An API defines what operations are available, how to request those operations (which URL to call, what data to send), and what format the response will be in.

APIs act as intermediaries that enable software components to interact without requiring knowledge of each other's internal workings. This level of abstraction is powerful—it allows developers to consume complex services without understanding their complete implementation.

### 4.1.2 Types of APIs

There are several categories of APIs based on their accessibility and intended audience:

**Open APIs (Public APIs).** Open APIs are publicly available and can be used by any developer. They typically require registration and an API key for access control and rate limiting. Examples include the Twitter API for tweet and user data, the Google Maps API for location services, and the OpenWeatherMap API for weather information.

**Internal APIs (Private APIs).** Internal APIs are used within an organisation to connect different internal systems. They are not exposed to external developers and are designed to improve productivity and data sharing among internal teams. For example, a company might maintain an internal API that connects its HR system with its payroll system.

**Partner APIs.** Partner APIs are shared with specific business partners under agreed terms. They require special authorisation and are used for business-to-business (B2B) integrations. An example would be an e-commerce platform sharing an API with its payment processor.

**Composite APIs.** Composite APIs combine multiple API calls into a single request. They are useful when a client needs data from several sources. Instead of making five separate API calls, a composite API bundles them together, reducing network overhead and improving performance.

### 4.1.3 Why APIs Are Used

APIs serve several critical functions in modern software development:

**Modularity and separation of concerns.** APIs enable modular systems where each component has a specific responsibility. The frontend focuses on user interface and experience while the backend handles data processing and business logic. This separation makes systems easier to develop, test, and maintain.

**Reusability.** A single backend API can serve a web application, a mobile app, a desktop application, and third-party integrations. This eliminates code duplication and ensures consistency across platforms.

**Scalability.** APIs enable horizontal scaling. As demand grows, multiple instances of the API server can be deployed behind a load balancer, and individual endpoints can be scaled independently based on usage patterns.

**Integration.** APIs make it possible to integrate with external services without building everything from scratch. Payment processing (Stripe), email delivery (SendGrid), and mapping (Google Maps) are all available through APIs, dramatically accelerating development.

**Security and access control.** Rather than granting direct database access, APIs expose specific endpoints with defined permissions, allowing fine-grained control over who can access what data and what operations they can perform.

**Platform independence.** APIs abstract away implementation details. A client written in JavaScript can communicate with a server written in Python, which stores data in PostgreSQL—the client needs only to know how to make HTTP requests.

### 4.1.4 Synchronous versus Asynchronous Communication

**Synchronous communication** blocks execution until a response is received. In early web development, page interactions were synchronous—clicking a link would freeze the browser until the new page loaded.

**Asynchronous communication** allows the application to remain interactive while waiting for a response. Modern web applications use AJAX (Asynchronous JavaScript and XML) and the Fetch API to make asynchronous requests, enabling dynamic page updates without full page reloads.

---

## 4.2 REST Principles and Design

### 4.2.1 What Is REST?

REST (Representational State Transfer) is an architectural style for designing networked applications. It was introduced by Roy Fielding in his doctoral dissertation in 2000. REST is not a protocol or a standard—it is a set of architectural constraints that, when applied to web services, create systems that are scalable, flexible, and easy to understand.

A RESTful API is an API that adheres to REST principles. It uses HTTP as its communication protocol and follows specific conventions for how resources are identified, accessed, and manipulated. REST has become the dominant architectural style for web APIs because it leverages the existing infrastructure of the web—HTTP, URLs, and caching mechanisms—and provides an intuitive way to model operations on data.

### 4.2.2 The Six Constraints of REST

Roy Fielding defined six architectural constraints that characterise REST:

**1. Client-Server Architecture.** The client and server must be separate and independent. The client handles the user interface and user experience; the server handles data storage, business logic, and security. This separation allows each to evolve independently—the frontend can be completely rewritten without modifying the backend, and vice versa.

**2. Statelessness.** Each request from the client must contain all the information needed to process that request. The server does not store any client state between requests. If authentication is required, the client must include authentication credentials (such as a token) with every request.

Statelessness provides three key benefits:

- **Scalability** — any server instance can handle any request because there is no session state to maintain.
- **Reliability** — if a server fails, requests can be routed to another server without losing state.
- **Simplicity** — the server does not need complex session management logic.

```text
Request 1: GET /api/users/123
Headers: Authorization: Bearer abc123token

Request 2: GET /api/users/123/posts
Headers: Authorization: Bearer abc123token
```

_Listing 4.1: Each request includes the authentication token independently._

**3. Cacheability.** Responses must explicitly or implicitly define themselves as cacheable or non-cacheable. If a response is cacheable, clients can reuse it for equivalent future requests, reducing server load and improving performance. HTTP provides caching mechanisms through headers such as `Cache-Control`, `Expires`, and `ETag`.

```text
HTTP/1.1 200 OK
Cache-Control: max-age=3600
ETag: "abc123"
```

_Listing 4.2: Cache headers indicating a response is valid for one hour._

**4. Uniform Interface.** This is the fundamental constraint that distinguishes REST from other architectural styles. A uniform interface simplifies and decouples the architecture, enabling each part to evolve independently. The uniform interface has four sub-constraints:

- **Identification of resources** — resources are identified by URIs (Uniform Resource Identifiers). Each resource (a user, a product, an order) has a unique URI.
- **Manipulation of resources through representations** — when a client holds a representation of a resource (such as a JSON object), it has sufficient information to modify or delete that resource.
- **Self-descriptive messages** — each message contains enough information to describe how to process it, including content type, caching headers, and status codes.
- **Hypermedia as the Engine of Application State (HATEOAS)** — responses include links to related resources and available actions, enabling clients to navigate the API by following these links.

**5. Layered System.** The architecture can be composed of hierarchical layers, with each layer only aware of the layer immediately adjacent to it. A client cannot determine whether it is connected directly to the server or to an intermediary. This allows for load balancers, proxies, caching layers, and authentication gateways.

---

## 4.3 HTTP Verbs

REST APIs use standard HTTP methods to define actions on resources. Each method has specific semantics:

### 4.3.1 GET — Retrieve Resources

GET requests retrieve data without modifying it. They are **safe** (they do not change server state) and **idempotent** (calling the same request multiple times produces the same result).

- Fetching a list: `GET /api/users`
- Fetching a specific resource: `GET /api/users/123`
- Filtering: `GET /api/users?role=admin&active=true`

GET requests can be cached, bookmarked, and their parameters are included in the URL.

### 4.3.2 POST — Create Resources

POST requests create new resources. They are neither safe nor idempotent—each POST typically creates a new resource.

- Creating a user: `POST /api/users`
- Submitting a form: `POST /api/contact`
- Uploading a file: `POST /api/uploads`

The request body contains the resource data. The server typically returns the created resource (with its assigned ID) and a `201 Created` status code.

### 4.3.3 PUT — Replace Resources

PUT requests replace an existing resource entirely. They are idempotent—making the same PUT request multiple times has the same effect as making it once.

- Updating a user: `PUT /api/users/123`
- Replacing a configuration: `PUT /api/settings/notifications`

The client must send the complete resource representation. If the resource does not exist, the server may create it.

### 4.3.4 PATCH — Partial Update

PATCH requests partially modify a resource. Unlike PUT, only the fields that need to change are included in the request body.

- Updating only the email: `PATCH /api/users/123` with body `{"email": "new@email.com"}`
- Changing the status: `PATCH /api/orders/456` with body `{"status": "shipped"}`

PATCH is more efficient than PUT for small updates because it transmits less data.

### 4.3.5 DELETE — Remove Resources

DELETE requests remove a resource. They are idempotent—deleting a resource that has already been deleted returns the same response.

- Deleting a user: `DELETE /api/users/123`
- Removing a cart item: `DELETE /api/cart/items/789`

The server typically returns `204 No Content` or `200 OK` with a confirmation message.

---

## 4.4 Endpoints and URL Design

Good URL design is essential for creating intuitive and maintainable APIs. The following principles guide RESTful URL design:

**1. Use nouns, not verbs.** URLs represent resources (nouns); HTTP methods represent actions (verbs).

_Table 4.1: Good versus bad URL design._

| Good (nouns)        | Bad (verbs)           |
| :------------------ | :-------------------- |
| `GET /users`        | `GET /getUsers`       |
| `POST /users`       | `POST /createUser`    |
| `DELETE /users/123` | `GET /deleteUser/123` |

**2. Use plural nouns.** Use plural nouns for consistency, even when referring to a single resource: `/users`, `/users/123`, `/posts`, `/posts/456`.

**3. Use hierarchy for relationships.** URL hierarchy represents relationships between resources:

- `GET /users/123/posts` — all posts by user 123
- `GET /users/123/posts/456` — post 456 by user 123
- `GET /posts/456/comments` — all comments on post 456

**4. Use query parameters for filtering.** Query strings handle filtering, sorting, and pagination:

- `GET /users?role=admin` — filter by role
- `GET /users?sort=name&order=asc` — sort results
- `GET /users?page=2&limit=20` — pagination
- `GET /products?minPrice=10&maxPrice=100` — range filter

**5. Use consistent naming conventions.** Use lowercase letters and hyphens for multi-word resource names: `/user-profiles`, `/order-items`. Avoid underscores in URLs.

---

## 4.5 Resource Modelling

### 4.5.1 Identifying Resources

Resources are the fundamental units of an API. They typically map to database entities (users, products, orders), business concepts (shopping cart, checkout, payment), or actions that behave like resources (authentication, search results).

### 4.5.2 Resource Relationships

Resources often have relationships:

**One-to-many:** A user has many posts → `/users/123/posts`

**Many-to-many:** Users belong to many groups; groups have many users → `/users/123/groups` or `/groups/456/members`

**Nested versus flat approaches.** Nesting shows hierarchy (`GET /authors/123/books/456/chapters/789`) but can become unwieldy. A common practice is to limit nesting to one or two levels, using flat endpoints with query parameters for deeper filtering (`GET /chapters/789`).

### 4.5.3 HTTP Status Codes

Status codes communicate the result of an API request. They are grouped into categories:

_Table 4.2: Important HTTP status codes for APIs._

| Code | Name                  | Description                                        |
| :--- | :-------------------- | :------------------------------------------------- |
| 200  | OK                    | Request succeeded (GET, PUT, PATCH)                |
| 201  | Created               | Resource created successfully (POST)               |
| 204  | No Content            | Request succeeded, no body returned (DELETE)       |
| 301  | Moved Permanently     | Resource has a new permanent URI                   |
| 304  | Not Modified          | Cached version is still valid                      |
| 400  | Bad Request           | Malformed request (invalid JSON, missing fields)   |
| 401  | Unauthorized          | Authentication required or invalid credentials     |
| 403  | Forbidden             | Authenticated but not authorised for this resource |
| 404  | Not Found             | Resource does not exist                            |
| 405  | Method Not Allowed    | HTTP method not supported for this endpoint        |
| 422  | Unprocessable Entity  | Well-formed request with semantic errors           |
| 429  | Too Many Requests     | Rate limit exceeded                                |
| 500  | Internal Server Error | Generic server error                               |
| 502  | Bad Gateway           | Invalid response from an upstream server           |
| 503  | Service Unavailable   | Server is temporarily unavailable                  |

---

## 4.6 API Structure Best Practices

### 4.6.1 Versioning

APIs evolve over time. Versioning allows changes to be introduced without breaking existing clients. The three most common approaches are:

**URL versioning** (most common and explicit):

```text
/api/v1/users
/api/v2/users
```

**Header versioning:**

```text
GET /api/users
Headers: Api-Version: 2
```

**Query parameter versioning:**

```text
/api/users?version=2
```

_Listing 4.3: Three approaches to API versioning._

### 4.6.2 Consistent Response Format

A uniform response structure across all endpoints improves client-side parsing and error handling:

**Success response:**

```json
{
  "success": true,
  "data": {
    "id": 123,
    "name": "John Doe",
    "email": "john@example.com"
  },
  "message": null
}
```

**Error response:**

```json
{
  "success": false,
  "data": null,
  "message": "User not found",
  "errors": [
    {
      "field": "id",
      "message": "No user exists with id 999"
    }
  ]
}
```

_Listing 4.4: Consistent success and error response formats._

### 4.6.3 Pagination

For large collections, pagination prevents excessive memory usage and reduces response times:

```json
{
    "data": [...],
    "pagination": {
        "currentPage": 2,
        "totalPages": 10,
        "totalItems": 195,
        "itemsPerPage": 20
    }
}
```

_Listing 4.5: Paginated response with metadata._

### 4.6.4 Authentication

Common authentication approaches for APIs include:

- **API Keys** — simple but less secure; included in request headers.
- **Bearer Tokens (JWT)** — more secure; included in the `Authorization` header as `Bearer <token>`.
- **OAuth 2.0** — used for third-party access and delegated permissions.

---

## 4.7 JSON versus XML Data Exchange

### 4.7.1 Introduction to Data Exchange Formats

When APIs communicate, they require a common format for structuring data that both sender and receiver can understand. The two most common formats are JSON (JavaScript Object Notation) and XML (eXtensible Markup Language). The choice of format affects performance, readability, and ease of development.

### 4.7.2 JSON (JavaScript Object Notation)

JSON is a lightweight, text-based data interchange format. Despite its name suggesting a connection to JavaScript, JSON is language-independent and can be used with virtually any programming language. Its simplicity and readability have made it the dominant format for modern web APIs.

**JSON syntax rules:**

1. Data is in name/value pairs: each field name is in double quotes, followed by a colon and a value.
2. Data items are separated by commas.
3. Curly braces `{}` hold objects (collections of key-value pairs).
4. Square brackets `[]` hold arrays (ordered lists of values).
5. Values can be: strings (in double quotes), numbers, booleans (`true`/`false`), `null`, objects, or arrays.
6. Strings must use double quotes (single quotes are not valid in JSON).

_Table 4.3: JSON data types._

| Data Type | Example             | Description                          |
| :-------- | :------------------ | :----------------------------------- |
| String    | `"Hello World"`     | Text enclosed in double quotes       |
| Number    | `42`, `3.14`, `-17` | Integer or floating-point, no quotes |
| Boolean   | `true`, `false`     | Logical true or false                |
| Null      | `null`              | Represents an empty or unknown value |
| Object    | `{"key": "value"}`  | Collection of key-value pairs        |
| Array     | `[1, 2, 3]`         | Ordered list of values               |

**JSON example:**

```json
{
  "id": 1,
  "title": "The Great Gatsby",
  "author": {
    "firstName": "F. Scott",
    "lastName": "Fitzgerald",
    "nationality": "American"
  },
  "year": 1925,
  "genres": ["Fiction", "Classic", "Literary"],
  "available": true,
  "rating": 4.5,
  "publisher": null
}
```

_Listing 4.6: A JSON object demonstrating simple values, a nested object, an array, and a null value._

### 4.7.3 XML (eXtensible Markup Language)

XML is a markup language designed to store and transport data. Unlike HTML (which is designed to display data), XML is designed to describe what the data is. XML was developed by the W3C and was the dominant data exchange format before JSON gained popularity. It remains widely used in enterprise systems, document formats, and configuration files.

**XML syntax rules:**

1. Every XML document must have exactly one root element.
2. Tags are case-sensitive (`<Book>` and `<book>` are different elements).
3. Every opening tag must have a corresponding closing tag or be self-closing.
4. Elements must be properly nested.
5. Attribute values must be quoted.
6. Special characters must be escaped using entity references (`&lt;`, `&gt;`, `&amp;`).

_Table 4.4: XML structure components._

| Component   | Syntax                   | Description                            |
| :---------- | :----------------------- | :------------------------------------- |
| Declaration | `<?xml version="1.0"?>`  | Optional header specifying XML version |
| Element     | `<name>content</name>`   | The basic building block of XML        |
| Attribute   | `<element attr="value">` | Metadata attached to an element        |
| Comment     | `<!-- comment -->`       | Notes that are not processed           |
| CDATA       | `<![CDATA[content]]>`    | Content that should not be parsed      |

**XML example:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<book id="1">
    <title>The Great Gatsby</title>
    <author>
        <firstName>F. Scott</firstName>
        <lastName>Fitzgerald</lastName>
        <nationality>American</nationality>
    </author>
    <year>1925</year>
    <genres>
        <genre>Fiction</genre>
        <genre>Classic</genre>
        <genre>Literary</genre>
    </genres>
    <available>true</available>
    <rating>4.5</rating>
    <publisher/>
</book>
```

_Listing 4.7: An XML document with a root element, nested elements, attributes, and a self-closing empty element._

### 4.7.4 XML Namespaces

XML namespaces provide a mechanism to avoid element name conflicts when combining XML data from different sources. A namespace is declared using the `xmlns` attribute and associates a prefix with a URI.

```xml
<root xmlns:h="https://example.com/fruits"
      xmlns:f="https://example.com/furnitures">

<h:table>
  <h:tr>
    <h:td>Apples</h:td>
    <h:td>Bananas</h:td>
  </h:tr>
</h:table>

<f:table>
  <f:name>African Coffee Table</f:name>
  <f:width>80</f:width>
  <f:length>120</f:length>
</f:table>

</root>
```

_Listing 4.8: XML namespaces preventing element name conflicts between two `table` elements._

In this example, the `h:` prefix identifies elements in the "fruits" namespace and the `f:` prefix identifies elements in the "furnitures" namespace. Without namespaces, the two `<table>` elements would be ambiguous.

### 4.7.5 JSON versus XML — Comparison

_Table 4.5: Detailed comparison of JSON and XML._

| Feature                | JSON                  | XML                        |
| :--------------------- | :-------------------- | :------------------------- |
| Readability            | High (for developers) | Medium                     |
| Verbosity              | Low                   | High                       |
| File Size              | Smaller (~25% less)   | Larger                     |
| Data Types             | Built-in (6 types)    | Text only                  |
| Arrays                 | Native `[]` support   | No native support          |
| Comments               | Not supported         | Supported (`<!-- -->`)     |
| Namespaces             | Not supported         | Full support               |
| Schema Validation      | JSON Schema (newer)   | DTD, XSD, RelaxNG (mature) |
| Parsing Speed          | Faster                | Slower                     |
| JavaScript Integration | Native (`JSON.parse`) | Requires conversion        |
| Metadata (attributes)  | Not supported         | Supported                  |
| Document markup        | Not suitable          | Well suited                |
| Web APIs               | Dominant standard     | Legacy systems             |

**When to use JSON:**

- Web APIs and REST services (the modern standard).
- JavaScript and Node.js applications (native support).
- Mobile applications (smaller payload sizes).
- NoSQL databases (MongoDB, CouchDB store JSON documents).
- Real-time applications (lower parsing overhead).

**When to use XML:**

- Enterprise and legacy systems.
- Document-centric data (books, articles, contracts with mixed content).
- Complex data validation (when strict schema validation is required).
- SOAP web services.
- Data interchange requiring namespaces.
- Office document formats (DOCX, XLSX are XML-based).

### 4.7.6 Parsing JSON in Python

Python provides the built-in `json` module for working with JSON data:

```python
import json

# Sample JSON string (as received from an API)
json_string = '''
{
    "id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "year": 1925,
    "genres": ["Fiction", "Classic"],
    "available": true
}
'''

# Parse JSON string to Python dictionary
book = json.loads(json_string)

# Access data
print("Title:", book["title"])
print("Author:", book["author"])
print("Year:", book["year"])
print("Genres:", ", ".join(book["genres"]))
print("Available:", book["available"])

# Modify the data
book["rating"] = 4.5
book["genres"].append("Literary")

# Convert Python dictionary back to JSON string
json_output = json.dumps(book, indent=4)
print("\nModified JSON:")
print(json_output)
```

_Listing 4.9: Parsing and modifying JSON data in Python._

**Output:**

```text
Title: The Great Gatsby
Author: F. Scott Fitzgerald
Year: 1925
Genres: Fiction, Classic
Available: True

Modified JSON:
{
    "id": 1,
    "title": "The Great Gatsby",
    "author": "F. Scott Fitzgerald",
    "year": 1925,
    "genres": [
        "Fiction",
        "Classic",
        "Literary"
    ],
    "available": true,
    "rating": 4.5
}
```

_Listing 4.10: Output of the JSON parsing script._

The `json.loads()` function parses a JSON string into a Python dictionary, while `json.dumps()` converts a Python object back to a JSON string. The `indent` parameter produces formatted, human-readable output.

### 4.7.7 Parsing XML in Python

Python provides the `xml.etree.ElementTree` module for working with XML data:

```python
import xml.etree.ElementTree as ET

# Sample XML string
xml_string = '''<?xml version="1.0" encoding="UTF-8"?>
<book id="1">
    <title>The Great Gatsby</title>
    <author>F. Scott Fitzgerald</author>
    <year>1925</year>
    <genres>
        <genre>Fiction</genre>
        <genre>Classic</genre>
    </genres>
    <available>true</available>
</book>
'''

# Parse XML string
root = ET.fromstring(xml_string)

# Access data
print("Book ID:", root.attrib["id"])
print("Title:", root.find("title").text)
print("Author:", root.find("author").text)
print("Year:", root.find("year").text)

# Access nested elements (genres)
genres = root.find("genres")
genre_list = [genre.text for genre in genres.findall("genre")]
print("Genres:", ", ".join(genre_list))

# Access boolean (stored as text in XML)
available_text = root.find("available").text
available = available_text.lower() == "true"
print("Available:", available)

# Modify the XML
root.find('title').text = "The Great Gatsby!!!"

# Add a new element
rating = ET.SubElement(root, "rating")
rating.text = "4.5"

# Add a new genre
new_genre = ET.SubElement(genres, "genre")
new_genre.text = "Literary"

# Convert back to string
modified_xml = ET.tostring(root, encoding="unicode")
print("\nModified XML:")
print(modified_xml)
```

_Listing 4.11: Parsing and modifying XML data in Python._

**Output:**

```text
Book ID: 1
Title: The Great Gatsby
Author: F. Scott Fitzgerald
Year: 1925
Genres: Fiction, Classic
Available: True

Modified XML:
<book id="1">
    <title>The Great Gatsby!!!</title>
    <author>F. Scott Fitzgerald</author>
    <year>1925</year>
    <genres>
        <genre>Fiction</genre>
        <genre>Classic</genre>
    <genre>Literary</genre></genres>
    <available>true</available>
<rating>4.5</rating></book>
```

_Listing 4.12: Output of the XML parsing script._

> **Note:** In XML, all values are stored as text strings. Boolean values, numbers, and dates must be explicitly converted to their appropriate Python types after parsing. JSON, by contrast, preserves native data types during parsing.

### 4.7.8 JSON in Django REST Framework

Django REST Framework (DRF) uses JSON as its default format for API responses. DRF's `JSONParser` and `JSONRenderer` automatically handle the conversion between Python objects and JSON.

DRF also supports content negotiation, allowing clients to request different response formats by setting the `Accept` header or using format suffixes in URLs (e.g., `/api/users.json` or `/api/users.xml`).

---
