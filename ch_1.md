# Chapter 1: Introduction

## 1.1 Overview of Web Applications and Evolution of Web Architecture

### The World Wide Web

The World Wide Web (WWW) is an information system that enables documents and resources to be shared over the Internet. It was invented by Tim Berners-Lee in 1989 and operates using the Hypertext Transfer Protocol (HTTP). Users access web resources through web browsers, which render content written in markup languages such as HTML.

The Internet is the global network of interconnected computers, while the Web is one of the services that runs on top of the Internet. Other services include email, FTP, and DNS.

### Web Applications

A web application is a software program that runs on a web server and is accessed by users through a web browser over a network. Unlike desktop applications, web applications do not require installation on the user's device.

Characteristics of web applications include platform independence (accessible from any device with a browser), centralised data storage (data resides on the server), automatic updates (deployed centrally without user action), and network dependency (a functioning connection is generally required).

### Evolution of the Web

> Explain the evolution of web architecture. [3] (2082 Chaitra, Regular - BEI)

> Explain evolution of web architecture. [2] (2082 Chaitra, Regular - BCT)

**Web 1.0 (1990s to Early 2000s)** consisted of read-only static HTML pages. Interactivity was minimal and information flow was unidirectional from server to client. Typical examples include early corporate websites and online brochures.

**Web 2.0 (Mid-2000s to 2010s)** introduced user-generated content, rich interfaces powered by AJAX, and two-way communication. Social platforms, collaborative tools, and media-sharing services defined this era. Examples include Facebook, YouTube, and Gmail.

**Web 3.0 (2010s to Present)** aims to make web content machine-readable through semantic web technologies. AI, machine learning, and personalisation algorithms are central to this generation. Emerging technologies include decentralised applications (dApps) on blockchain and intelligent assistants.

| Factor            | Web 1.0 (Read)      | Web 2.0 (Social)        | Web 3.0 (Decentralised, AI)    |
| :---------------- | :------------------ | :---------------------- | :----------------------------- |
| **Content model** | Read-only, static   | User-generated, dynamic | Machine-readable, personalised |
| **Interactivity** | Minimal             | Two-way communication   | Intelligent, adaptive          |
| **Examples**      | Corporate brochures | Social networks, wikis  | Voice assistants, dApps        |

Modern web development trends include Single Page Applications (SPAs), Progressive Web Apps (PWAs), Microservices architecture, Cloud-native applications, and API-first design.

### Evolution of Web Architecture

**Monolithic Architecture** builds the entire application (UI, business logic, data access) as a single unit. It is straightforward for small projects but becomes difficult to scale. A single defect can crash the entire system. WordPress is a well-known example.

**Microservices Architecture** decomposes an application into small, independent services communicating via APIs. Each service manages its own data store and can use a different technology stack. This enables high scalability and fault tolerance but introduces operational complexity. Netflix and Amazon use this architecture.

**Event-Driven Architecture (EDA)** has services communicating indirectly by emitting and consuming events through a message broker (e.g., Apache Kafka, RabbitMQ). This provides extreme decoupling and real-time responsiveness but makes tracing logic flow more difficult.

**Serverless Architecture (Functions as a Service)** allows developers to write individual functions (e.g., AWS Lambda) triggered by events, while the cloud provider manages all server infrastructure. Drawbacks include cold start latency and vendor lock-in.

| Architecture  | Strengths                                   | Weaknesses                                | Example         |
| :------------ | :------------------------------------------ | :---------------------------------------- | :-------------- |
| Monolithic    | Simple development, easy deployment         | Poor scalability, single point of failure | WordPress       |
| Microservices | Scalable, fault-tolerant, independent teams | Operational complexity                    | Netflix, Amazon |
| Event-Driven  | Decoupled, real-time, high throughput       | Hard to trace, complex infrastructure     | LinkedIn        |
| Serverless    | No server management, cost-efficient        | Cold starts, vendor lock-in               | AWS Lambda apps |

### The Request/Response Model

**Static Request/Response:** The user enters a URL, the browser resolves the domain via DNS, sends an HTTP request, the web server locates the resource, and returns it in an HTTP response. The browser then renders the document.

![Basic Request/Response Procedure](/images/unit-1/basic-req-res.webp)

**Dynamic Request/Response:** The web server identifies the requested resource as a script file (e.g., PHP). The script is passed to the interpreter, which may execute SQL statements against a database. The database returns results, the interpreter generates final HTML, and the server returns it to the browser.

![Dynamic Request/Response Procedure](/images/unit-1/dynamic-req-res.webp)

---

## 1.2 Client-Server Architecture, HTTP, HTTPS, URLs, DNS, and Web Browsers

### Client-Server Architecture

Client-server architecture is a distributed computing model where tasks are divided between clients (service requesters) and servers (service providers). The client handles the user interface and sends requests. The server processes requests, executes business logic, manages data, and returns responses.

**Single-Tier (Monolithic) Architecture** has the UI, application logic, and data storage all in a single unit on one machine.

![Monolithic Client-Server Architecture](/images/unit-1/monolithic-client-server.webp)

**Two-Tier Architecture** divides the application into a client tier (UI) and a server tier (logic and storage), communicating directly.

![Two-tier Client-Server Architecture](/images/unit-1/two-tier-client-server.webp)

**Multi-Tier (N-Tier) Architecture** divides the application into three or more tiers: presentation, application (business logic), and data tier. Additional tiers may include caching layers, load balancers, and message queues.

![Three-tier Client-Server Architecture](/images/unit-1/three-tier-client-server.webp)

Advantages include centralised management, horizontal scalability, independent development of client and server, centralised authentication, and streamlined backup. Disadvantages include single point of failure at the server, network congestion under heavy load, design complexity in multi-tier systems, and significant infrastructure cost.

### HTTP (Hypertext Transfer Protocol)

HTTP is the foundational application-layer protocol for web communication. It is stateless (each request is independent), follows a request-response model, is text-based, and operates on TCP port 80.

#### HTTP Request Structure

![HTTP Request](/images/unit-1/http-req.webp)

An HTTP request consists of:

1. **Request Line** containing the method (GET, POST, etc.), request URI, and HTTP version.
2. **Request Headers** as key-value metadata pairs (User-Agent, Accept, cookies, etc.).
3. **Blank Line** separating headers from the body.
4. **Request Body (optional)** containing data for methods like POST and PUT.

![HTTP Request Example](/images/unit-1/http-req2.webp)

#### HTTP Response Structure

An HTTP response consists of:

1. **Status Line** with HTTP version, status code, and reason phrase.
2. **Response Headers** including Content-Type, Content-Length, Server, Date, Last-Modified, ETag, Accept-Ranges, and Connection.
3. **Blank Line** separating headers from the body.
4. **Response Body** with the actual content (HTML, JSON, image, etc.).

![HTTP Response](/images/unit-1/http-res.webp)

![HTTP Response Example](/images/unit-1/http-res2.webp)

#### HTTP Methods

| Method      | Purpose            | Description                                      |
| :---------- | :----------------- | :----------------------------------------------- |
| **GET**     | Retrieve data      | Requests a resource; read-only, no side effects  |
| **POST**    | Submit data        | Sends data to create a new resource              |
| **PUT**     | Update data        | Replaces an existing resource entirely           |
| **PATCH**   | Partial update     | Modifies part of an existing resource            |
| **DELETE**  | Remove data        | Deletes the specified resource                   |
| **HEAD**    | Retrieve headers   | Identical to GET but returns only headers        |
| **OPTIONS** | Query capabilities | Describes communication options for the resource |

The HEAD method is useful for checking cache validity, determining file size before download, and testing link validity.

#### HTTP Status Codes

**1xx (Informational):** 100 Continue (client may send body), 101 Switching Protocols (e.g., upgrading to WebSocket).

**2xx (Success):** 200 OK (request succeeded), 201 Created (new resource created), 204 No Content (success with no body).

**3xx (Redirection):** 301 Moved Permanently, 302 Found (temporary redirect), 304 Not Modified (use cached copy).

**4xx (Client Errors):** 400 Bad Request, 401 Unauthorized (no valid credentials), 403 Forbidden (authenticated but lacks permission), 404 Not Found, 429 Too Many Requests.

**5xx (Server Errors):** 500 Internal Server Error, 502 Bad Gateway (invalid upstream response), 503 Service Unavailable (overload or maintenance).

### HTTPS (HTTP Secure)

HTTPS uses TLS encryption to protect data. It provides encryption (prevents eavesdropping), authentication (server identity verified via digital certificate from a Certificate Authority), and data integrity (prevents tampering). It operates on TCP port 443. HTTPS is required for modern browser APIs such as geolocation, camera access, and service workers.

### URLs (Uniform Resource Locators)

A URL identifies a resource on the Web. Its structure is:

```
https://www.example.com:443/path/to/resource.html?key1=val1&key2=val2#section
```

| Component             | Example                  | Description                                                 |
| :-------------------- | :----------------------- | :---------------------------------------------------------- |
| **Protocol (scheme)** | `https://`               | Method used to access the resource                          |
| **Subdomain**         | `www`                    | Optional prefix to the domain name                          |
| **Domain name**       | `example`                | Human-readable name of the host                             |
| **Top-Level Domain**  | `.com`                   | Highest level in the DNS hierarchy                          |
| **Port**              | `:443`                   | Network port; defaults to 80 (HTTP) or 443 (HTTPS)          |
| **Path**              | `/path/to/resource.html` | Location of the resource on the server                      |
| **Query string**      | `?key1=val1&key2=val2`   | Key-value parameters; starts with `?`, separated by `&`     |
| **Fragment**          | `#section`               | Points to a section within the document; not sent to server |

**URL Encoding:** Special characters must be percent-encoded. Space becomes `%20` or `+`, `&` becomes `%26`, `=` becomes `%3D`, `#` becomes `%23`.

### DNS (Domain Name System)

DNS translates human-readable domain names (e.g., `www.example.com`) into IP addresses (e.g., `192.0.2.1`). It is often called "the phonebook of the Internet."

**DNS Resolution Process:** Browser cache check, OS cache check, recursive resolver query (typically ISP), root nameserver query, TLD nameserver query, authoritative nameserver returns the IP, browser establishes connection.

**DNS Record Types:**

| Record    | Purpose                                    | Example                            |
| :-------- | :----------------------------------------- | :--------------------------------- |
| **A**     | Maps domain to IPv4 address                | `example.com` to `192.0.2.1`       |
| **AAAA**  | Maps domain to IPv6 address                | `example.com` to `2001:0db8::1`    |
| **CNAME** | Alias pointing to another domain           | `www.example.com` to `example.com` |
| **MX**    | Mail server for the domain                 | Mail server for email routing      |
| **TXT**   | Text data for verification, email security | SPF, DKIM, domain verification     |
| **NS**    | Authoritative nameservers for the domain   | Nameserver delegation              |

SPF records specify which servers are authorised to send email on behalf of a domain. DKIM records publish public keys to verify digital signatures on outgoing emails. Domain verification TXT records prove ownership to third-party services.

**DNS Hierarchy:**

```
Root (.)
  └── Top-Level Domain (.com, .org, .np)
      └── Second-Level Domain (example.com)
          └── Subdomain (www.example.com)
```

DNS responses are cached at browser, OS, and ISP resolver levels. Each record has a TTL (Time to Live) specifying how long it should be cached.

### Search Engines

A search engine discovers, indexes, and retrieves web content. It operates in three stages: crawling (bots follow hyperlinks to discover content), indexing (pages are analysed and stored in a searchable database), and ranking (results are ranked by relevance, authority, and other factors). Optimising content for higher rankings is called Search Engine Optimisation (SEO).

### Web Browsers

A web browser retrieves, renders, and enables navigation of web resources. It interprets HTML, CSS, and JavaScript.

**Browser Architecture:**

1. **User Interface** includes the address bar, navigation buttons, bookmarks, and tabs.
2. **Browser Engine** bridges the UI and the rendering engine.
3. **Rendering Engine** parses HTML and CSS and displays the output. Engines include Blink (Chrome, Edge, Opera), Gecko (Firefox), and WebKit (Safari).
4. **Networking Component** handles HTTP/HTTPS requests, cookies, and caching.
5. **JavaScript Engine** parses and executes JavaScript. Engines include V8 (Chrome) and SpiderMonkey (Firefox).
6. **Data Storage** manages cookies, LocalStorage, SessionStorage, IndexedDB, and Cache API.

**Browser Rendering Pipeline:**

1. HTML Parsing and DOM Construction.
2. CSS Parsing and CSSOM Construction.
3. Render Tree Construction (combining DOM and CSSOM, excluding invisible elements).
4. Layout (Reflow) to calculate position and dimensions.
5. Painting to convert elements into pixels.
6. Compositing to merge layers for the final image.

Browsers include developer tools for debugging, security features like same-origin policy and HTTPS enforcement, and modern APIs including PWA support, WebRTC, WebAssembly, Geolocation, and Notifications.

---

## 1.3 HTML: Structure, Syntax, and Elements

### Introduction to HTML

HTML (HyperText Markup Language) is the standard markup language for defining the structure and content of web pages. It uses elements (defined by tags) and attributes. HTML is not a programming language but a declarative language that tells the browser what content exists and how it is structured. HTML5 is the current version.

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

- `<!DOCTYPE html>` declares the document as HTML5.
- `<html lang="en">` is the root element. The `lang` attribute assists screen readers and search engines.
- `<head>` contains metadata: `<meta charset="UTF-8">` for character encoding, `<meta name="viewport" ...>` for responsive design, `<title>` for the page title, `<link>` for external resources, and `<style>` for embedded CSS.
- `<body>` contains all visible content.

### Tags and Attributes

Most elements have an opening tag, content, and a closing tag (e.g., `<p>...</p>`). Self-closing (void) elements have no content or closing tag (e.g., `<br />`, `<hr />`, `<img />`, `<input />`). Attributes provide additional information using `attribute="value"` syntax within the opening tag.

| Element          | Description                        |
| :--------------- | :--------------------------------- |
| `<p>`            | Paragraph of text                  |
| `<h1>` to `<h6>` | Headings, from largest to smallest |
| `<br />`         | Line break (self-closing)          |
| `<hr />`         | Horizontal rule (self-closing)     |

### Text Formatting Tags

Semantic tags convey meaning: `<strong>` indicates strong importance (rendered bold), `<em>` indicates emphasis (rendered italic). Visual-only tags: `<b>` renders bold, `<i>` renders italic. Other tags: `<mark>` highlights text, `<del>` shows strikethrough, `<ins>` shows underline for inserted text.

```html
<strong>This text carries strong importance</strong>
<em>This text is emphasised</em>
<mark>This text is highlighted</mark>
<del>This text has been deleted</del>
<ins>This text has been inserted</ins>
```

Semantic tags (`<strong>`, `<em>`) are preferred over visual tags (`<b>`, `<i>`) for better accessibility and SEO.

### Comments

HTML comments use `<!-- comment text -->` syntax. They are not rendered by the browser but are visible in the page source.

### Hyperlinks

The `<a>` element creates hyperlinks. External link: `<a href="https://www.youtube.com">Visit YouTube</a>`. Internal link: `<a href="about_us.html">About Us</a>`.

The `href` attribute specifies the destination URL. The `target` attribute controls where the link opens: `_self` (same tab, default) or `_blank` (new tab).

**Bookmark links** navigate to a specific section within the same page by referencing an element's `id` with `#`:

```html
<a href="#introduction">Jump to Introduction</a>
<!-- further down the page -->
<h2 id="introduction">Introduction</h2>
```

**Email links** use `mailto:` scheme: `<a href="mailto:info@example.com">Send Email</a>`.

### Semantic HTML5 Elements

> What are semantic HTML5 elements? Explain. [4] (2082 Chaitra, Regular - BEI)

> Why do we need semantic elements? [2] (2082 Chaitra, Regular - BCT)

> Explain the concept of semantic web. [4] (Model Question)

Semantic elements describe the purpose and meaning of their content, unlike generic containers like `<div>` and `<span>` that carry no inherent meaning. They improve accessibility (screen readers understand page structure), SEO (search engines better index content), and maintainability (developers understand layout from markup).

| Element     | Purpose                                                                    |
| :---------- | :------------------------------------------------------------------------- |
| `<header>`  | Introductory content or navigation links at the top of the page or section |
| `<nav>`     | A section containing navigation links                                      |
| `<main>`    | The dominant content of the document; should appear only once per page     |
| `<section>` | A thematic grouping of content, typically with a heading                   |
| `<article>` | Self-contained content that could be independently distributed             |
| `<aside>`   | Content tangentially related to the surrounding content (e.g., sidebar)    |
| `<footer>`  | Footer content such as copyright, contact information, or related links    |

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

#### Semantic Web

The Semantic Web is an extension of the World Wide Web envisioned by Tim Berners-Lee. The traditional web is a "Web of Documents" designed for humans, while the Semantic Web is a "Web of Data" designed to be read and understood by machines. Information is structured so that computers can understand what the data means, not just where it is. Machines can understand context and intent, so search engines match results by meaning rather than just keywords. Data across different systems can communicate, enabling interoperability, and machines can reason and draw conclusions.

For example, on the traditional web, planning a trip requires manually searching conference dates, nearby hotels, and restaurants. On the Semantic Web, an automated agent could read metadata like `[Event: Conference]`, `[Location: Tokyo Big Sight]`, `[Dates: Oct 12-14]` and cross-reference it with calendar, hotel, and restaurant databases automatically.

**RDF (Resource Description Framework)** is the foundational data model. It breaks down knowledge into triples: Subject (the thing), Predicate (the relationship), and Object (the value or related thing). For example, "The Matrix was directed by the Wachowskis" becomes Subject: `<The Matrix>`, Predicate: `<directed_by>`, Object: `<The Wachowskis>`. These are URIs that point to universally agreed definitions, preventing ambiguity.

**OWL (Web Ontology Language)** is built on top of RDF and adds reasoning capabilities. It allows defining classes, properties, and rules. OWL supports equivalence (e.g., `Zip_Code` in System A means the same as `PostalCode` in System B), hierarchy (a `Dog` is a subclass of `Mammal`, so if Fido is a Dog, OWL deduces Fido is a Mammal), and characteristics (if `is_married_to` is symmetric, then John married to Jane implies Jane married to John).

### Lists

**Unordered Lists (`<ul>`)** display items with bullet markers. Marker styles include `disc` (default), `square`, and `circle`.

**Ordered Lists (`<ol>`)** display items with sequential markers. Numbering types include `1` (Arabic, default), `A` (uppercase letters), `a` (lowercase), `I` (uppercase Roman), and `i` (lowercase Roman).

**List Items (`<li>`)** define individual entries within either list type.

```html
<ul type="square">
  <li>First item</li>
  <li>Second item</li>
</ul>

<ol type="A">
  <li>First item</li>
  <li>Second item</li>
</ol>
```

Lists within `<nav>` elements are commonly used for site navigation menus.

## 1.4 Forms, Inputs, Tables, and Multimedia

### Forms and Input Elements

> Create an HTML form that includes Student Roll Number (Number), Student Name (Text), Student Faculty (Select field with options Computer, Electronics and Electrical Engineering) and a submit button. [4] (2082 Chaitra, Regular - BCT)

> Design an HTML form for student registration with the following: name, email, phone, program selection (dropdown), and a submit button. [4] (Model Question)

HTML forms collect user input and submit it to a server. The `<form>` element is the container. The `action` attribute specifies the submission URL, and the `method` attribute specifies the HTTP method (`get` or `post`).

**HTML Input Types:**

| Input Type | Description                   | Key Attributes                |
| :--------- | :---------------------------- | :---------------------------- |
| `text`     | Single-line text input        | `maxlength`, `placeholder`    |
| `number`   | Numeric input with spinner    | `min`, `max`, `step`          |
| `password` | Masks characters              | `minlength`, `maxlength`      |
| `email`    | Validates email format        | `placeholder`                 |
| `checkbox` | Boolean toggle                | `checked`                     |
| `radio`    | Single selection from a group | `name` (groups buttons), `id` |
| `date`     | Date picker                   | `min`, `max`                  |
| `time`     | Time picker                   |                               |
| `color`    | Colour picker                 |                               |
| `file`     | File upload                   | `accept`, `multiple`          |
| `submit`   | Submits the form              | `value`                       |
| `reset`    | Resets all fields             | `value`                       |

Additional form elements: `<label>` associates text with a control (its `for` matches the input's `id`), `<select>` creates a dropdown with `<option>` elements, and `<textarea>` creates a multi-line input with `rows` and `cols` attributes.

**Student Registration Form (BCT 2082 Q1):**

```html
<form action="#" method="post">
  <label for="roll">Student Roll Number:</label><br />
  <input type="number" id="roll" name="roll" required /><br /><br />

  <label for="name">Student Name:</label><br />
  <input type="text" id="name" name="name" required /><br /><br />

  <label for="faculty">Student Faculty:</label><br />
  <select id="faculty" name="faculty" required>
    <option value="">Select a faculty</option>
    <option value="computer">Computer</option>
    <option value="electronics">Electronics</option>
    <option value="electrical">Electrical Engineering</option></select
  ><br /><br />

  <button type="submit">Submit</button>
</form>
```

**Student Registration Form (Model Question):**

```html
<form action="#" method="post">
  <label for="name">Name:</label><br />
  <input type="text" id="name" name="name" required /><br /><br />

  <label for="email">Email:</label><br />
  <input type="email" id="email" name="email" required /><br /><br />

  <label for="phone">Phone:</label><br />
  <input type="text" id="phone" name="phone" required /><br /><br />

  <label for="program">Program:</label><br />
  <select id="program" name="program" required>
    <option value="">Select a program</option>
    <option value="bct">BCT</option>
    <option value="bei">BEI</option>
    <option value="bce">BCE</option></select
  ><br /><br />

  <button type="submit">Submit</button>
</form>
```

The `required` attribute prevents form submission if the field is empty. The `name` attribute on radio buttons groups them so only one can be selected.

### Tables

HTML tables organise data into rows and columns. They should be used for tabular data, not page layout.

| Element     | Purpose                                   |
| :---------- | :---------------------------------------- |
| `<table>`   | Container for the entire table            |
| `<caption>` | Title or description of the table         |
| `<thead>`   | Groups header rows                        |
| `<tbody>`   | Groups data rows                          |
| `<tfoot>`   | Groups footer rows                        |
| `<tr>`      | Defines a table row                       |
| `<th>`      | Header cell (bold and centred by default) |
| `<td>`      | Data cell                                 |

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
  </tbody>
  <tfoot>
    <tr>
      <td colspan="4">End of records</td>
    </tr>
  </tfoot>
</table>
```

**Cell Spanning:** `colspan` makes a cell extend across multiple columns. `rowspan` makes a cell extend across multiple rows. When a cell spans rows, subsequent rows must omit the cell in the occupied column.

![Table with rowspan and colspan](/images/unit-1/table-with-rowspan-colspan.webp)

Lists can be embedded within table cells to present structured data.

![Table with list](/images/unit-1/table-with-list.webp)

### Inline Frames (iframe)

The `<iframe>` element embeds another HTML document within the current page. Key attributes are `src` (URL to embed), `title` (accessibility description), and `width`/`height` (dimensions).

```html
<iframe src="https://www.example.com" title="Example" width="600" height="400">
  Your browser does not support inline frames.
</iframe>
```

The text between `<iframe>` tags is fallback content for unsupported browsers. Embedding third-party content introduces security risks like clickjacking.

### Multimedia Elements

**Images:** The `<img>` element is self-closing. `src` specifies the image path, `alt` provides alternative text for accessibility and SEO, and `height`/`width` set dimensions.

```html
<img src="images/building.webp" height="300" alt="Brandenburg Gate in Berlin" />
```

**Audio:** The `<audio>` element embeds sound. `controls` displays playback controls, `autoplay` starts playback automatically, and `loop` restarts on completion. The `<source>` element specifies the file and MIME type.

```html
<audio controls autoplay loop>
  <source src="audio.mp3" type="audio/mpeg" />
  Your browser does not support the audio element.
</audio>
```

**Video:** The `<video>` element embeds video. Multiple `<source>` elements allow the browser to select the first supported format.

```html
<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4" />
  <source src="movie.ogg" type="video/ogg" />
  Your browser does not support the video tag.
</video>
```

External videos from YouTube are embedded using `<iframe>` with the embed URL.

### Tooltips

The `title` attribute on any element provides a tooltip (a small text box on mouse hover).

### Metadata

Metadata resides in the `<head>` and provides information about the document to browsers and search engines. It is not displayed.

| Attribute            | Purpose                                                      |
| :------------------- | :----------------------------------------------------------- |
| `charset`            | Character encoding (typically `UTF-8`)                       |
| `name="description"` | Page summary for search result snippets                      |
| `name="keywords"`    | Keywords for indexing (largely deprecated)                   |
| `name="author"`      | Document author                                              |
| `name="viewport"`    | Controls viewport on mobile; essential for responsive design |

---

## 1.5 CSS Basics: Selectors, Properties, Values, Box Model

### Adding CSS to HTML

CSS (Cascading Style Sheets) controls the visual presentation of HTML documents. It separates presentation from structure.

CSS can be applied in three ways:

- **Inline CSS** is applied via the `style` attribute on an element (e.g., `<h2 style="color: blue;">`). It has the highest specificity.
- **Internal CSS** is written inside a `<style>` element in the `<head>`. It affects only the current document.
- **External CSS** is written in a separate `.css` file linked via `<link rel="stylesheet" href="style.css">`. This is the preferred method.

Inline CSS overrides internal and external CSS. When internal and external conflict, the one declared last takes precedence.

### Selectors

| Selector  | Syntax               | Specificity | Description                                       |
| :-------- | :------------------- | :---------- | :------------------------------------------------ |
| Universal | `*`                  | Lowest      | Selects all elements                              |
| Element   | `p`, `h1`            | Low         | Selects all instances of a tag                    |
| Class     | `.classname`         | Medium      | Selects elements with a given class (reusable)    |
| ID        | `#idname`            | High        | Selects a single element with a given ID (unique) |
| Attribute | `input[type="text"]` | Medium      | Selects elements matching an attribute condition  |

Specificity order (ascending): element selectors, class/attribute selectors, ID selectors, inline styles. The `!important` declaration overrides all specificity.

### Colours

CSS colour notations include named colours (`red`, `blue`), hexadecimal (`#ff5733`), RGB (`rgb(255, 87, 51)`), HSL (`hsl(9, 100%, 60%)`), and RGBA/HSLA with alpha transparency (e.g., `rgba(200, 0, 0, 0.7)`).

### The Box Model

Every HTML element is a rectangular box with four layers:

1. **Content** is the innermost area (sized by `width` and `height`).
2. **Padding** is space between content and border (background extends through it).
3. **Border** is a line surrounding the padding (configurable width, style, colour).
4. **Margin** is space outside the border separating elements (transparent).

![Box Model](/images/unit-1/box_model.webp)

**Box sizing:** With `content-box` (default), `width` applies only to content, so total width = width + padding + border. With `border-box`, `width` includes content, padding, and border, making sizing predictable. Standard practice is `* { box-sizing: border-box; }`.

```css
/* content-box: total = 200 + 40 + 20 = 260px */
.contentBox {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 10px solid black;
}
/* border-box: total = 200px */
.borderBox {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 10px solid black;
}
```

Margin shorthand accepts one to four values (all sides, vertical/horizontal, or top/right/bottom/left clockwise). Adjacent vertical margins collapse. Padding follows the same shorthand but does not collapse.

### Display Types

| Type         | Behaviour                                | Width/Height | Examples                         |
| :----------- | :--------------------------------------- | :----------- | :------------------------------- |
| Block        | Full available width; starts on new line | Accepted     | `<div>`, `<p>`, `<h1>` to `<h6>` |
| Inline       | Only content width; no new line          | Ignored      | `<a>`, `<span>`, `<strong>`      |
| Inline-block | Flows inline but accepts width/height    | Accepted     | `<button>`, `<input>`, `<img>`   |

The `display` property can override defaults: `block`, `inline`, `inline-block`, or `none` (removes from layout).

### Text and Font Properties

Text properties: `text-align` (left, center, right, justify), `text-decoration` (underline, overline, line-through, none), `text-transform` (uppercase, lowercase, capitalize).

Font properties: `font-family` specifies a prioritised font list with a generic fallback. `font-size` sets type size (`rem` is preferred). `font-weight` controls thickness (100 to 900 or keywords). `line-height` sets line spacing (unitless ratio preferred).

Google Fonts can be included via a `<link>` element and referenced in `font-family`.

### Borders and Border Radius

Border properties (`border-width`, `border-style`, `border-color`) can be set per side. Shorthand: `border: 10px solid black`. `border-radius` creates rounded corners. A value of `50%` on a square element creates a circle.

### Backgrounds

`background-color` sets a solid colour. `background-image: url("image.webp")` sets an image. `background-repeat` controls repetition. `background-size: cover` scales to cover the container; `contain` fits within it. `background-attachment: fixed` creates a parallax effect.

`rgba()` applies transparency only to the specific property, while `opacity` applies to the entire element and its children.

Gradients: `linear-gradient(direction, colour-stops)` produces linear transitions. `radial-gradient(shape, colour-stops)` produces radial transitions.

### Shadows

`box-shadow: h-offset v-offset blur spread colour [inset]` adds depth. Multiple shadows can be comma-separated.

```css
div {
  box-shadow:
    5px 5px 5px 0px lightseagreen inset,
    5px 5px 3px lightblue;
}
```

### Combinators

| Combinator       | Syntax  | Description                                  |
| :--------------- | :------ | :------------------------------------------- |
| Descendant       | `A B`   | All `B` nested inside `A` (any depth)        |
| Child            | `A > B` | `B` elements that are direct children of `A` |
| Adjacent sibling | `A + B` | First `B` immediately following `A`          |
| General sibling  | `A ~ B` | All `B` siblings following `A`               |

### Attribute Selectors

- `[attr]` has the attribute.
- `[attr="value"]` exact match.
- `[attr^="value"]` starts with.
- `[attr$="value"]` ends with.
- `[attr*="value"]` contains.

### Pseudo-Classes

Pseudo-classes target elements in specific states, appended with `:`.

| Pseudo-class                   | Description                           |
| :----------------------------- | :------------------------------------ |
| `:hover`                       | Mouse pointer is over the element     |
| `:active`                      | Element is being clicked              |
| `:focus`                       | Element has input focus               |
| `:visited`                     | Link has been visited                 |
| `:first-child` / `:last-child` | First or last child of parent         |
| `:nth-child(n)`                | The n-th child (supports `2n`, `odd`) |
| `:valid` / `:invalid`          | Form input passes or fails validation |
| `:checked`                     | Checkbox or radio is selected         |

### Pseudo-Elements

Pseudo-elements target parts of an element, using `::`.

- `::before` / `::after` insert generated content (require `content` property).
- `::first-line` styles the first line of a block.
- `::first-letter` styles the first letter.
- `::selection` styles user-selected text.
- `::placeholder` styles placeholder text.

### Transitions

CSS transitions animate property changes smoothly. Properties: `transition-property`, `transition-duration`, `transition-timing-function` (ease, linear, ease-in-out), `transition-delay`. Shorthand: `transition: all 800ms ease-in-out;`.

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

| Value      | Behaviour                                                    | Document Flow         | Offset Reference               |
| :--------- | :----------------------------------------------------------- | :-------------------- | :----------------------------- |
| `static`   | Default; normal flow                                         | In flow               | Offsets have no effect         |
| `relative` | Offset from original position; space preserved               | In flow               | Own original position          |
| `absolute` | Removed from flow; positioned to nearest positioned ancestor | Out of flow           | Nearest positioned ancestor    |
| `fixed`    | Removed from flow; positioned to viewport                    | Out of flow           | Viewport (stays during scroll) |
| `sticky`   | Relative until scroll threshold, then fixed                  | In flow (until stuck) | Scroll threshold               |

`z-index` controls stacking order among positioned elements.

### Centering Techniques

Horizontal centering of block elements uses `margin: 0 auto` (requires defined width). Inline content centering uses `text-align: center` on the parent. Vertical centering uses `align-content: center` or Flexbox/Grid methods.

### Flexbox

Flexbox is a one-dimensional layout system for distributing space in a row or column.

**Container properties:** `display: flex`, `flex-direction` (row or column), `justify-content` (flex-start, flex-end, center, space-between, space-around, space-evenly), `align-items` (stretch, flex-start, flex-end, center), `flex-wrap` (nowrap or wrap), `gap`.

**Item properties:** `flex-grow` (growth ratio), `flex-shrink` (shrink ratio), `flex-basis` (initial size), `align-self` (overrides container alignment).

### CSS Grid

CSS Grid is a two-dimensional layout system controlling both rows and columns.

**Container properties:** `display: grid`, `grid-template-columns`/`grid-template-rows` (e.g., `repeat(3, 1fr)`), `gap`, `grid-template-areas`.

**Item properties:** `grid-column`/`grid-row` (e.g., `grid-column: 1 / 3`), `grid-area` (named area assignment).

**Alignment properties:**

| Property          | Axis       | Applies To         | Description                                                               |
| :---------------- | :--------- | :----------------- | :------------------------------------------------------------------------ |
| `justify-items`   | Horizontal | All items in cells | `stretch`, `start`, `end`, `center`                                       |
| `align-items`     | Vertical   | All items in cells | `stretch`, `start`, `end`, `center`                                       |
| `place-items`     | Both       | All items          | Shorthand for align/justify items                                         |
| `justify-content` | Horizontal | Entire grid        | `start`, `end`, `center`, `space-between`, `space-around`, `space-evenly` |
| `align-content`   | Vertical   | Entire grid        | Same values as justify-content                                            |
| `place-content`   | Both       | Entire grid        | Shorthand for align/justify content                                       |
| `justify-self`    | Horizontal | Individual item    | Overrides justify-items for one item                                      |
| `align-self`      | Vertical   | Individual item    | Overrides align-items for one item                                        |

Named grid areas allow a visual layout mapping:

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

The `fr` unit represents one fraction of available space. `repeat(auto-fit, minmax(300px, 1fr))` creates a responsive grid that automatically adjusts column count.

Use Flexbox for one-dimensional layouts (navbars, card rows). Use Grid for two-dimensional layouts (page layouts, dashboards).

### Media Queries

Media queries apply different CSS based on device characteristics. Syntax: `@media screen and (max-width: 768px) { ... }`.

| Device  | Screen Width  | Approach                                        |
| :------ | :------------ | :---------------------------------------------- |
| Mobile  | 600px or less | Base styles (mobile-first) or smallest override |
| Tablet  | 768px or less | Medium override                                 |
| Desktop | 769px or more | Full layout                                     |

**Desktop-first** starts with desktop styles and uses `max-width` queries. **Mobile-first** starts with mobile styles and uses `min-width` queries. Mobile-first is generally preferred.

```css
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

The viewport meta tag `<meta name="viewport" content="width=device-width, initial-scale=1.0">` is essential. Without it, mobile browsers render at a desktop width and scale down.

### CSS Variables (Custom Properties)

CSS variables store reusable values. They are declared with `--` prefix and accessed via `var()`. Declaring on `:root` makes them globally available.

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

Variables can be redefined inside media queries for responsive adjustments.

---

## 1.6 CSS Framework: Bootstrap

Bootstrap is a free, open-source CSS framework for responsive, mobile-first front-end development. It provides a pre-built grid system, reusable components, utility classes, and responsive breakpoints.

### Getting Started

Bootstrap is included via CDN:

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
  rel="stylesheet"
/>
```

The JavaScript bundle for interactive components is included before the closing `</body>`:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

### Responsive Breakpoints

| Breakpoint  | Class Prefix | Viewport Width  | Container Width |
| :---------- | :----------- | :-------------- | :-------------- |
| Extra small | (none)       | less than 576px | 100%            |
| Small       | `sm`         | 576px or more   | 540px           |
| Medium      | `md`         | 768px or more   | 720px           |
| Large       | `lg`         | 992px or more   | 960px           |
| X-Large     | `xl`         | 1200px or more  | 1140px          |
| XX-Large    | `xxl`        | 1400px or more  | 1320px          |

### The 12-Column Grid System

Bootstrap uses a 12-column grid system. A `row` is a horizontal group of columns. Column classes specify how many of the 12 columns an element should span. Different column widths can be specified for different breakpoints.

```html
<!-- Two equal columns -->
<div class="container">
  <div class="row">
    <div class="col-6">Column 1 (6/12)</div>
    <div class="col-6">Column 2 (6/12)</div>
  </div>
</div>

<!-- Responsive: full-width on mobile, sidebar/main on medium+ -->
<div class="container">
  <div class="row">
    <div class="col-12 col-md-4 bg-primary">Sidebar</div>
    <div class="col-12 col-md-8 bg-secondary">Main Content</div>
  </div>
</div>
```

`col-12 col-md-4` means the element takes full width on small screens and 4/12 on medium and larger screens. Using `col` without a number distributes space equally among columns.
