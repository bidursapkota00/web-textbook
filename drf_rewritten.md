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

## 4.8 Data Validation and Serialization

### 4.8.1 Serialization and Deserialization

**Serialization** is the process of converting complex data types—such as Python objects, Django model instances, or QuerySets—into a format that can be easily transmitted over a network or stored. In the context of web APIs, serialization typically means converting data to JSON (or, less commonly, XML).

**Deserialization** is the reverse process: converting data received in a transmission format (such as JSON) back into complex data types that the application can use. When a client sends JSON data in a POST request, the API must deserialize that JSON into Python objects before processing it.

In Django REST Framework, **serializers** handle both directions of this conversion. They are among the most powerful features of DRF, providing:

1. **Conversion** — transforming complex types (model instances, QuerySets) into native Python data types (dictionaries, lists) that can then be rendered into JSON.
2. **Validation** — verifying that incoming data meets defined constraints before it is saved to the database.
3. **Parsing** — reading incoming JSON data and converting it into Python objects.

### 4.8.2 Importance of Serialization in Web APIs

Serialization is essential for web APIs for several reasons:

_Table 4.6: Reasons serialization is important in web APIs._

| Reason                    | Explanation                                                                                                                                              |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Data Transfer**         | HTTP is a text-based protocol. Complex objects such as Python classes or database records must be converted to a text format (JSON) before transmission. |
| **Language Independence** | JSON can be consumed by any programming language. A Python backend can serve data to JavaScript, Java, Swift, or any other client.                       |
| **Security**              | Serialization allows precise control over which fields are exposed. Sensitive fields such as passwords or internal IDs can be excluded.                  |
| **Data Transformation**   | The serialization process can transform data—formatting dates, computing derived fields, or restructuring nested data.                                   |
| **Consistency**           | Serializers enforce a uniform API response format across all endpoints, simplifying client-side parsing.                                                 |

### 4.8.3 Data Validation

Data validation is the process of ensuring that incoming data meets specific requirements before it is processed or stored. Validation protects the application from invalid data (ensuring correct types), missing required fields, business rule violations (e.g., an end date that precedes a start date), security threats (e.g., SQL injection, XSS), and data corruption.

Validation can occur at multiple levels:

_Table 4.7: Levels of data validation._

| Level              | Description                                          | Example                            |
| :----------------- | :--------------------------------------------------- | :--------------------------------- |
| **Client-side**    | Validation in the browser before the request is sent | HTML5 form validation              |
| **Request-level**  | Validating the HTTP request format                   | Checking the `Content-Type` header |
| **Field-level**    | Validating individual fields                         | Email format, string length        |
| **Object-level**   | Validating relationships between fields              | Password confirmation match        |
| **Database-level** | Constraints enforced by the database engine          | Unique constraints, foreign keys   |

Django REST Framework provides comprehensive tools for field-level and object-level validation through its serializer classes.

### 4.8.4 DRF Serializer Types

DRF provides two primary serializer classes:

**`Serializer`** — the base class that gives full control over the serialization process. Every field must be defined manually, and the developer implements `create()` and `update()` methods explicitly.

**`ModelSerializer`** — a subclass that automatically generates serializer fields based on a Django model's field definitions. It provides default implementations of `create()` and `update()`, significantly reducing boilerplate code.

### 4.8.5 Serializer Field Types

DRF provides many field types, each corresponding to a specific Python data type:

_Table 4.8: Common serializer field types in DRF._

| Field Type      | Python Type | Description                        |
| :-------------- | :---------- | :--------------------------------- |
| `CharField`     | `str`       | Text field                         |
| `IntegerField`  | `int`       | Integer numbers                    |
| `FloatField`    | `float`     | Floating-point numbers             |
| `DecimalField`  | `Decimal`   | Fixed-precision decimals           |
| `BooleanField`  | `bool`      | True/False values                  |
| `DateField`     | `date`      | Date values                        |
| `DateTimeField` | `datetime`  | Date and time values               |
| `EmailField`    | `str`       | Validated email addresses          |
| `URLField`      | `str`       | Validated URLs                     |
| `ChoiceField`   | `str`       | One of a set of predefined choices |
| `ListField`     | `list`      | List of values                     |
| `DictField`     | `dict`      | Dictionary of key-value pairs      |
| `FileField`     | `File`      | Uploaded file                      |

### 4.8.6 Field Validation Options

Each serializer field accepts validation options that constrain acceptable values:

_Table 4.9: Common field validation options._

| Option        | Description                              | Example            |
| :------------ | :--------------------------------------- | :----------------- |
| `required`    | Field must be present in input           | `required=True`    |
| `allow_null`  | Allow `None` values                      | `allow_null=True`  |
| `allow_blank` | Allow empty strings                      | `allow_blank=True` |
| `default`     | Default value if not provided            | `default=0`        |
| `max_length`  | Maximum string length                    | `max_length=100`   |
| `min_length`  | Minimum string length                    | `min_length=3`     |
| `max_value`   | Maximum numeric value                    | `max_value=100`    |
| `min_value`   | Minimum numeric value                    | `min_value=0`      |
| `read_only`   | Included only in output (serialization)  | `read_only=True`   |
| `write_only`  | Included only in input (deserialization) | `write_only=True`  |

### 4.8.7 Types of Validation in DRF

DRF supports four categories of validation:

**1. Built-in field validation.** Each field type has inherent validation. For example, `EmailField` validates email format, `URLField` validates URL structure, and `IntegerField` ensures the value is an integer.

**2. Field-level validation.** Custom validation logic for individual fields is implemented by defining `validate_<fieldname>` methods on the serializer class. These methods receive the field value as input and must return the validated value or raise a `ValidationError`.

**3. Object-level validation.** When validation depends on multiple fields (for example, confirming that a password and its confirmation match), the `validate()` method is overridden. This method receives the entire data dictionary and can enforce cross-field constraints.

**4. Custom validators.** Reusable validator functions or classes can be created and applied to multiple fields or serializers, promoting code reuse across the application.

### 4.8.8 The Serialization and Deserialization Flow

Understanding the complete data flow assists in designing and debugging APIs.

**Incoming request (deserialization):**

1. The client sends JSON data to the server.
2. The server receives the request body.
3. The serializer reads the incoming data.
4. Field-level validation is performed on each input field.
5. Object-level validation checks relationships between fields.
6. Validated data is produced by the serializer.
7. A model instance is created or updated using the validated data.
8. The data is saved to the database.

**Outgoing response (serialization):**

1. Data is retrieved from the database.
2. A model instance (or QuerySet) is passed to the serializer.
3. The serializer converts the model into native Python data types.
4. Custom representation logic is applied if defined.
5. A Python dictionary is produced.
6. The JSON renderer converts the dictionary to a JSON string.
7. The response body is sent to the client.

---

## 4.9 Microservices Architecture

### 4.9.1 Introduction

Microservices (or microservices architecture) is an architectural approach in which an application is built as a collection of small, independent services. Each service runs in its own process, can be deployed independently, and communicates with other services through well-defined APIs.

This approach contrasts with the traditional monolithic architecture, in which the entire application is built as a single, unified codebase. In a monolith, all features—user management, payments, notifications, reporting—are tightly integrated into one large application.

### 4.9.2 Monolithic versus Microservices Architecture

**Monolithic architecture.** In a monolithic application, all functionality exists in a single codebase, the entire application is deployed as one unit, all components share the same database, changes to any part require redeploying the entire application, and scaling means replicating the entire application.

![Monolithic E-commerce Application](/images/unit-4/monolithic.webp)

_Figure 4.1: A monolithic e-commerce application where all services reside in a single codebase._

**Microservices architecture.** In a microservices application, each service is a small, focused application that can be deployed independently. Each service can have its own database, services communicate via APIs (REST, gRPC, or message queues), and individual services can be scaled independently based on demand.

![Microservices E-commerce Application](/images/unit-4/microservices.webp)

_Figure 4.2: A microservices e-commerce application with independently deployable services._

### 4.9.3 Key Characteristics of Microservices

**1. Single responsibility.** Each microservice focuses on a specific business capability and does it well. For example:

- **User Service** — handles user registration, authentication, and profile management.
- **Product Service** — manages the product catalogue, inventory, and pricing.
- **Order Service** — processes orders and manages order status.
- **Payment Service** — handles payment processing and refunds.
- **Notification Service** — sends emails, SMS messages, and push notifications.

**2. Independence.** Microservices are independent along several dimensions:

- _Development independence_ — different teams can work on different services concurrently without coordination overhead.
- _Technology independence_ — each service can use the technology best suited to its needs. A User Service might use Django, while a Payment Service uses Node.js.
- _Deployment independence_ — services are deployed separately. Updating the Product Service does not require redeploying the Order Service.
- _Scaling independence_ — services experiencing high load can be scaled independently. If the Product Service receives ten times more traffic, only that service needs additional instances.

**3. Decentralised data management.** Each microservice typically owns and manages its own data store. No service accesses another service's database directly; all data is accessed through service APIs. This ensures loose coupling between services.

**4. Resilience and fault isolation.** If one service fails, the remainder of the system continues to operate. Services are designed to handle failures gracefully using circuit breakers (to prevent cascading failures) and fallback mechanisms (to provide degraded functionality).

### 4.9.4 Loose Coupling

Loose coupling means that services have minimal dependencies on one another. Changes to one service should not require changes to other services.

_Table 4.10: Benefits of loose coupling._

| Benefit                     | Explanation                                                    |
| :-------------------------- | :------------------------------------------------------------- |
| **Independent development** | Teams can work without waiting for other teams                 |
| **Independent deployment**  | Deploy one service without affecting others                    |
| **Fault isolation**         | Failures in one service do not cascade to others               |
| **Technology flexibility**  | Internal implementation can change without affecting consumers |
| **Easier testing**          | Services can be tested in isolation                            |

Loose coupling is achieved through several practices:

1. **API contracts** — defining clear interfaces between services. As long as the API contract is maintained, internal implementation can change freely.
2. **Separate data stores** — each service owns its data. Other services access that data only through APIs.
3. **Asynchronous communication** — using message queues for non-time-critical operations so that the sender does not wait for the receiver.
4. **Event-driven architecture** — services publish events when significant state changes occur; other services subscribe to relevant events.
5. **Versioned APIs** — when API interfaces change, multiple versions are supported to avoid breaking existing consumers.

### 4.9.5 Service Communication Patterns

Microservices communicate with one another using two primary patterns:

**Synchronous communication.** In synchronous communication, the caller waits for a response before proceeding.

- **REST APIs** — the most common approach. Services expose RESTful endpoints and call each other using HTTP requests.
- **gRPC** — a high-performance Remote Procedure Call framework using Protocol Buffers. It is faster than REST but more complex to implement.

Advantages of synchronous communication include simplicity, immediate feedback, and ease of debugging. Disadvantages include tight temporal coupling (the caller must wait), vulnerability to cascading failures, and the risk of blocking if the called service is slow or unavailable.

**Asynchronous communication.** In asynchronous communication, the caller sends a message and continues without waiting for a response.

- **Message queues** — services communicate through a message broker (e.g., RabbitMQ, Redis, Amazon SQS).
- **Event-driven architecture** — services emit events when something significant happens; other services react to those events.

Advantages of asynchronous communication include loose temporal coupling, better resilience (messages are queued if a service is down), better scalability, and a natural fit for event-driven systems. Disadvantages include greater implementation complexity, eventual consistency (data may not be immediately consistent across services), and the need for message broker infrastructure.

### 4.9.6 The API Gateway

An API Gateway is a server that acts as a single entry point for all client requests. Instead of clients calling individual microservices directly, they call the API Gateway, which routes requests to the appropriate backend services.

The API Gateway provides the following functions:

_Table 4.11: Functions of an API Gateway._

| Function                             | Description                                                                                 |
| :----------------------------------- | :------------------------------------------------------------------------------------------ |
| **Single entry point**               | Clients need to know only one URL (the gateway), not dozens of service URLs                 |
| **Request routing**                  | Routes requests to the appropriate backend service based on URL, headers, or other criteria |
| **Authentication and authorisation** | Handles security checks centrally before requests reach backend services                    |
| **Rate limiting**                    | Protects services from abuse by limiting requests per client                                |
| **Load balancing**                   | Distributes requests across multiple instances of a service                                 |
| **Caching**                          | Caches frequently requested data to reduce backend load                                     |
| **SSL termination**                  | Handles HTTPS at the gateway, allowing internal communication over plain HTTP               |
| **Monitoring and logging**           | Provides centralised logging and monitoring of all API traffic                              |
| **Request/response transformation**  | Aggregates data from multiple services into a single response                               |

### 4.9.7 Advantages and Disadvantages of Microservices

_Table 4.12: Advantages and disadvantages of microservices architecture._

| Advantages                                            | Disadvantages                                                |
| :---------------------------------------------------- | :----------------------------------------------------------- |
| Individual services can be scaled independently       | Distributed systems are inherently more complex              |
| Each service can use the best technology for its task | Service-to-service calls add network latency                 |
| Smaller codebases are easier to understand and modify | Maintaining data consistency across services is challenging  |
| Services can be deployed without affecting others     | Tracing issues across multiple services is harder            |
| Failures are contained within individual services     | More services mean more infrastructure to deploy and monitor |
| Teams own their services end-to-end                   | Integration testing across services is complex               |
| Smaller, focused codebases are easier to maintain     | Higher upfront investment in infrastructure and tooling      |

**When to use microservices:** when the application is large and complex, when multiple development teams need to work independently, when different parts of the application have different scaling requirements, when technology diversity is needed, and when independent deployment of components is required.

**When to use a monolith:** when the application is small or simple, when the team is small, when building a prototype, when operational expertise for distributed systems is lacking, and when minimising network latency is critical.

---

## 4.10 Complete Form Validation API — Walkthrough

This section presents a complete, end-to-end implementation of a Django REST Framework API with comprehensive server-side form validation. The application accepts registration data including name, gender, hobbies, appointment date and time, country, resume file, email, phone number, password, and password confirmation. All fields are required and each has specific validation rules.

### 4.10.1 Validation Requirements

The following validation rules are enforced on the server side:

- All fields are required.
- The appointment date cannot be in the past.
- The resume file must be in PDF, Microsoft Word, or image format, and must be smaller than 2 MB.
- The email address must be valid.
- The phone number must match the format `9xxxxxxxxx` or `01xxxxxxx`.
- The password must be at least eight characters long and include at least one lowercase letter, one uppercase letter, one digit, and one symbol.
- The password and confirm password fields must match.

### 4.10.2 Project Setup

```bash
# Create and enter the project directory
mkdir drf-form-validation
cd drf-form-validation

# Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # macOS/Linux

# Install dependencies
pip install django djangorestframework

# Create the Django project and app
django-admin startproject config .
python manage.py startapp registration
```

_Listing 4.13: Setting up the project, virtual environment, and dependencies._

The resulting project structure is as follows:

```text
drf-form-validation/
├── config/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── registration/
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   ├── serializers.py        # Created manually
│   ├── urls.py               # Created manually
│   └── views.py
├── media/
│   └── resumes/
├── manage.py
└── venv/
```

_Listing 4.14: Project directory structure for the form validation API._

### 4.10.3 Application Registration and Media Configuration

The `registration` app and `rest_framework` must be added to `INSTALLED_APPS`, and the media file settings must be configured:

```python
# config/settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'registration',
]

# At the bottom of settings.py
import os

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

_Listing 4.15: Registering the app and configuring media settings._

### 4.10.4 The Registration Model

The model defines the data structure for a registration record:

```python
# registration/models.py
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

_Listing 4.16: The Registration model with choice fields, a JSON field for hobbies, and a file upload field._

After defining the model, migrations must be created and applied:

```bash
python manage.py makemigrations
python manage.py migrate
```

_Listing 4.17: Creating and applying database migrations._

### 4.10.5 The Serializer with Validation

The serializer defines each field, its constraints, and custom validation logic. Field-level validation methods (`validate_<fieldname>`) enforce individual field rules, while the `validate()` method enforces cross-field rules:

```python
# registration/serializers.py
from rest_framework import serializers
from django.utils import timezone
from django.contrib.auth.hashers import make_password
from .models import Registration
import re


class RegistrationSerializer(serializers.Serializer):
    """Registration serializer with comprehensive validation."""

    id = serializers.IntegerField(read_only=True)
    name = serializers.CharField(
        max_length=100,
        error_messages={
            'required': 'Name is required',
            'blank': 'Name is required'
        }
    )
    gender = serializers.ChoiceField(
        choices=[('M', 'Male'), ('F', 'Female'), ('O', 'Other')],
        error_messages={'required': 'Gender is required'}
    )
    hobbies = serializers.ListField(
        child=serializers.CharField(),
        error_messages={'required': 'Hobbies is required'}
    )
    appointment = serializers.DateTimeField(
        error_messages={'required': 'Appointment date & time is required'}
    )
    country = serializers.ChoiceField(
        choices=[('Nepal', 'Nepal'), ('India', 'India'), ('USA', 'USA')],
        error_messages={'required': 'Country is required'}
    )
    email = serializers.EmailField(
        error_messages={
            'required': 'Email is required',
            'invalid': 'Enter a valid email address'
        }
    )
    phone = serializers.CharField(
        max_length=15,
        error_messages={
            'required': 'Phone number is required',
            'blank': 'Phone number is required'
        }
    )
    resume = serializers.FileField(
        error_messages={'required': 'Resume file is required'}
    )
    password = serializers.CharField(
        write_only=True,
        error_messages={
            'required': 'Password is required',
            'blank': 'Password is required'
        }
    )
    confirm_password = serializers.CharField(
        write_only=True,
        error_messages={'required': 'Confirm Password is required'}
    )
    created_at = serializers.DateTimeField(read_only=True)

    # --- Field-level validation ---

    def validate_appointment(self, value):
        """Appointment date must not be in the past."""
        if value < timezone.now():
            raise serializers.ValidationError(
                'Appointment date & time cannot be in the past'
            )
        return value

    def validate_phone(self, value):
        """Phone number must match the pattern 9xxxxxxxxx or 01xxxxxxx."""
        phone_regex = r'^(?:9\d{9}|01\d{7})$'
        if not re.match(phone_regex, value):
            raise serializers.ValidationError(
                'Please enter a valid phone number (9xxxxxxxxx or 01xxxxxxx)'
            )
        return value

    def validate_resume(self, value):
        """Resume must be PDF, Word, or image, and smaller than 2 MB."""
        allowed_extensions = ['pdf', 'jpg', 'jpeg', 'png', 'doc', 'docx']
        extension = value.name.split('.')[-1].lower()
        if extension not in allowed_extensions:
            raise serializers.ValidationError(
                f'Unsupported file format. Allowed: {", ".join(allowed_extensions)}'
            )
        max_size = 2 * 1024 * 1024  # 2 MB
        if value.size > max_size:
            raise serializers.ValidationError('File size must be less than 2 MB')
        return value

    def validate_password(self, value):
        """Password must be at least 8 characters with mixed case, digit, and symbol."""
        password_regex = r'^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^a-zA-Z\d\s]).{8,}$'
        if not re.match(password_regex, value):
            raise serializers.ValidationError(
                'Password must be at least 8 characters long and include '
                'one uppercase letter, one lowercase letter, one number, '
                'and one symbol'
            )
        return value

    def validate_hobbies(self, value):
        """At least one hobby must be selected."""
        if not value or len(value) == 0:
            raise serializers.ValidationError('Please select at least one hobby')
        return value

    # --- Object-level validation ---

    def validate(self, data):
        """Confirm password must match password."""
        if data.get('password') != data.get('confirm_password'):
            raise serializers.ValidationError({
                'confirm_password': 'Confirm Password did not match Password'
            })
        return data

    # --- Create and update methods ---

    def create(self, validated_data):
        """Create a registration with the password hashed."""
        validated_data.pop('confirm_password')
        validated_data['password'] = make_password(validated_data['password'])
        return Registration.objects.create(**validated_data)

    def update(self, instance, validated_data):
        """Update a registration instance."""
        validated_data.pop('confirm_password', None)
        if 'password' in validated_data:
            validated_data['password'] = make_password(validated_data['password'])
        for attr, value in validated_data.items():
            setattr(instance, attr, value)
        instance.save()
        return instance
```

_Listing 4.18: The RegistrationSerializer with field-level and object-level validation._

Key points to note in the serializer:

- The `password` and `confirm_password` fields are marked `write_only=True`, ensuring they appear in input (deserialization) but are never included in output (serialization).
- The `id` and `created_at` fields are marked `read_only=True`, making them output-only.
- The `validate()` method performs object-level validation by comparing `password` and `confirm_password`.
- The `create()` method hashes the password before saving, using Django's `make_password` utility.

### 4.10.6 API Views

The API exposes two views: one for listing all registrations and creating new ones, and another for retrieving, updating, or deleting a single registration:

```python
# registration/views.py
from rest_framework import status
from rest_framework.views import APIView
from rest_framework.parsers import MultiPartParser, FormParser, JSONParser
from rest_framework.response import Response
from .serializers import RegistrationSerializer
from .models import Registration


class RegistrationListAPIView(APIView):
    """List all registrations or create a new registration."""
    parser_classes = [MultiPartParser, FormParser, JSONParser]

    def get(self, request):
        registrations = Registration.objects.all()
        serializer = RegistrationSerializer(registrations, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = RegistrationSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'Registration successful!',
                'data': serializer.data
            }, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class RegistrationDetailAPIView(APIView):
    """Retrieve, update, or delete a single registration."""
    parser_classes = [MultiPartParser, FormParser]

    def get_object(self, pk):
        try:
            return Registration.objects.get(pk=pk)
        except Registration.DoesNotExist:
            return None

    def get(self, request, pk):
        registration = self.get_object(pk)
        if not registration:
            return Response(
                {'error': 'Registration not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = RegistrationSerializer(registration)
        return Response(serializer.data)

    def put(self, request, pk):
        registration = self.get_object(pk)
        if not registration:
            return Response(
                {'error': 'Registration not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = RegistrationSerializer(registration, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'Registration updated successfully!',
                'data': serializer.data
            })
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    def delete(self, request, pk):
        registration = self.get_object(pk)
        if not registration:
            return Response(
                {'error': 'Registration not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        registration.delete()
        return Response(
            {'message': 'Registration deleted successfully!'},
            status=status.HTTP_204_NO_CONTENT
        )
```

_Listing 4.19: Class-based API views for list, create, retrieve, update, and delete operations._

The `parser_classes` attribute specifies which content types the view accepts. `MultiPartParser` and `FormParser` are required for file uploads; `JSONParser` is included to accept JSON-encoded request bodies.

### 4.10.7 URL Configuration

```python
# registration/urls.py
from django.urls import path
from . import views

app_name = 'registration'

urlpatterns = [
    path('', views.RegistrationListAPIView.as_view(), name='registration-list'),
    path('<int:pk>/', views.RegistrationDetailAPIView.as_view(), name='registration-detail'),
]
```

_Listing 4.20: App-level URL configuration for the registration API._

```python
# config/urls.py
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/registration/', include('registration.urls')),
]

# Serve media files during development
if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

_Listing 4.21: Project-level URL configuration with media file serving._

### 4.10.8 API Endpoints

The following endpoints are available after starting the development server with `python manage.py runserver`:

_Table 4.13: Registration API endpoints._

| Method   | URL                       | Description                    |
| :------- | :------------------------ | :----------------------------- |
| `GET`    | `/api/registration/`      | List all registrations         |
| `POST`   | `/api/registration/`      | Create a new registration      |
| `GET`    | `/api/registration/<id>/` | Retrieve a single registration |
| `PUT`    | `/api/registration/<id>/` | Update a registration          |
| `DELETE` | `/api/registration/<id>/` | Delete a registration          |

---

## 4.11 Authentication with JWT

### 4.11.1 Introduction to JWT Authentication

JSON Web Tokens (JWT) provide a stateless authentication mechanism for REST APIs. Instead of maintaining server-side sessions, the server issues a signed token after successful authentication. The client includes this token in subsequent requests, and the server verifies the token's signature to authenticate the user.

A JWT consists of three parts separated by dots: a header (specifying the algorithm), a payload (containing user claims such as user ID, username, and expiration time), and a signature (ensuring the token has not been tampered with). DRF's `djangorestframework-simplejwt` library provides a complete JWT implementation.

### 4.11.2 Project Setup

```bash
pip install djangorestframework djangorestframework-simplejwt
```

_Listing 4.22: Installing DRF and SimpleJWT._

### 4.11.3 Settings Configuration

```python
# settings.py
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'rest_framework_simplejwt',
    'rest_framework_simplejwt.token_blacklist',  # Required for logout
    'myapp',
]

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    ),
}
```

_Listing 4.23: Configuring DRF to use JWT as the default authentication class._

After adding `token_blacklist` to `INSTALLED_APPS`, run `python manage.py migrate` to create the required database tables.

### 4.11.4 Views for Protected Endpoints and Logout

```python
# views.py
from rest_framework import status
from rest_framework.views import APIView
from rest_framework.permissions import IsAuthenticated
from rest_framework.response import Response
from rest_framework_simplejwt.tokens import RefreshToken


class DashboardAPIView(APIView):
    """A protected endpoint that requires a valid JWT token."""
    permission_classes = [IsAuthenticated]

    def get(self, request):
        return Response({
            'message': f'Welcome {request.user.username}!',
            'user': {
                'id': request.user.id,
                'username': request.user.username,
                'email': request.user.email,
                'first_name': request.user.first_name,
                'last_name': request.user.last_name,
            }
        })


class LogoutAPIView(APIView):
    """Logout by blacklisting the refresh token."""
    permission_classes = [IsAuthenticated]

    def post(self, request):
        try:
            refresh_token = request.data.get('refresh')
            if not refresh_token:
                return Response(
                    {'error': 'Refresh token is required'},
                    status=status.HTTP_400_BAD_REQUEST
                )
            token = RefreshToken(refresh_token)
            token.blacklist()
            return Response(
                {'message': 'Logout successful'},
                status=status.HTTP_200_OK
            )
        except Exception as e:
            return Response(
                {'error': f'Invalid token: {str(e)}'},
                status=status.HTTP_400_BAD_REQUEST
            )
```

_Listing 4.24: Protected dashboard view and logout view with token blacklisting._

The `DashboardAPIView` is protected by `IsAuthenticated`, meaning only requests with a valid JWT access token will be processed. The `LogoutAPIView` accepts the refresh token and adds it to a blacklist, effectively invalidating the user's session.

### 4.11.5 URL Configuration

```python
# myapp/urls.py (app-level)
from django.urls import path
from . import views

urlpatterns = [
    path('dashboard/', views.DashboardAPIView.as_view(), name='dashboard'),
    path('logout/', views.LogoutAPIView.as_view(), name='logout'),
]
```

_Listing 4.25: App-level URL configuration for the dashboard and logout endpoints._

```python
# urls.py (project-level)
from django.contrib import admin
from django.urls import path, include
from rest_framework_simplejwt.views import (
    TokenObtainPairView,
    TokenRefreshView,
)

urlpatterns = [
    path('admin/', admin.site.urls),

    # SimpleJWT built-in token endpoints
    path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),

    # Application URLs
    path('api/', include('myapp.urls')),
]
```

_Listing 4.26: Project-level URL configuration with SimpleJWT token endpoints._

### 4.11.6 Creating a Test User

A test user can be created via the Django management shell:

```bash
python manage.py shell
```

```python
from django.contrib.auth.models import User

user = User.objects.create_user(
    username='student1',
    email='student1@example.com',
    password='testpass123',
    first_name='John',
    last_name='Doe'
)
print(f"Created user: {user.username}")
exit()
```

_Listing 4.27: Creating a test user in the Django shell._

### 4.11.7 API Testing

The following examples demonstrate the complete authentication flow:

**1. Login — obtaining a JWT token pair.**

Send a POST request to `/api/token/` with the user's credentials:

Request: `POST /api/token/`

```json
{
  "username": "student1",
  "password": "testpass123"
}
```

Successful response (200 OK):

```json
{
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

Failed response (401 Unauthorized):

```json
{
  "detail": "No active account found with the given credentials"
}
```

**2. Accessing a protected endpoint.**

Send a GET request to `/api/dashboard/` with the access token in the `Authorization` header:

Request: `GET /api/dashboard/`  
Header: `Authorization: Bearer <access_token>`

Successful response:

```json
{
  "message": "Welcome student1!",
  "user": {
    "id": 1,
    "username": "student1",
    "email": "student1@example.com",
    "first_name": "John",
    "last_name": "Doe"
  }
}
```

Response without a token:

```json
{
  "detail": "Authentication credentials were not provided."
}
```

**3. Refreshing the access token.**

When the access token expires, send a POST request to `/api/token/refresh/` with the refresh token:

Request: `POST /api/token/refresh/`

```json
{
  "refresh": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

Response:

```json
{
  "access": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9..."
}
```

**4. Logout — blacklisting the refresh token.**

Send a POST request to `/api/logout/` with the access token in the header and the refresh token in the body:

Request: `POST /api/logout/`  
Header: `Authorization: Bearer <access_token>`

```json
{
  "refresh": "<refresh_token>"
}
```

Successful response:

```json
{
  "message": "Logout successful"
}
```

_Listing 4.28: The complete JWT authentication flow: login, access protected resource, refresh token, and logout._

### 4.11.8 Testing with Postman

The following steps describe how to test the JWT authentication API using Postman:

1. **Login:** Send a POST request to `http://localhost:8000/api/token/` with the username and password in the JSON body. Copy the `access` and `refresh` tokens from the response.
2. **Access a protected endpoint:** Send a GET request to `http://localhost:8000/api/dashboard/` with the header `Authorization: Bearer <access_token>`.
3. **Logout:** Send a POST request to `http://localhost:8000/api/logout/` with the `Authorization` header set to `Bearer <access_token>` and the `refresh` token in the JSON body.

---

---

## 4.12 Worked Example: Patient Data Validation API

This section presents a complete REST API for creating and validating patient records. The API stores data in a `patients` table with the following fields: name, patient ID, mobile number, gender, address, date of birth, and doctor name.

### 4.12.1 Validation Requirements

- Name, mobile number, doctor name, gender, and date of birth are required fields.
- The mobile number must be exactly 10 digits and must start with 98, 97, or 96.
- The date of birth must be in `YYYY-MM-DD` format and cannot be in the future.

### 4.12.2 The Patient Model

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

_Listing 4.29: The Patient model._

After defining the model, create and apply the database migrations:

```bash
python manage.py makemigrations
python manage.py migrate
```

_Listing 4.30: Creating and applying migrations for the Patient model._

### 4.12.3 The Serializer with Validation

```python
# serializers.py
from rest_framework import serializers
from .models import Patient
from datetime import datetime
import re
import uuid


class PatientSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    name = serializers.CharField(
        max_length=200,
        error_messages={
            'required': 'Name is required',
            'blank': 'Name is required'
        }
    )
    patient_id = serializers.CharField(
        max_length=50,
        required=False,
        allow_blank=True
    )
    mobile = serializers.CharField(
        max_length=10,
        error_messages={
            'required': 'Mobile number is required',
            'blank': 'Mobile number is required'
        }
    )
    gender = serializers.ChoiceField(
        choices=[('M', 'Male'), ('F', 'Female'), ('O', 'Other')],
        error_messages={'required': 'Gender is required'}
    )
    address = serializers.CharField(required=False, allow_blank=True)
    dob = serializers.DateField(
        error_messages={
            'required': 'Date of Birth is required',
            'invalid': 'Enter a valid date (YYYY-MM-DD)'
        }
    )
    doctor_name = serializers.CharField(
        max_length=200,
        error_messages={
            'required': 'Doctor Name is required',
            'blank': 'Doctor Name is required'
        }
    )
    created_at = serializers.DateTimeField(read_only=True)

    def validate_mobile(self, value):
        """Mobile must be 10 digits and start with 98, 97, or 96."""
        mobile_regex = r'^(98|97|96)\d{8}$'
        if not re.match(mobile_regex, value):
            raise serializers.ValidationError(
                'Mobile must be 10 digits and start with 98, 97 or 96'
            )
        return value

    def validate_dob(self, value):
        """Date of birth cannot be in the future."""
        if value > datetime.now().date():
            raise serializers.ValidationError(
                'Date of Birth cannot be in the future'
            )
        return value

    def create(self, validated_data):
        """Generate a patient_id if not provided."""
        if not validated_data.get('patient_id'):
            validated_data['patient_id'] = 'PAT-' + str(uuid.uuid4())[:8].upper()
        return Patient.objects.create(**validated_data)

    def update(self, instance, validated_data):
        """Update the patient instance."""
        for attr, value in validated_data.items():
            setattr(instance, attr, value)
        instance.save()
        return instance
```

_Listing 4.31: The PatientSerializer with mobile number and date-of-birth validation._

The `patient_id` field is marked `required=False` because the `create()` method auto-generates a unique ID (prefixed with `PAT-`) if none is supplied by the client.

### 4.12.4 API Views

```python
# views.py
from rest_framework import status
from rest_framework.views import APIView
from rest_framework.response import Response
from .serializers import PatientSerializer
from .models import Patient


class PatientListAPIView(APIView):
    """List all patients or create a new patient."""

    def get(self, request):
        patients = Patient.objects.all()
        serializer = PatientSerializer(patients, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = PatientSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'Patient registered successfully!',
                'data': serializer.data
            }, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class PatientDetailAPIView(APIView):
    """Retrieve, update, or delete a single patient."""

    def get_object(self, pk):
        try:
            return Patient.objects.get(pk=pk)
        except Patient.DoesNotExist:
            return None

    def get(self, request, pk):
        patient = self.get_object(pk)
        if not patient:
            return Response(
                {'error': 'Patient not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = PatientSerializer(patient)
        return Response(serializer.data)

    def put(self, request, pk):
        patient = self.get_object(pk)
        if not patient:
            return Response(
                {'error': 'Patient not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = PatientSerializer(patient, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'Patient updated successfully!',
                'data': serializer.data
            })
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    def delete(self, request, pk):
        patient = self.get_object(pk)
        if not patient:
            return Response(
                {'error': 'Patient not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        patient.delete()
        return Response(
            {'message': 'Patient deleted successfully!'},
            status=status.HTTP_204_NO_CONTENT
        )
```

_Listing 4.32: Class-based views for the Patient API._

### 4.12.5 URL Configuration

```python
# patient/urls.py (app-level)
from django.urls import path
from . import views

urlpatterns = [
    path('', views.PatientListAPIView.as_view(), name='patient-list'),
    path('<int:pk>/', views.PatientDetailAPIView.as_view(), name='patient-detail'),
]
```

```python
# urls.py (project-level)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/patients/', include('patient.urls')),
]
```

_Listing 4.33: URL configuration for the Patient API._

_Table 4.14: Patient API endpoints._

| Method   | URL                   | Description               |
| :------- | :-------------------- | :------------------------ |
| `GET`    | `/api/patients/`      | List all patients         |
| `POST`   | `/api/patients/`      | Register a new patient    |
| `GET`    | `/api/patients/<id>/` | Retrieve a single patient |
| `PUT`    | `/api/patients/<id>/` | Update a patient          |
| `DELETE` | `/api/patients/<id>/` | Delete a patient          |

---

## 4.13 Worked Example: User Data Validation API

This section presents a REST API for storing user data with the following validation rules: the full name must not exceed 40 characters, the email address must be valid and unique, the username must begin with letters followed by numbers, and the password must be longer than eight characters.

### 4.13.1 The User Model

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

_Listing 4.34: The User model with a 40-character limit on full_name and unique constraints on email and username._

```bash
python manage.py makemigrations
python manage.py migrate
```

_Listing 4.35: Creating and applying migrations for the User model._

### 4.13.2 The Serializer with Validation

```python
# serializers.py
from rest_framework import serializers
from django.contrib.auth.hashers import make_password
from .models import User
import re


class UserSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    full_name = serializers.CharField(
        max_length=40,
        error_messages={
            'required': 'Full Name is required',
            'blank': 'Full Name is required'
        }
    )
    email = serializers.EmailField(
        error_messages={
            'required': 'Email is required',
            'invalid': 'Enter a valid email address'
        }
    )
    username = serializers.CharField(
        max_length=100,
        error_messages={
            'required': 'Username is required',
            'blank': 'Username is required'
        }
    )
    password = serializers.CharField(
        write_only=True,
        error_messages={
            'required': 'Password is required',
            'blank': 'Password is required'
        }
    )
    created_at = serializers.DateTimeField(read_only=True)

    def validate_full_name(self, value):
        """Full name must not exceed 40 characters."""
        if len(value) > 40:
            raise serializers.ValidationError(
                'Full name must be up to 40 characters'
            )
        return value

    def validate_username(self, value):
        """Username must start with letters followed by numbers."""
        username_regex = r'^[a-zA-Z]+\d+$'
        if not re.match(username_regex, value):
            raise serializers.ValidationError(
                'Username must start with letters and end with numbers'
            )
        if User.objects.filter(username=value).exists():
            raise serializers.ValidationError('Username already taken')
        return value

    def validate_email(self, value):
        """Email must be unique."""
        if User.objects.filter(email=value).exists():
            raise serializers.ValidationError('Email already registered')
        return value

    def validate_password(self, value):
        """Password must be longer than 8 characters."""
        if len(value) <= 8:
            raise serializers.ValidationError(
                'Password must be more than 8 characters'
            )
        return value

    def create(self, validated_data):
        """Hash the password before saving."""
        validated_data['password'] = make_password(validated_data['password'])
        return User.objects.create(**validated_data)

    def update(self, instance, validated_data):
        """Update the user instance."""
        if 'password' in validated_data:
            validated_data['password'] = make_password(validated_data['password'])
        for attr, value in validated_data.items():
            setattr(instance, attr, value)
        instance.save()
        return instance
```

_Listing 4.36: The UserSerializer with username pattern validation and uniqueness checks._

The `validate_username` method uses the regular expression `^[a-zA-Z]+\d+$` to ensure the username starts with one or more alphabetic characters and ends with one or more digits. In addition, it checks the database for existing usernames to enforce uniqueness at the serializer level.

### 4.13.3 API Views

```python
# views.py
from rest_framework import status
from rest_framework.views import APIView
from rest_framework.response import Response
from .serializers import UserSerializer
from .models import User


class UserListAPIView(APIView):
    """List all users or create a new user."""

    def get(self, request):
        users = User.objects.all()
        serializer = UserSerializer(users, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = UserSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'User registered successfully!',
                'data': serializer.data
            }, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class UserDetailAPIView(APIView):
    """Retrieve, update, or delete a single user."""

    def get_object(self, pk):
        try:
            return User.objects.get(pk=pk)
        except User.DoesNotExist:
            return None

    def get(self, request, pk):
        user = self.get_object(pk)
        if not user:
            return Response(
                {'error': 'User not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = UserSerializer(user)
        return Response(serializer.data)

    def put(self, request, pk):
        user = self.get_object(pk)
        if not user:
            return Response(
                {'error': 'User not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = UserSerializer(user, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'User updated successfully!',
                'data': serializer.data
            })
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    def delete(self, request, pk):
        user = self.get_object(pk)
        if not user:
            return Response(
                {'error': 'User not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        user.delete()
        return Response(
            {'message': 'User deleted successfully!'},
            status=status.HTTP_204_NO_CONTENT
        )
```

_Listing 4.37: Class-based views for the User API._

### 4.13.4 URL Configuration

```python
# user/urls.py (app-level)
from django.urls import path
from . import views

urlpatterns = [
    path('', views.UserListAPIView.as_view(), name='user-list'),
    path('<int:pk>/', views.UserDetailAPIView.as_view(), name='user-detail'),
]
```

```python
# urls.py (project-level)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/users/', include('user.urls')),
]
```

_Listing 4.38: URL configuration for the User API._

_Table 4.15: User API endpoints._

| Method   | URL                | Description            |
| :------- | :----------------- | :--------------------- |
| `GET`    | `/api/users/`      | List all users         |
| `POST`   | `/api/users/`      | Register a new user    |
| `GET`    | `/api/users/<id>/` | Retrieve a single user |
| `PUT`    | `/api/users/<id>/` | Update a user          |
| `DELETE` | `/api/users/<id>/` | Delete a user          |

---

## 4.14 Worked Example: File Upload Validation API

This section presents a REST API for uploading files with validation rules that restrict the file extension to image formats (jpg, jpeg, png, gif) and enforce a maximum file size of 2 MB.

### 4.14.1 The UploadedFile Model

```python
# models.py
from django.db import models


class UploadedFile(models.Model):
    file = models.FileField(upload_to='uploads/')
    uploaded_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.file.name
```

_Listing 4.39: The UploadedFile model._

### 4.14.2 The Serializer with File Validation

```python
# serializers.py
from rest_framework import serializers
from .models import UploadedFile


class FileUploadSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    file = serializers.FileField(
        error_messages={
            'required': 'File is required',
            'empty': 'The submitted file is empty'
        }
    )
    uploaded_at = serializers.DateTimeField(read_only=True)

    def validate_file(self, value):
        """Validate file extension and size."""
        allowed_extensions = ['jpg', 'jpeg', 'png', 'gif']
        file_extension = value.name.split('.')[-1].lower()

        if file_extension not in allowed_extensions:
            raise serializers.ValidationError(
                f'Invalid file type. Allowed: {", ".join(allowed_extensions)}'
            )

        max_size = 2 * 1024 * 1024  # 2 MB
        if value.size > max_size:
            raise serializers.ValidationError('File size must be less than 2 MB')

        return value

    def create(self, validated_data):
        """Create an uploaded file instance."""
        return UploadedFile.objects.create(**validated_data)
```

_Listing 4.40: The FileUploadSerializer with extension and size validation._

### 4.14.3 API Views

```python
# views.py
from rest_framework import status
from rest_framework.views import APIView
from rest_framework.parsers import MultiPartParser, FormParser
from rest_framework.response import Response
from .serializers import FileUploadSerializer
from .models import UploadedFile


class FileUploadAPIView(APIView):
    """List all files or upload a new file."""
    parser_classes = [MultiPartParser, FormParser]

    def get(self, request):
        files = UploadedFile.objects.all().order_by('-uploaded_at')
        serializer = FileUploadSerializer(files, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = FileUploadSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'File uploaded successfully!',
                'data': serializer.data
            }, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class FileDetailAPIView(APIView):
    """Retrieve or delete a single file."""

    def get_object(self, pk):
        try:
            return UploadedFile.objects.get(pk=pk)
        except UploadedFile.DoesNotExist:
            return None

    def get(self, request, pk):
        file_obj = self.get_object(pk)
        if not file_obj:
            return Response(
                {'error': 'File not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = FileUploadSerializer(file_obj)
        return Response(serializer.data)

    def delete(self, request, pk):
        file_obj = self.get_object(pk)
        if not file_obj:
            return Response(
                {'error': 'File not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        file_obj.file.delete()   # Delete the file from storage
        file_obj.delete()        # Delete the database record
        return Response(
            {'message': 'File deleted successfully!'},
            status=status.HTTP_204_NO_CONTENT
        )
```

_Listing 4.41: Class-based views for the file upload API._

Note the `delete` method in `FileDetailAPIView`: it first removes the physical file from storage using `file_obj.file.delete()` before deleting the database record. This prevents orphaned files from accumulating in the media directory.

### 4.14.4 URL and Media Configuration

```python
# fileupload/urls.py (app-level)
from django.urls import path
from . import views

urlpatterns = [
    path('', views.FileUploadAPIView.as_view(), name='file-upload'),
    path('<int:pk>/', views.FileDetailAPIView.as_view(), name='file-detail'),
]
```

```python
# urls.py (project-level)
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/files/', include('fileupload.urls')),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

_Listing 4.42: URL configuration for the file upload API._

```python
# settings.py
import os

MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

_Listing 4.43: Media settings for file upload support._

_Table 4.16: File upload API endpoints._

| Method   | URL                | Description           |
| :------- | :----------------- | :-------------------- |
| `GET`    | `/api/files/`      | List all files        |
| `POST`   | `/api/files/`      | Upload a new file     |
| `GET`    | `/api/files/<id>/` | Retrieve file details |
| `DELETE` | `/api/files/<id>/` | Delete a file         |

---

## 4.15 Worked Example: Project Submission API

This section presents a REST API for accepting project submissions from students. Each submission includes a TU Registration Number, an email address, and an uploaded project file. The validation rules are: all three fields are mandatory, the email address must be in proper email format, the upload file must be in PDF, DOC, DOCX, PPT, PPTX, or JPEG format, and the file size must be less than 5 MB.

### 4.15.1 The ProjectSubmission Model

```python
# models.py
from django.db import models


class ProjectSubmission(models.Model):
    tu_registration_number = models.CharField(max_length=50, unique=True)
    email = models.EmailField()
    project_file = models.FileField(upload_to='projects/')
    uploaded_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return f"{self.tu_registration_number} - {self.email}"
```

_Listing 4.44: The ProjectSubmission model._

### 4.15.2 The Serializer with Validation

```python
# serializers.py
from rest_framework import serializers
from .models import ProjectSubmission


class ProjectSubmissionSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    tu_registration_number = serializers.CharField(
        max_length=50,
        error_messages={
            'required': 'TU Registration Number is required',
            'blank': 'TU Registration Number is required'
        }
    )
    email = serializers.EmailField(
        error_messages={
            'required': 'Email Address is required',
            'invalid': 'Please enter a valid email address'
        }
    )
    project_file = serializers.FileField(
        error_messages={'required': 'Project File is required'}
    )
    uploaded_at = serializers.DateTimeField(read_only=True)

    def validate_tu_registration_number(self, value):
        """Registration number must be unique."""
        if ProjectSubmission.objects.filter(tu_registration_number=value).exists():
            raise serializers.ValidationError(
                'This registration number has already been submitted'
            )
        return value

    def validate_project_file(self, value):
        """File must be PDF, Word, PowerPoint, or JPEG, and smaller than 5 MB."""
        allowed_extensions = ['pdf', 'doc', 'docx', 'ppt', 'pptx', 'jpeg', 'jpg']
        file_extension = value.name.split('.')[-1].lower()

        if file_extension not in allowed_extensions:
            raise serializers.ValidationError(
                'File format must be pdf, doc, docx, ppt, pptx, or jpeg'
            )

        max_size = 5 * 1024 * 1024  # 5 MB
        if value.size > max_size:
            raise serializers.ValidationError('File size must be less than 5 MB')

        return value

    def create(self, validated_data):
        """Create a project submission instance."""
        return ProjectSubmission.objects.create(**validated_data)
```

_Listing 4.45: The ProjectSubmissionSerializer with file type and size validation._

### 4.15.3 API Views

```python
# views.py
from rest_framework import status
from rest_framework.views import APIView
from rest_framework.parsers import MultiPartParser, FormParser
from rest_framework.response import Response
from .serializers import ProjectSubmissionSerializer
from .models import ProjectSubmission


class ProjectSubmissionListAPIView(APIView):
    """List all submissions or create a new submission."""
    parser_classes = [MultiPartParser, FormParser]

    def get(self, request):
        submissions = ProjectSubmission.objects.all().order_by('-uploaded_at')
        serializer = ProjectSubmissionSerializer(submissions, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = ProjectSubmissionSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'Project submitted successfully!',
                'data': serializer.data
            }, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class ProjectSubmissionDetailAPIView(APIView):
    """Retrieve or delete a single submission."""

    def get_object(self, pk):
        try:
            return ProjectSubmission.objects.get(pk=pk)
        except ProjectSubmission.DoesNotExist:
            return None

    def get(self, request, pk):
        submission = self.get_object(pk)
        if not submission:
            return Response(
                {'error': 'Submission not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = ProjectSubmissionSerializer(submission)
        return Response(serializer.data)

    def delete(self, request, pk):
        submission = self.get_object(pk)
        if not submission:
            return Response(
                {'error': 'Submission not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        submission.project_file.delete()
        submission.delete()
        return Response(
            {'message': 'Submission deleted successfully!'},
            status=status.HTTP_204_NO_CONTENT
        )
```

_Listing 4.46: Class-based views for the project submission API._

### 4.15.4 URL Configuration

```python
# projectsubmission/urls.py (app-level)
from django.urls import path
from . import views

urlpatterns = [
    path('', views.ProjectSubmissionListAPIView.as_view(), name='submission-list'),
    path('<int:pk>/', views.ProjectSubmissionDetailAPIView.as_view(), name='submission-detail'),
]
```

```python
# urls.py (project-level)
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/submissions/', include('projectsubmission.urls')),
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

_Listing 4.47: URL configuration for the project submission API._

_Table 4.17: Project submission API endpoints._

| Method   | URL                      | Description                  |
| :------- | :----------------------- | :--------------------------- |
| `GET`    | `/api/submissions/`      | List all submissions         |
| `POST`   | `/api/submissions/`      | Submit a new project         |
| `GET`    | `/api/submissions/<id>/` | Retrieve a single submission |
| `DELETE` | `/api/submissions/<id>/` | Delete a submission          |

---

## 4.16 Worked Example: Notes CRUD API

This example demonstrates the construction of a complete CRUD (Create, Read, Update, Delete) API for a simple notes application using Django REST Framework. It demonstrates the minimal structure required for a fully functional REST API.

### 4.16.1 The Note Model

```python
# models.py
from django.db import models


class Note(models.Model):
    title = models.CharField(max_length=100)
    description = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title

    class Meta:
        ordering = ['-id']  # Most recent notes first
```

_Listing 4.48: The Note model._

```bash
python manage.py makemigrations
python manage.py migrate
```

_Listing 4.49: Creating and applying migrations for the Note model._

### 4.16.2 The NoteSerializer

```python
# serializers.py
from rest_framework import serializers
from .models import Note


class NoteSerializer(serializers.Serializer):
    id = serializers.IntegerField(read_only=True)
    title = serializers.CharField(
        max_length=100,
        error_messages={
            'required': 'Title is required',
            'blank': 'Title is required'
        }
    )
    description = serializers.CharField(
        error_messages={
            'required': 'Description is required',
            'blank': 'Description is required'
        }
    )
    created_at = serializers.DateTimeField(read_only=True)

    def create(self, validated_data):
        """Create a new note instance."""
        return Note.objects.create(**validated_data)

    def update(self, instance, validated_data):
        """Update an existing note instance."""
        instance.title = validated_data.get('title', instance.title)
        instance.description = validated_data.get('description', instance.description)
        instance.save()
        return instance
```

_Listing 4.50: The NoteSerializer with basic required-field validation._

The `update()` method uses `validated_data.get('field', instance.field)` to fall back to the existing value if a field is not provided, supporting partial updates.

### 4.16.3 API Views

```python
# views.py
from rest_framework import status
from rest_framework.views import APIView
from rest_framework.response import Response
from .serializers import NoteSerializer
from .models import Note


class NoteListAPIView(APIView):
    """List all notes or create a new note."""

    def get(self, request):
        notes = Note.objects.all()
        serializer = NoteSerializer(notes, many=True)
        return Response(serializer.data)

    def post(self, request):
        serializer = NoteSerializer(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'Note added successfully!',
                'data': serializer.data
            }, status=status.HTTP_201_CREATED)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


class NoteDetailAPIView(APIView):
    """Retrieve, update, or delete a single note."""

    def get_object(self, pk):
        try:
            return Note.objects.get(pk=pk)
        except Note.DoesNotExist:
            return None

    def get(self, request, pk):
        note = self.get_object(pk)
        if not note:
            return Response(
                {'error': 'Note not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = NoteSerializer(note)
        return Response(serializer.data)

    def put(self, request, pk):
        note = self.get_object(pk)
        if not note:
            return Response(
                {'error': 'Note not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        serializer = NoteSerializer(note, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({
                'message': 'Note updated successfully!',
                'data': serializer.data
            })
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    def delete(self, request, pk):
        note = self.get_object(pk)
        if not note:
            return Response(
                {'error': 'Note not found'},
                status=status.HTTP_404_NOT_FOUND
            )
        note.delete()
        return Response(
            {'message': 'Note deleted successfully!'},
            status=status.HTTP_204_NO_CONTENT
        )
```

_Listing 4.51: Class-based views for the Notes CRUD API._

### 4.16.4 URL Configuration

```python
# notes/urls.py (app-level)
from django.urls import path
from . import views

app_name = 'notes'

urlpatterns = [
    path('', views.NoteListAPIView.as_view(), name='note-list'),
    path('<int:pk>/', views.NoteDetailAPIView.as_view(), name='note-detail'),
]
```

```python
# urls.py (project-level)
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/notes/', include('notes.urls')),
]
```

_Listing 4.52: URL configuration for the Notes API._

_Table 4.18: Notes API endpoints._

| Method   | URL                | Description            |
| :------- | :----------------- | :--------------------- |
| `GET`    | `/api/notes/`      | List all notes         |
| `POST`   | `/api/notes/`      | Create a new note      |
| `GET`    | `/api/notes/<id>/` | Retrieve a single note |
| `PUT`    | `/api/notes/<id>/` | Update a note          |
| `DELETE` | `/api/notes/<id>/` | Delete a note          |

---

## 4.17 Questions

1. Define API (Application Programming Interface). Differentiate between Open APIs and Internal APIs. Explain why APIs are important in modern software development with at least four purposes. [2+2+4]

2. What is REST? Explain the six architectural constraints of REST with their benefits. [2+6]

3. What is statelessness in REST architecture? What is the purpose of the `Cache-Control` header in REST APIs? Explain the Client-Server and Cacheability constraints of REST architecture with their benefits and examples. [2+2+4]

4. Explain the Uniform Interface constraint in REST in detail including its definition and importance, Resource Identification using URIs, Manipulation of Resources through Representations, Self-Descriptive Messages, HATEOAS (Hypermedia as the Engine of Application State), and examples for each sub-constraint. [8]

5. List the five main HTTP verbs used in RESTful APIs. Explain the purpose, use cases, and characteristics of GET, POST, PUT, PATCH, and DELETE HTTP methods with examples including which methods are idempotent. [2+6]

6. What is the difference between PUT and PATCH HTTP methods? What status code is returned when a resource is successfully created using POST? Explain any six HTTP status codes with their meanings including at least two from 2xx, two from 4xx, and two from 5xx categories. [2+2+4]

7. What is the principle of "Use Nouns, Not Verbs" in RESTful URL design? Explain the practices for Endpoints and URL design in RESTful APIs with good and bad examples for each. [2+6]

8. Explain the concept of resource modelling in RESTful APIs including how to identify resources, resource relationships (One-to-Many, Many-to-Many) with URL examples, nested vs flat approach with pros and cons, HTTP status codes grouped by categories (2xx, 3xx, 4xx, 5xx), and examples for each type of status code. [8]

9. What is API versioning and why is it needed? List the three common approaches for API versioning. Explain API structure best practices including consistent response format with JSON examples for success and error responses, and pagination implementation. [2+2+4]

10. Define JSON (JavaScript Object Notation). List the syntax rules of JSON. Explain JSON data types with examples and provide a complete JSON example showing simple values, nested objects, arrays, and null values. [2+2+4]

11. Define XML (eXtensible Markup Language) and write any two syntax rules. Explain XML structure components (Declaration, Element, Attribute, Comment, CDATA) with examples and provide a complete XML example showing nested elements, attributes, and arrays representation. [2+6]

12. Compare JSON and XML data exchange formats comprehensively including syntax and structure of each with examples, data types support comparison, array handling in both formats, comments and namespace support, parsing and performance comparison, a comparison table with at least six features, and use cases for JSON and XML. [8]

13. How do you parse JSON data in Python using the `json` module? How do you convert Python dictionary back to JSON string? Write a Python program to parse a JSON string containing book information (id, title, author, year, genres array), access and print each field, modify the data (add rating, append to genres), and convert back to JSON. [2+2+4]

14. How do you parse XML data in Python using `xml.etree.ElementTree`? Write a Python program to parse an XML string containing book information with nested elements, access attributes and element text, extract array-like elements (genres), modify the XML (add new elements), and convert back to XML string. [2+6]

15. Define serialization in the context of Django REST Framework. Define deserialization and explain why it is important. Explain the complete serialization and deserialization flow in Django REST Framework for both incoming requests and outgoing responses with step-by-step process. [2+2+4]

16. What is data validation in web APIs? Explain the importance of data validation and the different levels of validation including client-side validation, request-level validation, field-level validation, object-level validation, and database-level validation with examples for each level. [2+6]

17. Define microservices architecture. Define monolithic architecture. Compare monolithic and microservices architecture including key differences (deployment, scaling, database, technology), when to use each approach, and diagram representation of each. [2+2+4]

18. Explain the key characteristics of microservices architecture in detail including Single Responsibility principle with examples, Independence (Development, Technology, Deployment, Scaling), Decentralised Data Management, Resilience and Fault Isolation, and provide real-world examples for each characteristic. [8]

19. What is loose coupling in microservices and why is it important? Explain how to achieve loose coupling in microservices through API Contracts, avoiding shared databases, asynchronous communication, event-driven architecture, versioned APIs, and benefits of loose coupling. [2+6]

20. What is synchronous communication in microservices with an example? What is asynchronous communication in microservices with an example? Compare synchronous (REST APIs, gRPC) and asynchronous (Message Queues, Event-Driven) communication patterns with their pros and cons. [2+2+4]

21. What is an API Gateway? Explain the role and functions of an API Gateway in microservices including single entry point, request routing, authentication and authorisation, rate limiting, load balancing, caching, SSL termination, and include an architecture diagram description. [2+6]

22. Explain service communication patterns in microservices architecture comprehensively including synchronous communication (REST APIs, gRPC) with pros and cons, asynchronous communication (Message Queues, Event-Driven) with pros and cons, API Gateway purpose, architecture and functions, and when to use each communication pattern. [8]

23. List any four advantages of microservices architecture. List any four disadvantages of microservices architecture. Explain when to use microservices vs monolithic architecture discussing factors like application size, team size, scaling needs, and operational expertise. [2+2+4]

24. What is gRPC and how does it differ from REST APIs? Explain Event-Driven Architecture in microservices including how services publish and subscribe to events, message brokers (RabbitMQ, Redis, Amazon SQS), benefits for loose coupling, eventual consistency challenges, and use cases for event-driven architecture. [2+6]

25. Explain microservices architecture in detail including definition and comparison with monolithic architecture, key characteristics (at least four), advantages (at least five), disadvantages (at least four), service communication patterns, and when to use microservices vs monolithic architecture. [8]
