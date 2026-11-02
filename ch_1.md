# Chapter 1: Introduction

## 1.1 Overview of Web Applications and Evolution of Web Architecture

### The World Wide Web

The World Wide Web (WWW) is an information system that enables documents and other resources to be shared over the Internet. It was invented by Tim Berners-Lee in 1989 and operates using the Hypertext Transfer Protocol (HTTP). Users access web resources through web browsers, which render content described in markup languages such as HTML.

The Internet is the global network of interconnected computers, whereas the Web is one of several services that run on top of the Internet. Other services include email, FTP, and DNS.

### Web Applications

A web application is a software program that executes on a web server and is accessed by users through a web browser over a network. Unlike desktop applications, web applications do not require installation on the user's device.

- **Platform independence** means the application is accessible from any device with a browser, regardless of the operating system.
- **Centralised data storage** means application data resides on the server, simplifying backup and multi-user access.
- **Automatic updates** are deployed centrally on the server without requiring end-user action.
- **Network dependency** means a functioning network connection is generally required, although service workers can provide limited offline capability.

### Evolution of the Web

> Explain the evolution of web architecture. $\text{[3 marks]}$ (2082 Chaitra - BEI, BCT)

**Web 1.0 (1990s to Early 2000s)** was the Static Web. It consisted primarily of read-only content. Web pages were static HTML documents served unchanged to every visitor. Interactivity was minimal and the information flow was unidirectional, from server to client.

**Web 2.0 (Mid-2000s to 2010s)** was the Dynamic and Social Web. It introduced user-generated content, rich user interfaces powered by AJAX, and two-way communication between clients and servers. Social networking platforms, collaborative tools, and media-sharing services defined this era. Examples include Facebook, YouTube, and Gmail.

**Web 3.0 (2010s to Present)** is the Semantic and Intelligent Web. It aims to make web content machine-readable through semantic web technologies. Artificial intelligence, machine learning, and personalisation algorithms are central to this generation. Emerging technologies include decentralised applications (dApps) built on blockchain and intelligent assistants.

| Factor            | Web 1.0 (Read)      | Web 2.0 (Social)        | Web 3.0 (Decentralised, AI)    |
| :---------------- | :------------------ | :---------------------- | :----------------------------- |
| **Content model** | Read-only, static   | User-generated, dynamic | Machine-readable, personalised |
| **Interactivity** | Minimal             | Two-way communication   | Intelligent, adaptive          |
| **Examples**      | Corporate brochures | Social networks, wikis  | Voice assistants, dApps        |

**Modern Web Application Trends** include Single Page Applications (SPAs) that dynamically update content without full-page reloads, Progressive Web Apps (PWAs) that combine web and native features, Microservices architecture that decomposes applications into independent services, Cloud-native applications for scalability, and API-first design that treats the API as the primary product.

### Evolution of Web Architecture

**Monolithic Architecture** builds the entire application (user interface, business logic, data access) as a single unit. It is simple for small projects but becomes difficult to scale because the entire application must be scaled even when only one component has high load. WordPress is an example.

**Microservices Architecture** decomposes an application into small, independent services that communicate via APIs. Each service manages its own data store and can use a different technology stack. This enables high scalability and fault tolerance but introduces operational complexity. Netflix and Amazon use this architecture.

**Event-Driven Architecture (EDA)** has services communicate indirectly by emitting and consuming events through a message broker such as Apache Kafka. This provides extreme decoupling and real-time responsiveness but makes tracing logic flow more difficult.

**Serverless Architecture** allows developers to write individual functions triggered by events while the cloud provider manages all infrastructure. It uses a pay-per-execution billing model but has drawbacks such as cold start latency and vendor lock-in.

| Architecture  | Strengths                                   | Weaknesses                                | Example         |
| :------------ | :------------------------------------------ | :---------------------------------------- | :-------------- |
| Monolithic    | Simple development, easy deployment         | Poor scalability, single point of failure | WordPress       |
| Microservices | Scalable, fault-tolerant, independent teams | Operational complexity                    | Netflix, Amazon |
| Event-Driven  | Decoupled, real-time, high throughput       | Hard to trace, complex infrastructure     | LinkedIn        |
| Serverless    | No server management, cost-efficient        | Cold starts, vendor lock-in               | AWS Lambda apps |

### The Request/Response Model

All web communication is governed by the request/response model where a client sends a request to a server, which processes it and returns a response.

**Static Request/Response Procedure:**

1. The user enters a URL into the browser.
2. The browser resolves the domain name to an IP address using DNS.
3. The browser sends an HTTP request for the specified resource.
4. The request reaches the target web server.
5. The web server locates the requested resource on its local storage.
6. The web server returns the resource in an HTTP response.
7. The browser renders the received document.

![Basic Request/Response Procedure](/images/unit-1/basic-req-res.webp)

For an average web page, this process is repeated for each embedded resource (images, stylesheets, scripts), resulting in multiple request/response cycles.

**Dynamic Request/Response Procedure:**

1. The user enters a URL into the browser.
2. The browser resolves the domain and sends an HTTP request.
3. The web server identifies the requested resource as a script file (e.g., a PHP file).
4. The server passes the script to the PHP interpreter.
5. The PHP interpreter executes the script, which may contain SQL statements.
6. SQL statements are forwarded to the MySQL database engine.
7. MySQL returns query results to the PHP interpreter.
8. The PHP interpreter generates the final HTML output incorporating database results.
9. The web server returns the generated HTML to the browser.
10. The browser renders the page.

![Dynamic Request/Response Procedure](/images/unit-1/dynamic-req-res.webp)

---

## 1.2 Client-Server Architecture, HTTP, HTTPS, URLs, DNS, Web Browsers

### Client-Server Architecture

Client-server architecture is a distributed computing model where tasks are divided between clients (service requesters) and servers (service providers).

The **client (frontend)** is responsible for the user interface. It sends requests to the server, receives responses, and renders content. Examples include web browsers and mobile applications.

The **server (backend)** processes client requests, executes business logic, manages data, and sends responses. Examples include web servers (Apache, Nginx) and database servers (MySQL, PostgreSQL).

#### Tiered Architectures

**Single-Tier (Monolithic) Architecture** has the user interface, application logic, and data storage all residing within a single unit on one machine. It is suitable for simple, small-scale applications.

![Monolithic Client-Server Architecture](/images/unit-1/monolithic-client-server.webp)

**Two-Tier Architecture** divides the application into a client tier (user interface) and a server tier (application logic and data storage). Communication occurs directly between the two tiers.

![Two-tier Client-Server Architecture](/images/unit-1/two-tier-client-server.webp)

**Multi-Tier (N-Tier) Architecture** divides the application into three or more tiers: the presentation tier, the application tier (business logic), and the data tier. Additional tiers may include caching layers, load balancers, and message queues. This offers superior scalability and modularity at the cost of increased complexity.

![Three-tier Client-Server Architecture](/images/unit-1/three-tier-client-server.webp)

**Advantages of Client-Server Architecture:**

- Centralised management simplifies maintenance and strengthens security.
- The architecture scales horizontally by adding clients or servers.
- Clients and servers can be developed and updated independently.
- Centralised authentication and access control enhance security.
- Data backup and recovery processes are streamlined.

**Disadvantages of Client-Server Architecture:**

- The server is a single point of failure.
- Network congestion can degrade performance under heavy load.
- Multi-tier systems introduce design and maintenance complexity.
- Server infrastructure involves significant hardware and maintenance cost.

### HTTP (Hypertext Transfer Protocol)

HTTP is the foundational application-layer protocol for communication on the Web. It defines how messages are formatted and transmitted between browsers and servers.

- It is a **stateless protocol** where each request is independent and the server retains no memory of previous requests.
- Communication follows a strict **request-response model**.
- Messages are in a human-readable **text-based** format.
- HTTP operates on **TCP port 80** by default.

#### HTTP Request Structure

An HTTP request consists of four components:

![HTTP Request](/images/unit-1/http-req.webp)

1. **Request Line** contains the method (e.g., GET, POST), the request URI (path to the resource), and the HTTP version (e.g., HTTP/1.1).
2. **Request Headers** are key-value pairs providing metadata such as the browser type (`User-Agent`), acceptable response formats (`Accept`), cookies, and authentication credentials.
3. **Blank Line** separates the headers from the optional body.
4. **Request Body (optional)** is present in methods such as POST and PUT, containing data sent to the server (form inputs, JSON payloads, file uploads).

![HTTP Request Example](/images/unit-1/http-req2.webp)

#### HTTP Response Structure

1. **Status Line** contains the HTTP version, a three-digit status code (e.g., 200, 404), and a reason phrase (e.g., "OK", "Not Found").
2. **Response Headers** are key-value pairs including `Content-Type`, `Content-Length`, `Server`, `Date`, `Last-Modified`, `ETag`, `Accept-Ranges`, and `Connection`.
3. **Blank Line** separates headers from the body.
4. **Response Body** contains the actual content (HTML, JSON, image, etc.).

![HTTP Response](/images/unit-1/http-res.webp)

![HTTP Response Example](/images/unit-1/http-res2.webp)

#### HTTP Methods

| Method      | Purpose            | Description                                                         |
| :---------- | :----------------- | :------------------------------------------------------------------ |
| **GET**     | Retrieve data      | Requests a representation of a resource; read-only, no side effects |
| **POST**    | Submit data        | Sends data to the server to create a new resource                   |
| **PUT**     | Update data        | Replaces an existing resource entirely with the provided data       |
| **PATCH**   | Partial update     | Modifies part of an existing resource                               |
| **DELETE**  | Remove data        | Deletes the specified resource                                      |
| **HEAD**    | Retrieve headers   | Identical to GET but returns only headers, not the body             |
| **OPTIONS** | Query capabilities | Describes the communication options available for the resource      |

The HEAD method is useful for checking whether a cached resource is still current, determining file size before downloading, and testing link validity without transferring the body.

#### HTTP Status Codes

HTTP status codes are three-digit numbers returned by the server to indicate the result of processing a request.

**1xx (Informational):** 100 Continue means the server has received the request headers and the client may proceed with the body. 101 Switching Protocols means the server agrees to switch protocols, most commonly upgrading HTTP to WebSocket.

**2xx (Success):** 200 OK means the request succeeded. 201 Created means a new resource was created (typical response to POST). 204 No Content means the request succeeded but there is no content to return (typical response to DELETE).

**3xx (Redirection):** 301 Moved Permanently means the resource has been permanently moved to a new URI. 302 Found means the resource is temporarily available at a different URI. 304 Not Modified means the resource has not changed since the version specified by the client's conditional headers, and the client should use its cached copy.

**4xx (Client Errors):** 400 Bad Request means the request is malformed. 401 Unauthorized means valid authentication credentials were not provided. 403 Forbidden means the client is authenticated but lacks permissions. 404 Not Found means the resource does not exist. 429 Too Many Requests means the client has exceeded the allowed request rate.

**5xx (Server Errors):** 500 Internal Server Error is a generic server-side error. 502 Bad Gateway means a reverse proxy received an invalid response from an upstream server. 503 Service Unavailable means the server is temporarily unable to handle requests due to overload or maintenance, and may include a `Retry-After` header.

### HTTPS (HTTP Secure)

HTTPS is the secure variant of HTTP that employs TLS (Transport Layer Security) encryption.

- **Encryption** protects all data exchanged between client and server from eavesdropping.
- **Authentication** verifies the server's identity through a digital certificate issued by a Certificate Authority (CA).
- **Data integrity** ensures data cannot be tampered with during transit.
- HTTPS operates on **TCP port 443** by default.

HTTPS protects sensitive data, builds user trust through the browser padlock icon, provides SEO benefits (Google ranks HTTPS sites higher), and is required for modern browser APIs such as geolocation and service workers.

### URLs (Uniform Resource Locators)

A URL is the address used to access a resource on the Web. A complete URL has this structure:

```
https://www.example.com:443/path/to/resource.html?key1=val1&key2=val2#section
```

| Component                  | Example                  | Description                                                                                 |
| :------------------------- | :----------------------- | :------------------------------------------------------------------------------------------ |
| **Protocol (scheme)**      | `https://`               | Defines the method used to access the resource (e.g., `http`, `https`, `ftp`)               |
| **Subdomain**              | `www`                    | An optional prefix to the domain name                                                       |
| **Domain name**            | `example`                | The human-readable name of the host                                                         |
| **Top-Level Domain (TLD)** | `.com`                   | The highest level in the DNS hierarchy (e.g., `.com`, `.org`, `.np`)                        |
| **Port**                   | `:443`                   | The network port; defaults to 80 for HTTP and 443 for HTTPS                                 |
| **Path**                   | `/path/to/resource.html` | The hierarchical location of the resource on the server                                     |
| **Query string**           | `?key1=val1&key2=val2`   | Key-value pairs providing parameters; starts with `?`, pairs separated by `&`               |
| **Fragment**               | `#section`               | Points to a specific section within the document; not sent to the server                    |

The domain name is the combination of subdomain, domain, and TLD (e.g., `www.example.com`).

#### URL Encoding

Certain characters have special meaning in URLs and must be percent-encoded when used as data:

| Character | Encoded Form |
| :-------- | :----------- |
| Space     | `%20` or `+` |
| `&`       | `%26`        |
| `=`       | `%3D`        |
| `#`       | `%23`        |

### DNS (Domain Name System)

DNS is a hierarchical, distributed naming system that translates human-readable domain names (e.g., `www.example.com`) into numerical IP addresses (e.g., `192.0.2.1`). It is often described as "the phonebook of the Internet."

#### DNS Resolution Process

1. **Browser cache check** for a recently resolved IP address.
2. **OS cache check** if not found in the browser cache.
3. **Recursive resolver query** to the ISP's DNS resolver.
4. **Root nameserver** directs to the appropriate TLD nameserver.
5. **TLD nameserver** directs to the authoritative nameserver for the domain.
6. **Authoritative nameserver** returns the IP address.
7. **Connection established** using the resolved IP address.

#### DNS Record Types

| Record Type | Purpose                                                                  | Example                       |
| :---------- | :----------------------------------------------------------------------- | :---------------------------- |
| **A**       | Maps a domain to an IPv4 address                                         | `example.com` to `192.0.2.1`  |
| **AAAA**    | Maps a domain to an IPv6 address                                         | `example.com` to `2001:db8::1`|
| **CNAME**   | Creates an alias pointing to another domain                              | `www.example.com` to `example.com` |
| **MX**      | Specifies the mail server for receiving email                            | Mail server for email routing |
| **TXT**     | Stores text-based data for verification, email security, configuration   | SPF, DKIM, domain verification|
| **NS**      | Identifies the authoritative nameservers for the domain                  | Nameserver delegation         |

**SPF (Sender Policy Framework)** records specify which mail servers are authorised to send email on behalf of a domain to prevent spoofing. **DKIM (DomainKeys Identified Mail)** records publish public keys to verify digital signatures on outgoing emails. **Domain Verification** records are TXT records used to prove domain ownership to services like Google Analytics.

#### DNS Hierarchy

```
Root (.)
  └── Top-Level Domain (.com, .org, .net, .np)
      └── Second-Level Domain (example.com)
          └── Subdomain (www.example.com)
```

Country-code TLDs (ccTLDs) such as `.np` (Nepal) and `.uk` (United Kingdom) are managed by national registries. Compound ccTLDs such as `.com.np` are positioned at the TLD level.

#### DNS Caching

DNS responses are cached at multiple levels: the browser cache, the OS cache, and the ISP resolver cache. Each DNS record includes a **TTL (Time to Live)** value that specifies how long the record should be cached before a fresh query is required.

### Search Engines

A search engine discovers, indexes, and retrieves web content in response to user queries. It operates in three stages:

1. **Crawling** uses automated bots (spiders/crawlers) to systematically browse the Web by following hyperlinks, discovering new and updated content.
2. **Indexing** analyses discovered pages by keywords, freshness, and relevance, and stores them in a searchable database called the index.
3. **Ranking** retrieves matching results from the index and ranks them using algorithms that consider relevance, authority, and user engagement. The discipline of optimising for higher rankings is called Search Engine Optimisation (SEO).

Major search engines include Google, Bing, DuckDuckGo, Baidu, and Yandex.

### Web Browsers

A web browser retrieves, presents, and enables navigation of web resources. It interprets HTML, CSS, and JavaScript to render web pages. Popular browsers include Chrome, Firefox, Safari, Edge, Opera, and Brave.

#### Browser Architecture

1. **User Interface** includes the address bar, navigation buttons, bookmarks, and tabs.
2. **Browser Engine** bridges the user interface and the rendering engine, translating user actions into commands.
3. **Rendering Engine** parses HTML and CSS to display visual output. Engines include Blink (Chrome, Edge, Opera), Gecko (Firefox), and WebKit (Safari).
4. **Networking Component** handles HTTP/HTTPS requests, cookie management, and response caching.
5. **JavaScript Engine** parses and executes JavaScript. Major engines include V8 (Chrome) and SpiderMonkey (Firefox).
6. **Data Storage** manages cookies, LocalStorage, SessionStorage, IndexedDB, and Cache API.

#### Browser Rendering Pipeline

1. **HTML Parsing** constructs the Document Object Model (DOM), a tree representation of the document.
2. **CSS Parsing** constructs the CSS Object Model (CSSOM), which defines visual styles.
3. **Render Tree Construction** combines DOM and CSSOM into a tree of visible elements only.
4. **Layout (Reflow)** calculates the exact position and dimensions of each element.
5. **Painting** converts each element into pixels on the screen.
6. **Compositing** combines multiple painted layers for complex visual effects.

#### Browser Features

**Developer Tools** allow inspection of HTML/CSS, JavaScript debugging, network monitoring, and performance analysis.

**Security Features** include the same-origin policy, HTTPS enforcement, pop-up blockers, and phishing/malware protection.

**Modern Web APIs** include PWA support, WebRTC for real-time communication, WebAssembly for high-performance compiled code, Geolocation API, and Notifications API.

---

## 1.3 HTML Basics: Syntax, Tags, Attributes, Document Structure

### Introduction to HTML

HTML (HyperText Markup Language) is the standard markup language used to define the structure and content of web pages. It uses elements (defined by tags) and attributes to describe how content should be organised. HTML is not a programming language because it does not contain logic, loops, or conditionals. It is a declarative language that tells the browser what content exists and how it is structured. The current version is HTML5.

### HTML Document Structure

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Webpage</title>
    <link rel="icon" href="images/favicon.ico" />
    <style>
      h1 {
        font-size: 100px;
      }
    </style>
  </head>
  <body>
    <h1>Welcome to my webpage</h1>
  </body>
</html>
```

- **`<!DOCTYPE html>`** tells the browser that this is an HTML5 document.
- **`<html lang="en">`** is the root element. The `lang` attribute specifies the content language for screen readers and search engines.
- **`<head>`** contains metadata not directly displayed on the page:
  - **`<meta charset="UTF-8">`** specifies character encoding for correct display of special characters.
  - **`<meta name="viewport" ...>`** configures responsive design by setting viewport width to device width.
  - **`<title>`** defines the page title shown in the browser tab and used by search engines.
  - **`<link>`** links to external resources such as favicons and stylesheets.
  - **`<style>`** contains embedded CSS rules.
- **`<body>`** contains all visible content.

### Tags and Attributes

Most elements consist of an opening tag (e.g., `<p>`), content, and a closing tag (e.g., `</p>`). Some elements are self-closing and do not have content (e.g., `<br />`, `<hr />`, `<img />`, `<input />`).

Attributes provide additional information and are specified within the opening tag as `attribute="value"`. For example, `<input type="number" placeholder="Enter your age" />` restricts input to numeric values and displays hint text.

| Element          | Description                                                  |
| :--------------- | :----------------------------------------------------------- |
| `<p>`            | Defines a paragraph of text                                  |
| `<h1>` to `<h6>` | Defines headings, from largest (`<h1>`) to smallest (`<h6>`) |
| `<br />`         | Inserts a line break (self-closing)                          |
| `<hr />`         | Inserts a horizontal rule (self-closing)                     |

### Text Formatting Tags

Semantic formatting tags convey meaning in addition to styling. **`<strong>`** indicates strong importance and is rendered bold. Screen readers may emphasise this text. **`<em>`** indicates emphasis and is rendered italic.

Visual formatting tags affect appearance only. **`<b>`** renders bold and **`<i>`** renders italic, without conveying additional meaning.

Other formatting tags include **`<mark>`** for highlighted text, **`<del>`** for strikethrough (deleted content), and **`<ins>`** for underlined (inserted content).

```html
<strong>This text carries strong importance</strong>
<em>This text is emphasised</em>
<mark>This text is highlighted</mark>
<del>This text has been deleted</del>
<ins>This text has been inserted</ins>
```

Prefer semantic tags (`<strong>`, `<em>`) over visual tags (`<b>`, `<i>`) for better accessibility and SEO.

### Comments

HTML comments are notes in the source code that are not rendered by the browser. The syntax is `<!-- comment text -->`. Comments are visible in "View Source" but not in the rendered output.

```html
<!-- This is a comment; it will not be displayed on the page -->
<!-- TODO: Add login form -->
<p>This paragraph is visible to users</p>
```

### Hyperlinks

The anchor element (`<a>`) creates hyperlinks for navigation between pages, websites, and sections within a page.

```html
<a href="https://www.youtube.com">Visit YouTube</a>
<a href="about_us.html">About Us</a>
```

- **`href`** specifies the destination URL (required attribute).
- **`target="_self"`** (default) opens in the same tab, and **`target="_blank"`** opens in a new tab.

**Bookmark links** navigate to specific sections within the same page by referencing an element's `id` with `#`:

```html
<a href="#introduction">Jump to Introduction</a>

<h2 id="introduction">Introduction</h2>
<p>This section will be scrolled into view when the link is clicked.</p>
```

**Email links** use the `mailto:` scheme to open the default email client:

```html
<a href="mailto:info@example.com">Send Email</a>
```

### Metadata

Metadata resides within the `<head>` element and provides information about the document to browsers, search engines, and web services. It is not displayed on the page.

```html
<head>
  <meta charset="UTF-8" />
  <meta name="description" content="An introduction to web programming" />
  <meta name="keywords" content="HTML, CSS, web development" />
  <meta name="author" content="Author Name" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
</head>
```

| Attribute            | Purpose                                                                                 |
| :------------------- | :-------------------------------------------------------------------------------------- |
| `charset`            | Specifies the character encoding (typically `UTF-8`)                                    |
| `name="description"` | Provides a summary of the page for search engine result snippets                        |
| `name="keywords"`    | Lists keywords for search engine indexing (largely deprecated by modern search engines) |
| `name="author"`      | Identifies the document's author                                                        |
| `name="viewport"`    | Controls viewport behaviour on mobile devices; essential for responsive design          |

Without the viewport meta tag, mobile browsers render pages at a virtual desktop width and then scale down, making text too small to read.

---

## 1.4 Forms and Inputs, Tables, Lists, Multimedia

### Forms and Input Elements

> Design an HTML form for student registration. $\text{[4 marks]}$ (Model Question)

HTML forms collect user input and submit it to a server. The `<form>` element is the container, and `<input>` types provide different input mechanisms.

```html
<form action="/submit" method="post">
  <!-- form controls go here -->
</form>
```

- **`action`** specifies the URL to which form data is submitted.
- **`method`** specifies the HTTP method: `get` (appends data to URL) or `post` (sends data in the request body).

#### Input Types

| Input Type | Description                      | Key Attributes                |
| :--------- | :------------------------------- | :---------------------------- |
| `text`     | Single-line text input           | `maxlength`, `placeholder`    |
| `number`   | Numeric input with spinner       | `min`, `max`, `step`          |
| `password` | Text input that masks characters | `minlength`, `maxlength`      |
| `email`    | Validates email format           | `placeholder`                 |
| `checkbox` | Boolean toggle                   | `checked`                     |
| `radio`    | Single selection from a group    | `name` (groups buttons), `id` |
| `date`     | Date picker                      | `min`, `max`                  |
| `time`     | Time picker                      |                               |
| `color`    | Colour picker                    |                               |
| `file`     | File upload                      | `accept`, `multiple`          |
| `search`   | Search input                     | `placeholder`                 |
| `submit`   | Submits the form                 | `value`                       |
| `reset`    | Resets all form fields           | `value`                       |

**Additional form elements:**

- **`<label>`** associates descriptive text with a form control. The `for` attribute should match the `id` of the associated input.
- **`<select>`** creates a dropdown menu containing `<option>` elements.
- **`<textarea>`** creates a multi-line text input with `rows` and `cols` attributes.

```html
<form action="#" method="post">
  <label for="name">Name:</label><br />
  <input type="text" id="name" name="name" required /><br /><br />

  <label for="age">Age:</label><br />
  <input type="number" id="age" name="age" required /><br /><br />

  <label for="email">Email:</label><br />
  <input type="email" id="email" name="email" required /><br /><br />

  <label for="course">Course of Study:</label><br />
  <select id="course" name="course" required>
    <option value="">Select a course</option>
    <option value="science">Science</option>
    <option value="math">Math</option>
    <option value="english">English</option></select
  ><br /><br />

  <label>Gender:</label><br />
  <label for="male">Male</label>
  <input id="male" type="radio" name="gender" /><br />
  <label for="female">Female</label>
  <input id="female" type="radio" name="gender" /><br /><br />

  <label for="message">Message:</label><br />
  <textarea id="message" name="message" rows="4" cols="40"></textarea>
  <br /><br />

  <button type="submit">Submit</button>
</form>
```

The `required` attribute enforces client-side validation, preventing submission if the field is empty. The `name` attribute on radio buttons groups them so only one option can be selected.

### Tables

HTML tables organise data into rows and columns. Tables should be used for tabular data, not for page layout.

| Element     | Purpose                                             |
| :---------- | :-------------------------------------------------- |
| `<table>`   | Container for the entire table                      |
| `<caption>` | Title or description of the table                   |
| `<thead>`   | Groups the header row(s)                            |
| `<tbody>`   | Groups the data rows                                |
| `<tfoot>`   | Groups the footer row(s)                            |
| `<tr>`      | Defines a table row                                 |
| `<th>`      | Defines a header cell (bold and centred by default) |
| `<td>`      | Defines a data cell                                 |

```html
<table>
  <caption>
    Student Records
  </caption>
  <thead>
    <tr>
      <th>First Name</th>
      <th>Last Name</th>
      <th>Gender</th>
      <th>Year of Birth</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Albert</td>
      <td>Einstein</td>
      <td>Male</td>
      <td>1879</td>
    </tr>
    <tr>
      <td>Stephen</td>
      <td>Hawking</td>
      <td>Male</td>
      <td>1942</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="4">End of records</td>
    </tr>
  </tfoot>
</table>
```

#### Cell Spanning

**`colspan`** makes a cell extend horizontally across multiple columns. **`rowspan`** makes a cell extend vertically across multiple rows. Subsequent rows should omit the cell in the column already occupied by the spanning cell.

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Weekly Schedule</title>
    <style>
      table {
        border-collapse: collapse;
        width: 600px;
        text-align: center;
      }
      th,
      td {
        border: 2px solid black;
        padding: 10px;
      }
    </style>
  </head>
  <body>
    <table>
      <tr>
        <th colspan="4">Weekly Schedule</th>
      </tr>
      <tr>
        <th>Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
      </tr>
      <tr>
        <td>9:00 AM</td>
        <td rowspan="2"><b>Team Meeting</b></td>
        <td>Development</td>
        <td>Development</td>
      </tr>
      <tr>
        <td>10:00 AM</td>
        <td>Code Review</td>
        <td rowspan="2"><b>Workshop</b></td>
      </tr>
      <tr>
        <td>11:00 AM</td>
        <td colspan="2"><b>Lunch Break</b></td>
      </tr>
    </table>
  </body>
</html>
```

![Table with rowspan and colspan](/images/unit-1/table-with-rowspan-colspan.webp)

Lists can be embedded within table cells:

```html
<html>
  <head>
    <title>List inside table</title>
    <style>
      table,
      th,
      td {
        border: 1px solid black;
        border-collapse: collapse;
      }
      th,
      td {
        padding: 0 20px;
      }
    </style>
  </head>
  <body>
    <table>
      <tr>
        <th>Drinks</th>
        <th>Snacks</th>
      </tr>
      <tr>
        <td>
          <ol>
            <li>Coke</li>
            <li>Sprite</li>
          </ol>
        </td>
        <td>Momo</td>
      </tr>
      <tr>
        <td>
          <ul>
            <li>Milk</li>
            <li>Coffe</li>
          </ul>
        </td>
        <td>Chowmin</td>
      </tr>
    </table>
  </body>
</html>
```

![Table with list](/images/unit-1/table-with-list.webp)

### Lists

**Unordered Lists (`<ul>`)** present items with bullet markers:

| `type` Value | Marker Style            |
| :----------- | :---------------------- |
| `disc`       | Filled circle (default) |
| `square`     | Filled square           |
| `circle`     | Hollow circle           |

**Ordered Lists (`<ol>`)** present items with sequential markers:

| `type` Value | Numbering Style                       |
| :----------- | :------------------------------------ |
| `1`          | Arabic numerals (1, 2, 3) (default)   |
| `A`          | Uppercase letters (A, B, C)           |
| `a`          | Lowercase letters (a, b, c)           |
| `I`          | Uppercase Roman numerals (I, II, III) |
| `i`          | Lowercase Roman numerals (i, ii, iii) |

```html
<ul type="square">
  <li>First item</li>
  <li>Second item</li>
  <li>Third item</li>
</ul>

<ol type="A">
  <li>First item</li>
  <li>Second item</li>
  <li>Third item</li>
</ol>
```

Lists within `<nav>` elements are commonly used for navigation menus:

```html
<nav>
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

### Inline Frames (iframe)

The `<iframe>` element embeds another HTML document within the current document.

```html
<iframe
  src="https://www.example.com"
  title="Example Website"
  width="600"
  height="400"
>
  Your browser does not support inline frames.
</iframe>
```

- **`src`** is the URL of the document to embed.
- **`title`** describes the embedded content for accessibility.
- **`width` / `height`** set dimensions in pixels.

The text between the tags is fallback content for browsers that do not support iframes. Embedding third-party content via iframes introduces security risks such as clickjacking. Many sites use `X-Frame-Options` or `frame-ancestors` CSP directive to prevent iframe embedding.

### Multimedia Elements

#### Images

```html
<img
  src="images/building.webp"
  height="300"
  alt="An image of the Brandenburg Gate in Berlin"
/>
```

- **`src`** is the path or URL to the image.
- **`alt`** is alternative text for accessibility and when the image cannot load.
- **`height` / `width`** set dimensions. Specifying one allows proportional calculation of the other.

#### Audio

```html
<audio controls autoplay loop>
  <source src="audio.mp3" type="audio/mpeg" />
  Your browser does not support the audio element.
</audio>
```

- **`controls`** displays playback controls.
- **`autoplay`** begins playback automatically (may be blocked by browsers).
- **`loop`** restarts playback when it ends.

The `<source>` element specifies the file and MIME type. Common types include `audio/mpeg` (.mp3), `audio/ogg`, and `audio/wav`.

#### Video

```html
<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4" />
  <source src="movie.ogg" type="video/ogg" />
  Your browser does not support the video tag.
</video>
```

Multiple `<source>` elements allow the browser to select the first supported format.

External videos from platforms like YouTube are embedded using iframes:

```html
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="YouTube video player"
  frameborder="0"
  allow="picture-in-picture"
  allowfullscreen
></iframe>
```

### Tooltips

The `title` attribute provides a tooltip that appears when the user hovers over the element.

```html
<p title="This is a tooltip">Hover over this text to see a tooltip.</p>
<a href="https://example.com" title="Click to visit Example.com">Link with tooltip</a>
```

---

## 1.5 Semantic HTML5 Elements

> What are semantic HTML5 elements? Explain. $\text{[4 marks]}$ (2082 Chaitra - BEI)
> Explain the concept of semantic web. $\text{[4 marks]}$ (Model Question)

### Semantic Elements

Semantic elements are HTML5 elements that describe the purpose and meaning of their content, unlike generic containers such as `<div>` and `<span>` that carry no inherent meaning.

Using semantic elements improves:

- **Accessibility** because screen readers can understand the page structure.
- **SEO** because search engines can better index the content.
- **Maintainability** because developers can understand the layout from the markup.

| Element     | Purpose                                                                                        |
| :---------- | :--------------------------------------------------------------------------------------------- |
| `<header>`  | Introductory content or navigation links, typically at the top of the page or section          |
| `<nav>`     | A section containing navigation links                                                          |
| `<main>`    | The dominant content of the document; should appear only once per page                         |
| `<section>` | A thematic grouping of content, typically with a heading                                       |
| `<article>` | Self-contained content that could be independently distributed (e.g., a blog post, news story) |
| `<aside>`   | Content tangentially related to the surrounding content (e.g., a sidebar)                      |
| `<footer>`  | Footer content, typically containing copyright notices, contact information, or related links  |

```html
<header>
  <h1>Website Title</h1>
  <nav>
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#about">About</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</header>

<main>
  <section>
    <h2>Introduction</h2>
    <p>Introductory content goes here.</p>
  </section>

  <section>
    <h2>Articles</h2>
    <article>
      <h3>Article Title</h3>
      <p>Article content goes here.</p>
    </article>
  </section>

  <aside>
    <h2>Related Information</h2>
    <p>Supplementary content relevant to the main content.</p>
  </aside>
</main>

<footer>
  <p>&copy; 2024 My Website. All rights reserved.</p>
</footer>
```

### Semantic Web

The Semantic Web is an extension of the World Wide Web envisioned by Tim Berners-Lee. While the traditional web is a "Web of Documents" designed to be read by humans, the Semantic Web is a "Web of Data" designed to be read and understood by machines. Information is structured so that computers can understand what the data means, not just where it is.

"Semantics" refers to meaning. The Semantic Web provides a framework that allows data to be shared and reused across applications by giving it explicit, machine-readable meaning. Instead of just linking documents, it links data points, concepts, and relationships. Machines can understand context and intent. Data in different systems can communicate with each other. Machines can reason and draw conclusions.

**Example:** On the traditional web, planning a trip requires manually searching for conference dates, checking maps for hotels, and searching for restaurants. On the Semantic Web, an automated agent can do this because the conference page contains structured metadata such as `[Event: Conference]`, `[Location: Tokyo Big Sight]`, `[Dates: Oct 12-14]`. The agent can cross-reference this with calendars, hotel databases, and restaurant databases automatically.

### Core Components: RDF and OWL

**RDF (Resource Description Framework)** is the foundational data model of the Semantic Web. It breaks down knowledge into three-part statements called triples, forming a graph structure. A triple consists of a Subject (the thing you are talking about), a Predicate (the relationship), and an Object (the value or related thing). For example, "The Matrix was directed by the Wachowskis" becomes Subject: `<The Matrix>`, Predicate: `<directed_by>`, Object: `<The Wachowskis>`. In the Semantic Web, these are URIs (Uniform Resource Identifiers) that point to specific definitions, preventing ambiguity.

**OWL (Web Ontology Language)** provides a way to create complex vocabularies (ontologies) and apply logic to RDF statements. It is built on top of RDF and adds reasoning capabilities. OWL allows defining classes, properties, and rules. For example, equivalence states that `Zip_Code` in one system means the same as `PostalCode` in another. Hierarchy states that `Dog` is a subclass of `Mammal`, so an OWL reasoner can deduce that `[Fido] [is a] [Mammal]` from `[Fido] [is a] [Dog]`. Characteristics can declare that `<is_married_to>` is symmetric, so if `[John] [is_married_to] [Jane]`, the reverse is also true.

In short, RDF provides the structure to describe data, and OWL provides the vocabulary and logic to understand and reason with it.

---

## 1.6 CSS Basics: Selectors, Properties, Values, Box Model

### Introduction to CSS

CSS (Cascading Style Sheets) is a style sheet language used to describe the presentation of HTML documents. It separates visual presentation from structural content, enabling control over typography, colour, spacing, layout, and responsiveness. CSS is one of the three core technologies of the Web alongside HTML and JavaScript.

### Adding CSS to HTML

- **Inline CSS** is applied directly to an element via the `style` attribute (e.g., `<h2 style="color: blue;">`). Inline styles have the highest specificity.
- **Internal CSS** is written inside a `<style>` element in the document's `<head>`. It affects only the current document.
- **External CSS** is written in a separate `.css` file and linked via `<link rel="stylesheet" href="style.css">`. This is the preferred method.

Inline CSS overrides internal and external CSS. When internal and external stylesheets conflict, the one declared last takes precedence.

```html
<head>
  <link rel="stylesheet" href="style.css" />
  <style>
    h2 {
      color: green;
      background-color: black;
    }
  </style>
</head>
<body>
  <h2>Styled by internal CSS</h2>
  <h2 style="color: blue; background: yellow;">Styled by inline CSS</h2>
</body>
```

### Selectors

| Selector  | Syntax               | Specificity | Description                                                |
| :-------- | :------------------- | :---------- | :--------------------------------------------------------- |
| Universal | `*`                  | Lowest      | Selects all elements                                       |
| Element   | `p`, `h1`            | Low         | Selects all instances of a tag                             |
| Class     | `.classname`         | Medium      | Selects elements with a given class (reusable)             |
| ID        | `#idname`            | High        | Selects a single element with a given ID (unique per page) |
| Attribute | `input[type="text"]` | Medium      | Selects elements matching an attribute condition           |

Specificity determines which rule applies when multiple rules target the same element. In ascending order: element selectors < class/attribute selectors < ID selectors < inline styles. The `!important` declaration overrides all specificity but should be used sparingly.

```css
* {
  box-sizing: border-box;
}
p {
  color: blue;
}
.green-element {
  color: green;
}
#red-paragraph {
  color: red;
}
input[type="text"] {
  border: 2px solid purple;
  padding: 5px;
}
```

### Colours

CSS supports multiple colour notations:

- **Named colours** are predefined keywords (e.g., `red`, `blue`).
- **Hexadecimal** uses six-digit hex codes (e.g., `#ff5733`) or three-digit shorthand (e.g., `#f00`).
- **RGB** uses functional notation (e.g., `rgb(255, 87, 51)`).
- **HSL** uses hue, saturation, and lightness (e.g., `hsl(9, 100%, 60%)`).
- **RGBA / HSLA** adds an alpha (transparency) channel (e.g., `rgba(200, 0, 0, 0.7)`).

### The Box Model

Every HTML element is rendered as a rectangular box with four layers:

1. **Content** is the innermost area containing text, images, or child elements, sized by `width` and `height`.
2. **Padding** is space between the content and the border. The background colour extends through padding.
3. **Border** is a line surrounding the padding, configurable in width, style, and colour.
4. **Margin** is space outside the border separating the element from neighbours. Margins are transparent.

![Box Model](/images/unit-1/box_model.webp)

**Height and width** can use absolute units (pixels) or relative units (percentages, `em`, `rem`, `vw`, `vh`). Percentage values are relative to the parent element.

**Margin shorthand** accepts one to four values: one value applies to all sides; two values set vertical and horizontal; four values set top, right, bottom, left (clockwise). Adjacent vertical margins collapse, meaning the larger margin is used rather than both.

**Padding shorthand** follows the same pattern but cannot have negative values and does not collapse.

**Box sizing** controls how `width` and `height` are calculated. With `content-box` (default), width applies only to the content, so total width equals width plus padding plus border. With `border-box`, width includes content, padding, and border, making sizing more predictable. Standard practice is `* { box-sizing: border-box; }`.

```css
/* content-box: total rendered width = 200 + 40 + 20 = 260px */
.contentBox {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 10px solid black;
}

/* border-box: total rendered width = 200px (padding and border included) */
.borderBox {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 10px solid black;
}
```

### Display and Element Types

| Type         | Behaviour                                                             | Width/Height | Examples                              |
| :----------- | :-------------------------------------------------------------------- | :----------- | :------------------------------------ |
| Block        | Occupies full available width; starts on a new line                   | Accepted     | `<div>`, `<p>`, `<h1>` to `<h6>`, `<li>` |
| Inline       | Occupies only as much width as its content; does not start a new line | Ignored      | `<a>`, `<span>`, `<strong>`, `<em>`   |
| Inline-block | Flows inline but accepts width and height                             | Accepted     | `<button>`, `<input>`, `<img>`        |

The `display` property overrides defaults: `display: block`, `display: inline`, `display: inline-block`, or `display: none` (removes the element from layout).

### Text and Font Properties

**Text properties** control alignment and decoration:

- `text-align` positions text: `left`, `center`, `right`, or `justify`.
- `text-decoration` adds visual effects: `underline`, `overline`, `line-through`, or `none`.
- `text-transform` changes capitalisation: `uppercase`, `lowercase`, or `capitalize`.

**Font properties** control typeface:

- `font-family` specifies a prioritised list of fonts with a generic family as fallback (e.g., `sans-serif`).
- `font-size` sets type size. The `rem` unit is preferred for responsive design. Setting `html { font-size: 62.5%; }` makes `1rem` equal to `10px`.
- `font-weight` controls thickness with keywords (`lighter`, `normal`, `bold`) or numeric values (100 to 900).
- `line-height` sets spacing between lines. A unitless ratio (e.g., `1.5`) scales with font size.

**Google Fonts** can be included via a `<link>` element:

```html
<link
  href="https://fonts.googleapis.com/css2?family=Playwrite+CU:wght@100..400&display=swap"
  rel="stylesheet"
/>
```

```css
p {
  font-family: "Playwrite CU", Arial, Helvetica, sans-serif;
  font-weight: lighter;
}
```

### Borders and Border Radius

Border properties (`border-width`, `border-style`, `border-color`) can be set per side. The shorthand `border: 10px solid black` sets all three. `border-radius` creates rounded corners. A single value rounds all corners equally. Setting `border-radius: 50%` on a square creates a circle.

### Backgrounds

- `background-color` sets a solid background colour.
- `background-image: url("image.webp")` sets a background image.
- `background-repeat` controls repetition: `repeat`, `no-repeat`, `repeat-x`, `repeat-y`.
- `background-size: cover` scales to cover the container; `contain` scales to fit without cropping.
- `background-attachment: fixed` keeps the image stationary during scrolling (parallax effect); `scroll` scrolls with content.

The `rgba()` function applies transparency only to the specific property, leaving children opaque. The `opacity` property applies transparency to the entire element and all children.

**Gradients** create smooth colour transitions. `linear-gradient(direction, colour-stops)` produces a linear transition. `radial-gradient(shape, colour-stops)` produces a radial transition from centre outward.

### Shadows

`box-shadow` syntax: `box-shadow: h-offset v-offset blur spread colour [inset]`.

- **h-offset / v-offset** set horizontal and vertical displacement.
- **blur** sets blur radius; higher values produce softer shadows.
- **spread** expands or contracts the shadow.
- **inset** places the shadow inside the element.

```css
div {
  box-shadow:
    5px 5px 5px 0px lightseagreen inset,
    5px 5px 3px lightblue;
}
```

### Combinators

| Combinator       | Syntax  | Description                                            |
| :--------------- | :------ | :----------------------------------------------------- |
| Descendant       | `A B`   | Selects all `B` elements nested inside `A` (any depth) |
| Child            | `A > B` | Selects `B` elements that are direct children of `A`   |
| Adjacent sibling | `A + B` | Selects the first `B` immediately following `A`        |
| General sibling  | `A ~ B` | Selects all `B` siblings that follow `A`               |

```css
h2 + p {
  color: green;
} /* Only the first paragraph after h2 */
h2 ~ p {
  font-weight: bold;
  color: violet;
} /* All paragraphs after h2 */
```

### Attribute Selectors

- `[attr]` selects elements that have the attribute.
- `[attr="value"]` selects elements with an exact value match.
- `[attr^="value"]` selects elements where the attribute starts with the value.
- `[attr$="value"]` selects elements where the attribute ends with the value.
- `[attr*="value"]` selects elements where the attribute contains the value.

```css
input[type="email"],
input[type="password"] {
  height: 25px;
  width: 150px;
  border-radius: 30px;
  border: 1px solid black;
}
input[type="submit"] {
  background-color: brown;
  border: none;
  border-radius: 10px;
}
```

### Pseudo-Classes

Pseudo-classes target elements in specific states or positions, appended with a single colon (`:`).

| Pseudo-class                   | Description                                                            |
| :----------------------------- | :--------------------------------------------------------------------- |
| `:hover`                       | Mouse pointer is over the element                                      |
| `:active`                      | Element is being activated (clicked)                                   |
| `:focus`                       | Element has input focus                                                |
| `:visited`                     | Link has been visited                                                  |
| `:first-child` / `:last-child` | First or last child of its parent                                      |
| `:nth-child(n)`                | The n-th child (supports formulas like `2n` for even, `odd` for odd)   |
| `:valid` / `:invalid`          | Form input passes or fails validation                                  |
| `:checked`                     | Checkbox or radio button is selected                                   |

Pseudo-classes can be chained: `input:focus:invalid` styles an input that has focus and is currently invalid.

### Pseudo-Elements

Pseudo-elements target specific parts of an element or insert generated content, using double colons (`::`) in modern CSS.

- `::before` / `::after` insert generated content before or after an element's content. Both require the `content` property.
- `::first-line` styles the first line of text in a block element.
- `::first-letter` styles the first letter (useful for drop-cap effects).
- `::selection` styles text selected by the user.
- `::placeholder` styles placeholder text in input fields.

```css
.quote::before,
.quote::after {
  content: '"';
  font-size: 2em;
  color: #3498db;
}
h1::after {
  content: "";
  position: absolute;
  width: 0%;
  height: 2px;
  background: blue;
  transition: all 1s ease-in-out;
}
h1:hover::after {
  width: 100%;
}
```

### Transitions

CSS transitions create smooth animations between property changes, triggered by state changes such as `:hover`.

- `transition-property` is the CSS property to animate (or `all`).
- `transition-duration` is the animation duration (e.g., `800ms`, `0.3s`).
- `transition-timing-function` is the acceleration curve: `ease`, `linear`, `ease-in-out`, or `cubic-bezier()`.
- `transition-delay` is the delay before the transition starts.

Shorthand: `transition: all 800ms ease-in-out;`.

```css
div {
  height: 300px;
  width: 300px;
  background-color: brown;
  transition: 800ms ease-in-out;
}
div:hover {
  width: 460px;
  height: 460px;
}
```

### Positioning

| Value      | Behaviour                                                                          | Document Flow         | Offset Reference                           |
| :--------- | :--------------------------------------------------------------------------------- | :-------------------- | :----------------------------------------- |
| `static`   | Default; element follows normal flow                                               | In flow               | Offsets have no effect                     |
| `relative` | Offset from its original position; original space is preserved                     | In flow               | Own original position                      |
| `absolute` | Removed from flow; positioned relative to nearest positioned ancestor              | Out of flow           | Nearest positioned ancestor (or viewport)  |
| `fixed`    | Removed from flow; positioned relative to the viewport                             | Out of flow           | Viewport (stays in place during scrolling) |
| `sticky`   | Behaves as `relative` until a scroll threshold is reached, then behaves as `fixed` | In flow (until stuck) | Scroll threshold (`top`, `bottom`, etc.)   |

An element is "positioned" if its `position` value is anything other than `static`. The `z-index` property controls stacking order among positioned elements.

```css
.container {
  position: relative;
}
.absolute-element {
  position: absolute;
  top: 50px;
  right: 20px;
}
.fixed-element {
  position: fixed;
  top: 10px;
  right: 10px;
  z-index: 1000;
}
.sticky-element {
  position: sticky;
  top: 0;
}
```

### Centering Techniques

- **Horizontal centering of block elements:** `margin: 0 auto` (requires a defined width).
- **Centering inline content:** `text-align: center` on the parent.
- **Vertical centering:** `align-content: center` on a container with a defined height, or use Flexbox/Grid.
- **Full viewport centering:** Set `html` and `body` to `height: 100%`, then use `align-content: center` on the body.

### Flexbox

Flexbox is a one-dimensional layout system that distributes space among items in a row or column.

**Flex container properties** (applied to parent):

- `display: flex` establishes a flex container.
- `flex-direction` sets the main axis: `row` (default) or `column`.
- `justify-content` aligns along the main axis: `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly`.
- `align-items` aligns along the cross axis: `stretch` (default), `flex-start`, `flex-end`, `center`.
- `flex-wrap` controls wrapping: `nowrap` (default) or `wrap`.
- `gap` sets spacing between flex items.

**Flex item properties** (applied to children):

- `flex-grow` controls how much an item grows relative to others.
- `flex-shrink` controls how much an item shrinks when space is insufficient.
- `flex-basis` sets the initial size before growing or shrinking.
- `align-self` overrides `align-items` for a specific item.

```css
body {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
}
.flex-layout {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 20px;
}
.container {
  width: min(350px, 100%);
}
```

### CSS Grid

CSS Grid is a two-dimensional layout system for precise control over rows and columns simultaneously.

**Grid container properties:**

- `display: grid` establishes a grid container.
- `grid-template-columns` / `grid-template-rows` define sizes (e.g., `repeat(3, 1fr)`).
- `gap` sets spacing between cells.
- `grid-template-areas` defines named areas for item placement.

**Grid item properties:**

- `grid-column` / `grid-row` specify which tracks an item spans (e.g., `grid-column: 1 / 3`).
- `grid-area` assigns an item to a named area.

**Alignment properties:**

| Property          | Axis       | Applies To                 | Description                                                               |
| :---------------- | :--------- | :------------------------- | :------------------------------------------------------------------------ |
| `justify-items`   | Horizontal | All items (in their cells) | `stretch`, `start`, `end`, `center`                                       |
| `align-items`     | Vertical   | All items (in their cells) | `stretch`, `start`, `end`, `center`                                       |
| `place-items`     | Both       | All items                  | Shorthand for `align-items` and `justify-items`                           |
| `justify-content` | Horizontal | Entire grid (in container) | `start`, `end`, `center`, `space-between`, `space-around`, `space-evenly` |
| `align-content`   | Vertical   | Entire grid (in container) | Same values as `justify-content`                                          |
| `place-content`   | Both       | Entire grid                | Shorthand for `align-content` and `justify-content`                       |
| `justify-self`    | Horizontal | Individual item            | Overrides `justify-items` for one item                                    |
| `align-self`      | Vertical   | Individual item            | Overrides `align-items` for one item                                      |
| `place-self`      | Both       | Individual item            | Shorthand for `align-self` and `justify-self`                             |

**Named grid areas:**

```css
.parent {
  display: grid;
  height: 100vh;
  grid-template-areas:
    "sidebar header header header"
    "sidebar body   body   body"
    "sidebar body   body   body"
    "sidebar footer footer footer";
}
header {
  grid-area: header;
}
nav {
  grid-area: sidebar;
}
div {
  grid-area: body;
}
footer {
  grid-area: footer;
}
```

The **`fr` unit** represents one fraction of available space. `repeat(3, 1fr)` creates three equal columns. `repeat(auto-fit, minmax(300px, 1fr))` creates a responsive grid that adjusts the number of columns automatically, with each column at least 300px wide.

Use Flexbox for one-dimensional layouts (rows or columns) such as navigation bars. Use Grid for two-dimensional layouts (rows and columns) such as page layouts and dashboards.

### Media Queries

Media queries apply different CSS rules based on device characteristics, most commonly viewport width. They are the foundation of responsive design.

Syntax: `@media screen and (max-width: 768px) { ... }`

| Device Type | Screen Width | Approach                                                        |
| :---------- | :----------- | :-------------------------------------------------------------- |
| Mobile      | ≤ 600px      | Base styles (mobile-first) or smallest override (desktop-first) |
| Tablet      | ≤ 768px      | Medium override                                                 |
| Desktop     | ≥ 769px      | Full layout                                                     |

**Desktop-first** starts with desktop styles and uses `max-width` queries for smaller screens. **Mobile-first** starts with mobile styles and uses `min-width` queries for larger screens. Mobile-first is preferred because it aligns with progressive enhancement.

```css
/* Base (desktop-first) */
.box {
  width: 200px;
  height: 200px;
  background-color: blue;
}

@media screen and (max-width: 768px) {
  .box {
    background-color: green;
    width: 150px;
    height: 150px;
  }
}
@media screen and (max-width: 600px) {
  .box {
    background-color: red;
    width: 100px;
    height: 100px;
  }
}
```

`@media print { ... }` applies styles when the page is printed, commonly used to hide navigation and advertisements.

The viewport meta tag `<meta name="viewport" content="width=device-width, initial-scale=1.0">` is essential for responsive design.

### CSS Variables (Custom Properties)

CSS variables store reusable values. They are declared with a `--` prefix and accessed via `var()`. Declaring on `:root` makes them globally available:

```css
:root {
  --bg-primary: #ffffff;
  --text-primary: #212529;
  --accent-color: #007bff;
}
body {
  background-color: var(--bg-primary);
  color: var(--text-primary);
}
```

Changing a variable value updates all properties that reference it. Variables can be redefined inside media queries for themes or responsive adjustments.

---

## 1.7 CSS Framework: Bootstrap

Bootstrap is a free, open-source CSS framework for responsive, mobile-first front-end development. It provides a pre-built grid system, reusable components, utility classes, and responsive breakpoints.

### Getting Started

Bootstrap is included via a CDN link in the `<head>`:

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
  rel="stylesheet"
/>
```

The JavaScript bundle (required for interactive components such as modals and dropdowns) is included before the closing `</body>` tag:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

### Responsive Breakpoints

| Breakpoint  | Class Prefix | Viewport Width | Container Width |
| :---------- | :----------- | :------------- | :-------------- |
| Extra small | (none)       | < 576px        | 100%            |
| Small       | `sm`         | ≥ 576px        | 540px           |
| Medium      | `md`         | ≥ 768px        | 720px           |
| Large       | `lg`         | ≥ 992px        | 960px           |
| X-Large     | `xl`         | ≥ 1200px       | 1140px          |
| XX-Large    | `xxl`        | ≥ 1400px       | 1320px          |

### The 12-Column Grid System

Bootstrap uses a 12-column grid system. A `row` is a horizontal group of columns, and column classes specify how many of the 12 columns an element should span. Columns are responsive, meaning different widths can be specified for different breakpoints.

```html
<!-- Two equal columns on all screen sizes -->
<div class="container">
  <div class="row">
    <div class="col-6">Column 1 (6/12)</div>
    <div class="col-6">Column 2 (6/12)</div>
  </div>
</div>

<!-- Responsive: full-width on mobile, sidebar/main on medium+ screens -->
<div class="container">
  <div class="row">
    <div class="col-12 col-md-4 bg-primary">Sidebar</div>
    <div class="col-12 col-md-8 bg-secondary">Main Content</div>
  </div>
</div>
```

`col-12 col-md-4` means the element takes full width on small screens and 4 out of 12 columns on medium and larger screens. Using `col` without a number distributes space equally among columns.
