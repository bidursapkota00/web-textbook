# Chapter 1: Introduction to Web Application Programming

## 1.1 Overview of Web Applications and Evolution of Web Architecture

### 1.1.1 The World Wide Web

The World Wide Web (WWW), commonly referred to as the Web, is an information system that enables documents and other resources to be shared over the Internet. Invented by Tim Berners-Lee in 1989, the Web operates according to a set standardised rules—most critically, the Hypertext Transfer Protocol (HTTP). Users access web resources through software applications known as web browsers, which render content described in markup languages such as HTML.

It is important to distinguish the Web from the Internet itself. The Internet is the global network of interconnected computers, whereas the Web is one of several services that run on top of the Internet (others include email, FTP, and DNS).

### 1.1.2 Web Applications

A web application is a software program that executes on a web server and is accessed by users through a web browser over a network, typically the Internet. Unlike traditional desktop applications, web applications do not require installation on the user's device; the browser serves as the universal client.

**Key characteristics of web applications include:**

- **Platform independence** — Accessible from any device equipped with a standards-compliant browser, regardless of the underlying operating system.
- **Centralised data storage** — Application data resides on the server, simplifying backup, recovery, and multi-user access.
- **Automatic updates** — Because the application logic runs on the server, updates are deployed centrally without requiring action from end users.
- **Network dependency** — A functioning network connection is generally required, although modern techniques such as service workers can provide limited offline capability.

### 1.1.3 Evolution of the Web

The Web has undergone several generational shifts since its inception, each characterised by distinct technological capabilities and user interaction models.

**Web 1.0 (1990s–Early 2000s) — The Static Web.**

The first generation of the Web consisted primarily of read-only content. Web pages were static HTML documents authored by webmasters and served unchanged to every visitor. Interactivity was minimal; the information flow was unidirectional, from server to client. Typical examples include early corporate websites and online brochures that functioned much like digital newspapers.

**Web 2.0 (Mid-2000s–2010s) — The Dynamic and Social Web.**

The second generation introduced user-generated content, rich user interfaces powered by technologies such as AJAX (Asynchronous JavaScript and XML), and two-way communication between clients and servers. Social networking platforms, collaborative editing tools, and media-sharing services defined this era. Notable examples include Facebook, YouTube, and Gmail. A significant concern that emerged during this period was the monetisation of user data by large corporations.

**Web 3.0 (2010s–Present) — The Semantic and Intelligent Web.**

The current generation aims to make web content machine-readable through semantic web technologies, where pages are structured and tagged so that automated agents can interpret their meaning. Artificial intelligence, machine learning, and personalisation algorithms are central to this generation. Emerging technologies include decentralised applications (dApps) built on blockchain platforms, and intelligent assistants such as voice-controlled search interfaces.

_Table 1.1: Summary of Web generations and their defining characteristics._

| Factor            | Web 1.0 (Read)      | Web 2.0 (Social)        | Web 3.0 (Decentralised, AI)    |
| :---------------- | :------------------ | :---------------------- | :----------------------------- |
| **Content model** | Read-only, static   | User-generated, dynamic | Machine-readable, personalised |
| **Interactivity** | Minimal             | Two-way communication   | Intelligent, adaptive          |
| **Examples**      | Corporate brochures | Social networks, wikis  | Voice assistants, dApps        |

**Modern Web Application Trends.**

Contemporary web development is characterised by several architectural and design paradigms:

- **Single Page Applications (SPAs)** load a single HTML document and dynamically update content via JavaScript, eliminating full-page reloads.
- **Progressive Web Apps (PWAs)** combine web and native application features, including offline access, push notifications, and device installation.
- **Microservices architecture** decomposes applications into small, independently deployable services.
- **Cloud-native applications** leverage cloud computing infrastructure for scalability and flexibility (e.g., Google Docs, Figma).
- **API-first design** treats the application programming interface as the primary product, enabling diverse client applications to consume the same backend services.

### 1.1.4 Evolution of Web Architecture

The architectural patterns used to build web applications have evolved alongside the Web itself. Understanding these patterns is essential for selecting appropriate designs for different application requirements.

**Monolithic Architecture.**

In a monolithic architecture, the entire application—user interface, business logic, and data access—is built and deployed as a single, unified unit. This approach is straightforward for small-scale projects: development is simple, deployment involves a single artifact, and debugging is facilitated by the co-location of all code. However, monolithic systems become difficult to scale, as the entire application must be scaled even when only one component experiences high load. A single defect can potentially crash the entire system. WordPress is a well-known example of monolithic architecture.

**Microservices Architecture.**

Microservices decompose an application into small, independent services that communicate via APIs (commonly REST or gRPC). Each service manages its own data store and can be developed using a different technology stack. This approach enables high scalability and fault tolerance—the failure of one service does not necessarily bring down the entire application. However, microservices introduce significant operational complexity in areas such as DevOps, inter-service communication, and distributed monitoring. Netflix and Amazon are prominent adopters of this architecture.

**Event-Driven Architecture (EDA).**

In an event-driven architecture, services communicate indirectly by emitting and consuming events through a message broker (e.g., Apache Kafka, RabbitMQ). For example, an "Order Placed" event emitted by an order service can be consumed by an inventory service, a notification service, and an analytics service independently. This approach provides extreme decoupling, real-time responsiveness, and high throughput, but makes tracing the flow of logic across the system more difficult.

**Serverless Architecture (Functions as a Service).** Serverless computing allows developers to write individual functions (e.g., AWS Lambda) triggered by events, while the cloud provider manages all server infrastructure. This model eliminates server management responsibilities and employs a pay-per-execution billing model. Drawbacks include cold start latency (the time required to initialise a container for the first invocation), potential vendor lock-in, and the distributed complexity inherent in decomposing logic into many discrete functions.

_Table 1.2: Comparison of web application architectural patterns._

| Architecture  | Strengths                                   | Weaknesses                                | Example         |
| :------------ | :------------------------------------------ | :---------------------------------------- | :-------------- |
| Monolithic    | Simple development, easy deployment         | Poor scalability, single point of failure | WordPress       |
| Microservices | Scalable, fault-tolerant, independent teams | Operational complexity                    | Netflix, Amazon |
| Event-Driven  | Decoupled, real-time, high throughput       | Hard to trace, complex infrastructure     | LinkedIn        |
| Serverless    | No server management, cost-efficient        | Cold starts, vendor lock-in               | AWS Lambda apps |

### 1.1.5 The Request/Response Model

All web communication is governed by the request/response model: a client sends a request to a server, which processes the request and returns a response. Understanding this model is foundational to all subsequent topics in web application programming.

**Basic (Static) Request/Response Procedure.**

When a user navigates to a URL, the following sequence occurs:

1. The user enters a URL (e.g., `http://server.com`) into the browser's address bar.
2. The browser resolves the domain name to an IP address using DNS.
3. The browser sends an HTTP request for the specified resource.
4. The request traverses the Internet and reaches the target web server.
5. The web server locates the requested resource (e.g., an HTML file) on its local storage.
6. The web server returns the resource in an HTTP response.
7. The browser renders the received document for display.

![Basic Request/Response Procedure](/images/unit-1/basic-req-res.webp)

_Figure 1.1: The basic (static) request/response cycle between a browser and a web server._

For an average web page, this process is repeated for each embedded resource—images, stylesheets, scripts, and other linked files—resulting in multiple request/response cycles.

**Dynamic Request/Response Procedure.**

Modern web applications frequently generate content dynamically using server-side scripting languages and databases. In a typical dynamic scenario using PHP and MySQL:

1. The user enters a URL into the browser.
2. The browser resolves the domain and sends an HTTP request to the server.
3. The web server receives the request and identifies the requested resource as a script file (e.g., a PHP file).
4. The server passes the script to the PHP interpreter for execution.
5. The PHP interpreter executes the script, which may contain SQL statements.
6. SQL statements are forwarded to the MySQL database engine for processing.
7. MySQL returns query results to the PHP interpreter.
8. The PHP interpreter generates the final HTML output, incorporating database results.
9. The web server returns the generated HTML to the browser.
10. The browser renders the page.

![Dynamic Request/Response Procedure](/images/unit-1/dynamic-req-res.webp)

_Figure 1.2: The dynamic request/response cycle involving server-side scripting and a database._

This dynamic model enables personalised, data-driven content delivery and is the foundation of virtually all modern web applications.

---

## 1.2 Client-Server Architecture, HTTP, HTTPS, URLs, DNS, and Web Browsers

### 1.2.1 Client-Server Architecture

**Client-server architecture** is a distributed computing model in which tasks and responsibilities are divided between two categories of participants: clients (service requesters) and servers (service providers).

**The Client (Frontend)** is responsible for the user interface and presentation layer. It sends requests to the server, receives responses, and renders content for the user. Examples include web browsers and mobile applications.

**The Server (Backend)** processes client requests, executes business logic, manages data storage and retrieval, and sends responses back to clients. Examples include web servers (Apache, Nginx) and database servers (MySQL, PostgreSQL).

#### Tiered Architectures

Client-server systems can be organised into multiple tiers, each encapsulating a distinct set of responsibilities:

**Single-Tier (Monolithic) Architecture.** The user interface, application logic, and data storage all reside within a single unit, typically running on one machine. This model is suitable for simple, small-scale applications with limited complexity.

![Monolithic Client-Server Architecture](/images/unit-1/monolithic-client-server.webp)

_Figure 1.3: Single-tier (monolithic) architecture where all components reside in one unit._

**Two-Tier Architecture.** The application is divided into two layers: the client tier (handling the user interface and interactions) and the server tier (handling application logic, data processing, and storage). Communication between the two tiers occurs directly. This model is common in traditional client-server database applications.

![Two-tier Client-Server Architecture](/images/unit-1/two-tier-client-server.webp)

_Figure 1.4: Two-tier architecture with separate client and server layers._

**Multi-Tier (N-Tier) Architecture.** The application is divided into three or more tiers, most commonly the presentation tier (client interface), the application tier (business logic), and the data tier (data storage and retrieval). Additional tiers may include caching layers, load balancers, message queues, and microservices. Multi-tier architectures offer superior scalability, flexibility, and modularity at the cost of increased design and maintenance complexity.

![Three-tier Client-Server Architecture](/images/unit-1/three-tier-client-server.webp)

_Figure 1.5: Three-tier architecture with presentation, application, and data tiers._

**Advantages of Client-Server Architecture:**

- Centralised management simplifies maintenance and strengthens security.
- The architecture scales horizontally by adding clients or servers as needed.
- Clients and servers can be developed and updated independently.
- Centralised authentication and access control enhance security.
- Data backup and recovery processes are streamlined.

**Disadvantages of Client-Server Architecture:**

- The server represents a single point of failure; if it becomes unavailable, all clients lose access.
- Network congestion can degrade performance under heavy load.
- Multi-tier systems introduce design and maintenance complexity.
- Server infrastructure involves significant cost in hardware and maintenance.

### 1.2.2 HTTP (Hypertext Transfer Protocol)

**HTTP (Hypertext Transfer Protocol)** is the foundational application-layer protocol for communication on the World Wide Web. It defines how messages are formatted and transmitted between web browsers (clients) and web servers.

**Key Features of HTTP:**

- **Stateless protocol** — Each request is independent; the server retains no memory of previous requests from the same client.
- **Request-response model** — Communication follows a strict pattern: the client sends a request, and the server returns a response.
- **Text-based** — Messages are in a human-readable text format.
- **Default port** — HTTP operates on TCP port 80.

#### HTTP Request Structure

An HTTP request consists of four components:

![HTTP Request](/images/unit-1/http-req.webp)

_Figure 1.6: Structure of an HTTP request showing the request line, headers, and body._

1. **Request Line** — Contains three elements:
   - **Method (verb):** The action to be performed (e.g., GET, POST, PUT, DELETE).
   - **Request URI:** The path to the resource being requested.
   - **HTTP version:** The protocol version (e.g., HTTP/1.1).

2. **Request Headers** — Key-value pairs providing metadata about the request, such as the client's browser type (`User-Agent`), acceptable response formats (`Accept`), cookies, and authentication credentials.

3. **Blank Line** — A blank line separates the headers from the optional body.

4. **Request Body (optional)** — Present in methods such as POST and PUT, the body contains data sent to the server (e.g., form inputs, file uploads, JSON payloads).

![HTTP Request Example](/images/unit-1/http-req2.webp)

_Figure 1.7: An example HTTP request with headers._

#### HTTP Response Structure

An HTTP response consists of four components:

1. **Status Line** — Contains:
   - **HTTP version:** The protocol version used.
   - **Status code:** A three-digit numeric code indicating the outcome (e.g., 200, 404, 500).
   - **Reason phrase:** A brief text description of the status code (e.g., "OK", "Not Found").

2. **Response Headers** — Key-value pairs providing metadata, including:
   - `Content-Type` — The MIME type of the response body (e.g., `text/html`, `application/json`).
   - `Content-Length` — The size of the response body in bytes.
   - `Server` — Information about the web server software.
   - `Date` — The date and time the response was generated.
   - `Last-Modified` — When the resource was last changed.
   - `ETag` — A unique identifier for a specific version of a resource, used for caching.
   - `Accept-Ranges` — Indicates whether the server supports partial requests (e.g., for resumable downloads).
   - `Connection` — Directs the client on connection handling (e.g., `close`, `keep-alive`).

3. **Blank Line** — Separates headers from the body.

4. **Response Body** — Contains the actual content requested by the client (e.g., HTML, JSON, an image).

![HTTP Response](/images/unit-1/http-res.webp)

_Figure 1.8: Structure of an HTTP response showing the status line, headers, and body._

![HTTP Response Example](/images/unit-1/http-res2.webp)

_Figure 1.9: An example HTTP response with headers and body content._

#### HTTP Methods

HTTP defines several methods (also called verbs) that specify the intended action on a resource:

_Table 1.3: HTTP methods and their purposes._

| Method      | Purpose            | Description                                                         |
| :---------- | :----------------- | :------------------------------------------------------------------ |
| **GET**     | Retrieve data      | Requests a representation of a resource; read-only, no side effects |
| **POST**    | Submit data        | Sends data to the server to create a new resource                   |
| **PUT**     | Update data        | Replaces an existing resource entirely with the provided data       |
| **PATCH**   | Partial update     | Modifies part of an existing resource                               |
| **DELETE**  | Remove data        | Deletes the specified resource                                      |
| **HEAD**    | Retrieve headers   | Identical to GET but returns only headers, not the body             |
| **OPTIONS** | Query capabilities | Describes the communication options available for the resource      |

The **HEAD** method is particularly useful for:

- Checking whether a cached resource is still current, using conditional headers such as `If-Modified-Since` or `If-None-Match`.
- Determining file size before initiating a download, allowing the client to confirm with the user.
- Testing link validity without transferring the resource body.

#### HTTP Status Codes

HTTP status codes are three-digit numbers returned by the server to indicate the result of processing a request. They are grouped into five classes:

**1xx — Informational Responses:**

- **100 Continue** — The server has received the request headers and the client may proceed with sending the body. The client initiates this by including an `Expect: 100-continue` header, which is useful when uploading large files to avoid transmitting a large body that the server would reject based on the headers alone.
- **101 Switching Protocols** — The server agrees to switch to the protocol requested by the client via the `Upgrade` header. The most common use is upgrading an HTTP connection to a WebSocket connection for real-time, bidirectional communication.

**2xx — Success:**

- **200 OK** — The request succeeded, and the server is returning the requested resource.
- **201 Created** — The request succeeded, and a new resource was created (typical response to POST).
- **204 No Content** — The request succeeded, but the server has no content to return (typical response to DELETE).

**3xx — Redirection:**

- **301 Moved Permanently** — The resource has been permanently moved to a new URI. Clients and search engines should update their references.
- **302 Found (Temporary Redirect)** — The resource is temporarily available at a different URI. The client should continue using the original URI for future requests. This is useful for short-lived redirections, such as directing traffic from a permanent URL to a seasonal page.
- **304 Not Modified** — The resource has not changed since the version specified by the client's conditional headers (`If-Modified-Since` or `If-None-Match`). The server returns no body, and the client should use its cached copy.

**4xx — Client Errors:**

- **400 Bad Request** — The request is malformed or contains invalid data.
- **401 Unauthorized** — The client has not provided valid authentication credentials.
- **403 Forbidden** — The client is authenticated but lacks the necessary permissions (e.g., a non-admin user attempting an admin operation).
- **404 Not Found** — The requested resource does not exist at the specified URI.
- **429 Too Many Requests** — The client has exceeded the allowed request rate (rate limiting).

**5xx — Server Errors:**

- **500 Internal Server Error** — A generic server-side error indicating that the server encountered an unexpected condition. Common causes include application crashes and incorrect file permissions.
- **502 Bad Gateway** — A server acting as a reverse proxy or gateway received an invalid response from an upstream server. This commonly occurs in multi-layer architectures where a frontend server (e.g., Nginx) proxies requests to a backend application server.
- **503 Service Unavailable** — The server is temporarily unable to handle requests due to overload or scheduled maintenance. The response often includes a `Retry-After` header indicating when the service is expected to resume (e.g., `Retry-After: 3600` for one hour).

### 1.2.3 HTTPS (HTTP Secure)

HTTPS (HTTP Secure) is the secure variant of HTTP. It employs TLS (Transport Layer Security) encryption to protect data transmitted between the client and server.

**Key features of HTTPS:**

- **Encryption** — All data exchanged between the client and server is encrypted, preventing eavesdropping by intermediaries.
- **Authentication** — The server's identity is verified through a digital certificate issued by a trusted Certificate Authority (CA), using the SSL/TLS certificate infrastructure.
- **Data integrity** — Cryptographic mechanisms ensure that data cannot be tampered with during transit without detection.
- **Default port** — HTTPS operates on TCP port 443.

**Benefits of HTTPS:**

- Protects sensitive data such as passwords, financial information, and personal details.
- Builds user trust through the browser's visual security indicators (e.g., the padlock icon).
- Provides SEO benefits, as search engines such as Google rank HTTPS-enabled sites higher.
- Is required for modern browser APIs such as geolocation, camera access, and service workers.

### 1.2.4 URLs (Uniform Resource Locators)

A URL (Uniform Resource Locator) is the address used to access a resource on the Web. Every resource accessible via HTTP or HTTPS is identified by a unique URL. Understanding the structure of URLs is essential for web development, API design, and debugging.

#### Structure of a URL

A complete URL has the following syntax:

```
https://www.example.com:443/path/to/resource.html?key1=val1&key2=val2#section
```

_Table 1.4: Components of a URL._

| Component                  | Example                  | Description                                                                                 |
| :------------------------- | :----------------------- | :------------------------------------------------------------------------------------------ |
| **Protocol (scheme)**      | `https://`               | Defines the method used to access the resource (e.g., `http`, `https`, `ftp`)               |
| **Subdomain**              | `www`                    | An optional prefix to the domain name                                                       |
| **Domain name**            | `example`                | The human-readable name of the host                                                         |
| **Top-Level Domain (TLD)** | `.com`                   | The highest level in the DNS hierarchy (e.g., `.com`, `.org`, `.np`)                        |
| **Port**                   | `:443`                   | The network port on the server; defaults to 80 for HTTP and 443 for HTTPS                   |
| **Path**                   | `/path/to/resource.html` | The hierarchical location of the resource on the server                                     |
| **Query string**           | `?key1=val1&key2=val2`   | Key-value pairs providing parameters to the server; starts with `?`, pairs separated by `&` |
| **Fragment**               | `#section`               | Points to a specific section within the document; not sent to the server                    |

The domain name is the combination of the subdomain, domain, and TLD (e.g., `www.example.com`). It serves as a human-readable address that maps to an IP address through the Domain Name System (DNS).

#### URL Encoding

Certain characters have special meaning within URLs and cannot appear literally. These characters must be percent-encoded (also called URL encoding) when used as data:

_Table 1.5: Common URL-encoded characters._

| Character | Encoded Form |
| :-------- | :----------- |
| Space     | `%20` or `+` |
| `&`       | `%26`        |
| `=`       | `%3D`        |
| `#`       | `%23`        |

### 1.2.5 DNS (Domain Name System)

The Domain Name System (DNS) is a hierarchical, distributed naming system that translates human-readable domain names (e.g., `www.example.com`) into the numerical IP addresses (e.g., `192.0.2.1`) that computers use to identify each other on the network. DNS is often described as "the phonebook of the Internet."

#### DNS Resolution Process

When a user enters a URL into a browser, the following resolution process occurs:

1. **Browser cache check** — The browser checks its local cache for a recently resolved IP address.
2. **Operating system cache check** — If not found, the OS-level DNS cache is consulted.
3. **Recursive resolver query** — The request is forwarded to a recursive DNS resolver, typically operated by the user's Internet Service Provider (ISP).
4. **Root nameserver** — The resolver queries a root nameserver, which directs it to the appropriate TLD nameserver (e.g., the `.com` nameserver).
5. **TLD nameserver** — The TLD nameserver directs the resolver to the authoritative nameserver for the specific domain.
6. **Authoritative nameserver** — The authoritative nameserver returns the IP address associated with the domain.
7. **Connection established** — The browser uses the resolved IP address to establish a connection and request the resource.

#### DNS Record Types

DNS uses various record types to store different categories of information:

_Table 1.6: Common DNS record types._

| Record Type | Purpose                                                                    | Example                         |
| :---------- | :------------------------------------------------------------------------- | :------------------------------ |
| **A**       | Maps a domain to an IPv4 address                                           | `example.com → 192.0.2.1`       |
| **AAAA**    | Maps a domain to an IPv6 address                                           | `example.com → 2001:0db8::1`    |
| **CNAME**   | Creates an alias pointing to another domain                                | `www.example.com → example.com` |
| **MX**      | Specifies the mail server responsible for receiving email for the domain   | Mail server for email routing   |
| **TXT**     | Stores text-based data for verification, email security, and configuration | SPF, DKIM, domain verification  |
| **NS**      | Identifies the authoritative nameservers for the domain                    | Nameserver delegation           |

**SPF (Sender Policy Framework)** records specify which mail servers and IP addresses are authorised to send email on behalf of a domain. This mechanism prevents attackers from spoofing the domain in phishing emails.

**DKIM (DomainKeys Identified Mail)** records publish public keys used to verify digital signatures attached to outgoing emails. The receiving mail server uses the public key to verify that the message was genuinely sent by the authorised mail service and has not been tampered with in transit.

**Domain Verification** records are TXT records used to prove domain ownership to third-party services such as Google Analytics, Google Search Console, Facebook, and email providers.

#### DNS Hierarchy

The DNS namespace is organised as a hierarchical tree:

```
Root (.)
  └── Top-Level Domain (.com, .org, .net, .np)
      └── Second-Level Domain (example.com)
          └── Subdomain (www.example.com)
```

Country-code TLDs (ccTLDs) such as `.np` (Nepal), `.uk` (United Kingdom), and `.jp` (Japan) are managed by national domain registries. Compound ccTLDs such as `.com.np` are also positioned at the TLD level in the DNS hierarchy.

#### DNS Caching

DNS responses are cached at multiple levels to improve performance and reduce query volume:

- **Browser cache** — The browser stores recent DNS lookups for short-term reuse.
- **Operating system cache** — The OS maintains a system-level DNS cache.
- **ISP resolver cache** — The ISP's recursive resolver caches responses for all its users.
- **TTL (Time to Live)** — Each DNS record includes a TTL value that specifies how long the record should be cached before a fresh query is required.

### 1.2.6 Search Engines

A search engine is a software system that discovers, indexes, and retrieves web content in response to user queries. Search engines are the primary mechanism through which users navigate the vast content of the Web.

**The operation of a search engine involves three stages:**

1. **Crawling** — Automated programs called bots (also known as spiders or crawlers) systematically browse the Web by following hyperlinks from one page to another, discovering new and updated content.

2. **Indexing** — Discovered pages are analysed, categorised by keywords, freshness, and relevance, and stored in a massive searchable database called the index.

3. **Ranking** — When a user submits a search query, the engine retrieves matching results from the index and ranks them using algorithms that consider relevance, authority, user engagement signals, and many other factors. The discipline of optimising web content for higher search engine rankings is known as Search Engine Optimisation (SEO).

Major search engines include Google (dominant global market share), Bing (Microsoft), DuckDuckGo (privacy-focused), Baidu (China), and Yandex (Russia).

### 1.2.7 Web Browsers

A web browser is a software application that retrieves, presents, and enables navigation of information resources on the Web. Browsers interpret HTML, CSS, and JavaScript to render web pages visually for the user.

Popular web browsers include Google Chrome, Mozilla Firefox, Apple Safari, Microsoft Edge, Opera, and Brave.

#### Browser Architecture

A modern web browser comprises several key components:

**1. User Interface.** The visual elements the user interacts with directly, including the address bar, navigation buttons (back, forward, reload), bookmarks, and the tab interface.

**2. Browser Engine.** Acts as a bridge between the user interface and the rendering engine. It translates user actions (e.g., entering a URL, clicking "Back") into commands for the rendering engine.

**3. Rendering Engine.** Responsible for parsing HTML and CSS and displaying the resulting visual output. Different browsers use different rendering engines: Blink (Chrome, Edge, Opera), Gecko (Firefox), and WebKit (Safari).

**4. Networking Component.** Handles all network communication, including HTTP/HTTPS requests, cookie management, and response caching.

**5. JavaScript Engine.** Parses and executes JavaScript code embedded in or linked from web pages. Major JavaScript engines include V8 (Chrome) and SpiderMonkey (Firefox).

**6. Data Storage.** Manages client-side data persistence mechanisms, including cookies, LocalStorage, SessionStorage, IndexedDB, and the Cache API.

#### Browser Rendering Pipeline

When a browser receives a web page, it processes the content through a multi-stage rendering pipeline:

1. **HTML Parsing → DOM Construction.** The browser parses the HTML source code and constructs the Document Object Model (DOM), a tree-structured representation of the document's content and hierarchy.

2. **CSS Parsing → CSSOM Construction.** Simultaneously, the browser parses all CSS rules and constructs the CSS Object Model (CSSOM), which defines the visual styles for each element.

3. **Render Tree Construction.** The DOM and CSSOM are combined into a Render Tree, which contains only the elements that are actually visible on screen (excluding elements with `display: none`, for instance).

4. **Layout (Reflow).** The browser calculates the exact position and dimensions of each element in the render tree based on the viewport size, CSS box model properties, and layout algorithms.

5. **Painting.** The browser converts each element in the render tree into actual pixels on the screen.

6. **Compositing.** For pages with complex visual effects (overlapping elements, transparency, 3D transforms), the browser composites multiple painted layers together to produce the final displayed image.

#### Browser Features

**Developer Tools.** Modern browsers include built-in developer tools that allow inspection of HTML/CSS, JavaScript debugging, network activity monitoring, and performance analysis. These tools are indispensable for web development and debugging.

**Security Features.** Browsers implement multiple security mechanisms, including the same-origin policy (which restricts scripts from one origin from accessing resources from another), HTTPS enforcement, pop-up blockers, and phishing/malware protection.

**Modern Web APIs.** Contemporary browsers support a rich set of APIs including:

- **Progressive Web App (PWA)** support for installable, offline-capable web applications.
- **WebRTC** for real-time peer-to-peer audio, video, and data communication.
- **WebAssembly (Wasm)** for executing high-performance compiled code (e.g., from C++ or Rust) in the browser, enabling demanding applications such as games and video editors.
- **Geolocation API** for accessing the user's geographical position.
- **Notifications API** for sending push notifications.

---

## 1.3 HTML: Structure, Syntax, and Elements

### 1.3.1 Introduction to HTML

HTML (HyperText Markup Language) is the standard markup language used to define the structure and content of web pages. It uses a system of elements (defined by tags) and attributes to describe how text, images, links, forms, and other content should be organised within a document. HTML is not a programming language—it does not contain logic, loops, or conditional statements—but rather a declarative language that tells the browser _what_ content exists and _how_ it is structured.

The current version, HTML5, introduced semantic elements, multimedia support, and numerous APIs that significantly expanded the capabilities of web pages.

### 1.3.2 HTML Document Structure

Every valid HTML document follows a standard structure:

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

_Listing 1.1: Basic HTML document structure._

The components of this structure are as follows:

- **`<!DOCTYPE html>`** — The document type declaration, which tells the browser that this is an HTML5 document.
- **`<html lang="en">`** — The root element of the document. The `lang` attribute specifies the language of the content (English, in this case), which assists screen readers and search engines.
- **`<head>`** — Contains metadata about the document that is not directly displayed on the page, including:
  - **`<meta charset="UTF-8">`** — Specifies the character encoding, ensuring correct display of special characters and international text.
  - **`<meta name="viewport" ...>`** — Configures responsive design settings, instructing the browser to set the viewport width to the device width and the initial zoom level to 1.0.
  - **`<title>`** — Defines the page title, displayed in the browser tab and used by search engines.
  - **`<link>`** — Links to external resources such as favicons and stylesheets.
  - **`<style>`** — Contains embedded CSS rules.
- **`<body>`** — Contains all content visible to the user.

### 1.3.3 Tags and Attributes

HTML uses tags to define elements. Most elements consist of an opening tag (e.g., `<p>`), content, and a closing tag (e.g., `</p>`). Some elements are self-closing (also called void elements) and do not have content or a closing tag (e.g., `<br />`, `<hr />`, `<img />`, `<input />`).

Attributes provide additional information about elements and are specified within the opening tag using the syntax `attribute="value"`. For example:

```html
<input type="number" placeholder="Enter your age" />
```

_Listing 1.2: An input element with `type` and `placeholder` attributes._

In this example, `type="number"` restricts the input to numeric values, and `placeholder="Enter your age"` displays hint text within the input field.

**Commonly used basic elements:**

_Table 1.7: Basic HTML elements._

| Element          | Description                                                  |
| :--------------- | :----------------------------------------------------------- |
| `<p>`            | Defines a paragraph of text                                  |
| `<h1>` to `<h6>` | Defines headings, from largest (`<h1>`) to smallest (`<h6>`) |
| `<br />`         | Inserts a line break (self-closing)                          |
| `<hr />`         | Inserts a horizontal rule / thematic break (self-closing)    |

### 1.3.4 Text Formatting Tags

HTML provides a variety of tags for formatting text. These are broadly divided into semantic tags and visual tags.

Semantic formatting tags convey meaning in addition to visual styling:

- **`<strong>`** — Indicates text of strong importance; rendered as bold by default. Screen readers may emphasise this text.
- **`<em>`** — Indicates emphasis; rendered as italic by default. Screen readers may alter their intonation for this text.

Visual formatting tags affect appearance only, without conveying additional meaning:

- **`<b>`** — Renders text in bold.
- **`<i>`** — Renders text in italic.

Other formatting tags:

- **`<mark>`** — Highlights text with a background colour, indicating relevance or importance.
- **`<del>`** — Displays text with a strikethrough, indicating content that has been deleted or is no longer valid.
- **`<ins>`** — Displays text with an underline, indicating content that has been inserted.

```html
<strong>This text carries strong importance</strong>
<em>This text is emphasised</em>
<mark>This text is highlighted</mark>
<del>This text has been deleted</del>
<ins>This text has been inserted</ins>
```

_Listing 1.3: Semantic and visual formatting tags._

> Prefer semantic tags (`<strong>`, `<em>`) over purely visual tags (`<b>`, `<i>`) for better accessibility and SEO. Semantic tags enable assistive technologies such as screen readers to convey the author's intent to visually impaired users.

### 1.3.5 Comments

HTML comments allow developers to insert notes within the source code that are not rendered by the browser. Comments are useful for documentation, reminders, and temporarily disabling sections of code during development.

```html
<!-- This is a comment; it will not be displayed on the page -->
<!-- TODO: Add login form -->
<p>This paragraph is visible to users</p>
```

_Listing 1.4: HTML comments._

The comment syntax is `<!-- comment text -->`. Comments are visible in the browser's "View Source" feature but do not appear in the rendered output.

### 1.3.6 Hyperlinks

The anchor element (`<a>`) creates hyperlinks that enable navigation between web pages, websites, and sections within a page. Hyperlinks are a defining feature of the Web.

External Links point to resources on other websites:

```html
<a href="https://www.youtube.com">Visit YouTube</a>
```

Internal Links point to other pages within the same website:

```html
<a href="about_us.html">About Us</a>
```

**Link Attributes:**

- **`href`** — Specifies the URL of the link's destination. This is the only required attribute.
- **`target`** — Controls where the linked resource is displayed:
  - `_self` (default) — Opens in the same tab.
  - `_blank` — Opens in a new tab or window.

#### Bookmark Links

Bookmark links (also called fragment links) allow navigation to specific sections within the same page. The link's `href` attribute references an element's `id` attribute, prefixed with `#`:

```html
<!-- Navigation link -->
<a href="#introduction">Jump to Introduction</a>

<!-- Target section (further down the page) -->
<h2 id="introduction">Introduction</h2>
<p>This section will be scrolled into view when the link is clicked.</p>
```

_Listing 1.5: Bookmark link and its target element._

Bookmark links are particularly useful for navigating long documents and creating in-page tables of contents.

#### Email Links

The `mailto:` scheme creates links that open the user's default email client:

```html
<a href="mailto:info@example.com">Send Email</a>
```

### 1.3.7 Semantic HTML Elements

Semantic elements are HTML5 elements that describe the _purpose_ and _meaning_ of their content, as opposed to generic container elements like `<div>` and `<span>` that carry no inherent meaning.

Using semantic elements improves:

- **Accessibility** — Screen readers and assistive technologies can understand the page structure.
- **SEO** — Search engines can better understand and index the content.
- **Maintainability** — Developers can understand the page layout by reading the markup.

The primary semantic layout elements are:

_Table 1.8: HTML5 semantic layout elements._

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

_Listing 1.6: Page structure using semantic HTML5 elements._

### Semantic Web

The Semantic Web is an extension of the World Wide Web envisioned by its inventor, Tim Berners-Lee. While the traditional web is a "Web of Documents" designed to be read by humans (using HTML to format text and images), the Semantic Web is a "Web of Data" designed to be read and understood by machines. Information is structured so that computers can understand _what_ the data means, not just _where_ it is.

"Semantics" refers to meaning. Therefore, the Semantic Web provides a framework that allows data to be shared and reused across applications, enterprises, and community boundaries by giving it explicit, machine-readable meaning. Instead of just linking documents together, it links data points, concepts, and relationships.

Machines can understand context and intent, so search engines do not just match results by keywords but also by meaning.
Data in different systems can communicate with each other, enabling interoperability.
Machines can reason and draw conclusions.

### Example

Imagine you want to plan a trip: you need to attend a conference in Tokyo, book a hotel near the venue, and find a vegetarian restaurant nearby for dinner.

- **On the Traditional Web:** You have to manually search for the conference dates, look at a map to find nearby hotels, check multiple booking sites for availability, and perform a separate search for vegetarian restaurants in that specific neighborhood. You are the one connecting all the dots.

- **On the Semantic Web:** Because the data is structured with meaning, an automated software agent could do this for you instantly. The web page for the conference is not just text; it contains metadata explicitly stating `[Event: Conference]`, `[Location: Tokyo Big Sight]`, `[Dates: Oct 12–14]`. The agent can seamlessly read this data, cross-reference it with your personal calendar, query a hotel database for `[Rooms available near: Tokyo Big Sight]`, and query a restaurant database for `[Cuisine: Vegetarian] + [Distance < 1 km from: Hotel]`.

### Core Components: RDF and OWL

To make this web of data work, we need standardized ways to describe information and the rules that govern it. This is where RDF and OWL come in.

#### 1. RDF (Resource Description Framework)

RDF is the foundational data model of the Semantic Web. It breaks down knowledge into simple, three-part statements called **triples**, which create a graph structure—a network of connected nodes.

A triple always consists of:

1. **Subject:** The thing you are talking about
2. **Predicate:** The relationship or property
3. **Object:** The value or the other thing it relates to

**Example:** "The Matrix was directed by the Wachowskis." RDF represents this as:

- _Subject:_ `<The Matrix>`
- _Predicate:_ `<directed_by>`
- _Object:_ `<The Wachowskis>`

Crucially, in the Semantic Web, these are not just words; they are URIs (Uniform Resource Identifiers)—essentially web addresses. This means `<The Matrix>` points to a specific, universally agreed-upon definition of the 1999 sci-fi movie, ensuring that a machine does not confuse it with a mathematical matrix or the Toyota Matrix.

#### 2. OWL (Web Ontology Language)

While RDF provides a way to make statements, OWL provides a way to create complex vocabularies (called _ontologies_) and apply logic to those statements. It is built on top of RDF and adds reasoning capabilities.

OWL allows you to define classes, properties, and strict rules about how data relates to each other.

**Examples of OWL logic:**

- **Equivalence:** You can state that the database column `Zip_Code` in System A means exactly the same thing as `PostalCode` in System B.

- **Hierarchy:** You can state that a `Dog` is a subclass of `Mammal`. If RDF states that `[Fido] [is a] [Dog]`, an OWL reasoner will automatically deduce that `[Fido] [is a] [Mammal]`, even if no one explicitly stated it.

- **Characteristics:** You can state that the predicate `<is_married_to>` is _symmetric_. If a machine reads `[John] [is_married_to] [Jane]`, OWL logic implies that `[Jane] [is_married_to] [John]` must also be true.

In short, RDF provides the structure to describe data, and OWL provides the vocabulary and logic to understand and reason with it.

### 1.3.8 Lists

HTML supports two primary list types and a third specialised type:

**Unordered Lists (`<ul>`)** present items with bullet markers. The `type` attribute (deprecated in HTML5 in favour of CSS) can specify the marker style:

| `type` Value | Marker Style            |
| :----------- | :---------------------- |
| `disc`       | Filled circle (default) |
| `square`     | Filled square           |
| `circle`     | Hollow circle           |

**Ordered Lists (`<ol>`)** present items with sequential markers. The `type` attribute controls the numbering scheme:

| `type` Value | Numbering Style                       |
| :----------- | :------------------------------------ |
| `1`          | Arabic numerals (1, 2, 3) — default   |
| `A`          | Uppercase letters (A, B, C)           |
| `a`          | Lowercase letters (a, b, c)           |
| `I`          | Uppercase Roman numerals (I, II, III) |
| `i`          | Lowercase Roman numerals (i, ii, iii) |

**List Items (`<li>`)** define individual entries within either list type.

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

_Listing 1.7: Unordered and ordered lists with type attributes._

Lists are commonly used within `<nav>` elements to construct site navigation menus:

```html
<nav>
  <ul>
    <li><a href="/">Home</a></li>
    <li><a href="/about">About</a></li>
    <li><a href="/contact">Contact</a></li>
  </ul>
</nav>
```

_Listing 1.8: Navigation menu implemented with an unordered list._

### 1.3.9 Forms and Input Elements

HTML forms collect user input and submit it to a server for processing. The `<form>` element serves as the container, and various `<input>` types provide different input mechanisms.

#### The Form Element

```html
<form action="/submit" method="post">
  <!-- form controls go here -->
</form>
```

- **`action`** — Specifies the URL to which form data is submitted.
- **`method`** — Specifies the HTTP method: `get` (appends data to URL) or `post` (sends data in the request body).

#### Input Types

HTML5 provides a comprehensive set of input types:

_Table 1.9: HTML input types and their key attributes._

| Input Type | Description                      | Key Attributes                |
| :--------- | :------------------------------- | :---------------------------- |
| `text`     | Single-line text input           | `maxlength`, `placeholder`    |
| `number`   | Numeric input with spinner       | `min`, `max`, `step`          |
| `password` | Text input that masks characters | `minlength`, `maxlength`      |
| `email`    | Validates email format           | `placeholder`                 |
| `checkbox` | Boolean toggle                   | `checked`                     |
| `radio`    | Single selection from a group    | `name` (groups buttons), `id` |
| `date`     | Date picker                      | `min`, `max`                  |
| `time`     | Time picker                      | —                             |
| `color`    | Colour picker                    | —                             |
| `file`     | File upload                      | `accept`, `multiple`          |
| `search`   | Search input                     | `placeholder`                 |
| `submit`   | Submits the form                 | `value`                       |
| `reset`    | Resets all form fields           | `value`                       |

**Additional form elements:**

- **`<label>`** — Associates descriptive text with a form control. The `for` attribute should match the `id` of the associated input.
- **`<select>`** — Creates a dropdown menu; contains `<option>` elements.
- **`<textarea>`** — Creates a multi-line text input; `rows` and `cols` attributes specify dimensions.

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

_Listing 1.9: A student information form demonstrating various input types._

> **Note:** The `required` attribute enforces client-side validation, preventing form submission if the field is empty. The `name` attribute on radio buttons groups them so that only one option within the group can be selected.

### 1.3.10 Tables

HTML tables organise data into rows and columns. Tables should be used for tabular data (not for page layout, which should be handled with CSS).

#### Table Structure

A well-structured HTML table uses the following elements:

_Table 1.10: HTML table elements._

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

_Listing 1.10: A well-structured HTML table with caption, thead, tbody, and tfoot._

#### Cell Spanning: `colspan` and `rowspan`

The `colspan` and `rowspan` attributes allow a single cell to span multiple columns or rows, respectively.

**`colspan`** makes a cell extend horizontally across multiple columns:

```html
<th colspan="4">Weekly Schedule</th>
```

This cell spans four columns, covering the full width of a four-column table.

**`rowspan`** makes a cell extend vertically across multiple rows:

```html
<td rowspan="2"><b>Team Meeting</b></td>
```

This cell spans two rows. Importantly, subsequent rows should omit the cell in the column that is already occupied by the spanning cell.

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
      <!-- Title Row -->
      <tr>
        <th colspan="4">Weekly Schedule</th>
      </tr>

      <!-- Header Row -->
      <tr>
        <th>Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
      </tr>

      <!-- 9 AM Row -->
      <tr>
        <td>9:00 AM</td>
        <td rowspan="2"><b>Team Meeting</b></td>
        <td>Development</td>
        <td>Development</td>
      </tr>

      <!-- 10 AM Row -->
      <tr>
        <td>10:00 AM</td>
        <td>Code Review</td>
        <td rowspan="2"><b>Workshop</b></td>
      </tr>

      <!-- 11 AM Row -->
      <tr>
        <td>11:00 AM</td>
        <td colspan="2"><b>Lunch Break</b></td>
      </tr>
    </table>
  </body>
</html>
```

_Listing 1.11: Table with colspan and rowspan attributes._

The rendered output of Listing 1.11 is shown in Figure 1.10.

![Table with rowspan and colspan](/images/unit-1/table-with-rowspan-colspan.webp)

_Figure 1.10: Rendered output of the weekly schedule table using colspan and rowspan._

Lists can be embedded within table cells to present structured data:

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

_Listing 1.12: Lists embedded within table cells._

The rendered output of Listing 1.12 is shown in Figure 1.11.

![Table with list](/images/unit-1/table-with-list.webp)

_Figure 1.11: Rendered output of a table with embedded ordered and unordered lists._

### 1.3.11 Inline Frames (iframe)

The `<iframe>` element embeds another HTML document within the current document. It creates an inline browsing context, allowing content from an external source to be displayed within the page.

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

_Listing 1.13: Basic iframe embedding an external website._

**Key attributes:**

- **`src`** — The URL of the document to embed.
- **`title`** — A description of the embedded content (important for accessibility).
- **`width` / `height`** — The dimensions of the iframe in pixels.

The text between the opening and closing `<iframe>` tags serves as fallback content, displayed only by browsers that do not support the element.

> **Security Note:** Embedding third-party content via iframes introduces potential security risks, including clickjacking. Many websites use the `X-Frame-Options` HTTP header or the `frame-ancestors` Content Security Policy directive to prevent their content from being embedded in iframes on other sites.

### 1.3.12 Multimedia Elements

HTML5 introduced native elements for embedding multimedia content without requiring third-party plugins.

#### Images

The `<img>` element displays an image. It is a self-closing element with no content.

```html
<img
  src="images/building.webp"
  height="300"
  alt="An image of the Brandenburg Gate in Berlin"
/>
```

_Listing 1.14: Image element with src, height, and alt attributes._

**Key attributes:**

- **`src`** — The path or URL to the image file.
- **`alt`** — Alternative text describing the image. Essential for accessibility (screen readers) and displayed when the image cannot be loaded. Also used by search engines for indexing.
- **`height` / `width`** — Dimensions of the image. Specifying one allows the browser to calculate the other proportionally.

#### Audio

The `<audio>` element embeds sound content:

```html
<audio controls autoplay loop>
  <source src="audio.mp3" type="audio/mpeg" />
  Your browser does not support the audio element.
</audio>
```

_Listing 1.15: Audio element with controls, autoplay, and loop attributes._

**Key attributes:**

- **`controls`** — Displays playback controls (play, pause, volume).
- **`autoplay`** — Begins playback automatically when the page loads (may be blocked by browser policies).
- **`loop`** — Restarts playback from the beginning when it reaches the end.

The `<source>` element specifies the audio file and its MIME type. Common MIME types include `audio/mpeg` (.mp3), `audio/ogg` (.ogg), and `audio/wav` (.wav). Multiple `<source>` elements can be provided for browser compatibility.

#### Video

The `<video>` element embeds video content:

```html
<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4" />
  <source src="movie.ogg" type="video/ogg" />
  Your browser does not support the video tag.
</video>
```

_Listing 1.16: Video element with multiple source formats for cross-browser compatibility._

Multiple `<source>` elements allow the browser to select the first format it supports.

**Embedding External Videos.**

Videos from platforms such as YouTube are typically embedded using `<iframe>` rather than the `<video>` element:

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

_Listing 1.17: Embedding a YouTube video using an iframe._

Query parameters can be appended to the YouTube embed URL to control playback behaviour: `?autoplay=1&mute=1&controls=0&start=6&loop=1`.

### 1.3.13 Tooltips

The `title` attribute, available on virtually all HTML elements, provides a tooltip - a small pop-up text box that appears when the user hovers the mouse pointer over the element.

```html
<p title="This is a tooltip">Hover over this text to see a tooltip.</p>

<img
  src="image.jpg"
  alt="Description"
  title="Additional information on hover"
/>

<a href="https://example.com" title="Click to visit Example.com"
  >Link with tooltip</a
>
```

_Listing 1.18: Tooltips using the title attribute on various elements._

Tooltips provide supplementary information and can improve accessibility by offering additional context for screen readers.

### 1.3.14 Metadata

**Metadata** is data about data. In HTML, metadata resides within the `<head>` element and provides information _about_ the document to browsers, search engines, and other web services. Metadata is not displayed on the page.

The `<meta>` element defines metadata using `name` and `content` attribute pairs:

```html
<head>
  <meta charset="UTF-8" />
  <meta name="description" content="An introduction to web programming" />
  <meta name="keywords" content="HTML, CSS, web development" />
  <meta name="author" content="Author Name" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
</head>
```

_Listing 1.19: Common metadata elements in the document head._

**Key metadata attributes:**

_Table 1.11: Common HTML metadata elements and their purposes._

| Attribute            | Purpose                                                                                 |
| :------------------- | :-------------------------------------------------------------------------------------- |
| `charset`            | Specifies the character encoding (typically `UTF-8`)                                    |
| `name="description"` | Provides a summary of the page for search engine result snippets                        |
| `name="keywords"`    | Lists keywords for search engine indexing (largely deprecated by modern search engines) |
| `name="author"`      | Identifies the document's author                                                        |
| `name="viewport"`    | Controls the viewport behaviour on mobile devices; essential for responsive design      |

The viewport meta tag is particularly important for responsive web design. Without it, mobile browsers render pages at a virtual desktop width and then scale down to fit the screen, resulting in text that is too small to read without zooming.

---

## 1.4 CSS (Cascading Style Sheets)

CSS (Cascading Style Sheets) is a style sheet language used to describe the presentation of a document written in a markup language such as HTML. It separates a document's visual presentation from its structural content, enabling developers to control typography, colour, spacing, layout, and responsiveness from a single location. Together with HTML and JavaScript, CSS is one of the three core technologies of the World Wide Web.

### 1.4.1 Adding CSS to HTML

CSS can be applied to an HTML document in three ways:

- **Inline CSS** — Applied directly to an element via the `style` attribute (e.g., `<h2 style="color: blue;">`). Inline styles have the highest specificity.
- **Internal CSS** — Written inside a `<style>` element in the document's `<head>`. Affects only the current document.
- **External CSS** — Written in a separate `.css` file and linked via `<link rel="stylesheet" href="style.css">`. This is the preferred method for maintainability and reuse.

**Specificity priority:** Inline CSS overrides internal and external CSS. When internal and external stylesheets conflict, the one declared last in the document takes precedence.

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

_Listing 1.20: Internal CSS (green text) is overridden by inline CSS (blue text) on the second heading._

### 1.4.2 Selectors

CSS selectors target HTML elements for styling. The principal selector types are:

_Table 1.12: CSS selector types._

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

_Listing 1.21: Selector examples. The ID selector overrides the class selector, which in turn overrides the element selector._

### 1.4.3 Colours

CSS supports multiple colour notations:

- **Named colours:** Predefined keywords (e.g., `red`, `blue`, `yellow`).
- **Hexadecimal:** Six-digit hex codes (e.g., `#ff5733`), or three-digit shorthand (e.g., `#f00`).
- **RGB:** Functional notation specifying red, green, and blue channels (e.g., `rgb(255, 87, 51)`).
- **HSL:** Hue, saturation, and lightness (e.g., `hsl(9, 100%, 60%)`).
- **RGBA / HSLA:** RGB or HSL with an alpha (transparency) channel (e.g., `rgba(200, 0, 0, 0.7)`).

When multiple declarations for the same property appear in a rule, the last declaration takes precedence.

### 1.4.4 The Box Model

Every HTML element is rendered as a rectangular box. The CSS box model defines the structure of this box as four concentric layers:

1. **Content** — The innermost area containing text, images, or child elements. Sized by `width` and `height`.
2. **Padding** — Space between the content and the border. The background colour extends through the padding area.
3. **Border** — A line surrounding the padding. Configurable in width, style (solid, dashed, dotted, double), and colour, independently for each side.
4. **Margin** — Space outside the border that separates the element from neighbouring elements. Margins are transparent.

![Box Model](/images/unit-1/box_model.webp)

_Figure 1.12: The CSS box model showing content, padding, border, and margin layers._

**Height and width** can be specified in absolute units (pixels) or relative units (percentages, `em`, `rem`, `vw`, `vh`). When using percentages, the value is relative to the parent element's corresponding dimension. Percentage heights require the parent to have a defined height.

**Margin shorthand** accepts one to four values: one value applies to all sides; two values set vertical (top/bottom) and horizontal (left/right); four values set top, right, bottom, and left (clockwise). Adjacent vertical margins _collapse_—the larger margin is used rather than both being added.

**Padding shorthand** follows the same pattern. Unlike margin, padding cannot have negative values and does not collapse.

**Box sizing** controls how `width` and `height` are calculated:

- `content-box` (default): `width` and `height` apply only to the content. Total element width = width + padding-left + padding-right + border-left + border-right.
- `border-box`: `width` and `height` include content, padding, and border. This makes sizing more predictable and is the standard practice: `* { box-sizing: border-box; }`.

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

_Listing 1.22: Comparison of `content-box` and `border-box` sizing. With `border-box`, the declared width is the final rendered width._

### 1.4.5 Display and Element Types

HTML elements fall into three display categories:

_Table 1.13: Display types._

| Type         | Behaviour                                                             | Width/Height | Examples                              |
| :----------- | :-------------------------------------------------------------------- | :----------- | :------------------------------------ |
| Block        | Occupies full available width; starts on a new line                   | Accepted     | `<div>`, `<p>`, `<h1>`–`<h6>`, `<li>` |
| Inline       | Occupies only as much width as its content; does not start a new line | Ignored      | `<a>`, `<span>`, `<strong>`, `<em>`   |
| Inline-block | Flows inline but accepts width and height                             | Accepted     | `<button>`, `<input>`, `<img>`        |

The `display` property overrides an element's default type: `display: block`, `display: inline`, `display: inline-block`, or `display: none` (removes the element from the layout entirely).

### 1.4.6 Text and Font Properties

**Text properties** control alignment and decoration:

- `text-align`: Positions text within its container — `left`, `center`, `right`, or `justify`.
- `text-decoration`: Adds visual effects — `underline`, `overline`, `line-through`, or `none` (commonly used to remove the default underline from links).
- `text-transform`: Changes capitalisation — `uppercase`, `lowercase`, or `capitalize`.

**Font properties** control typeface appearance:

- `font-family`: Specifies a prioritised list of fonts. The browser uses the first available font. A generic family (e.g., `sans-serif`, `serif`, `monospace`) should always be the final fallback.
- `font-size`: Sets type size. The `rem` unit (relative to the root element's font size) is preferred for responsive design. Setting `html { font-size: 62.5%; }` makes `1rem` equal to `10px`, simplifying calculation.
- `font-weight`: Controls thickness — keyword values (`lighter`, `normal`, `bold`) or numeric values (100–900).
- `line-height`: Sets the spacing between lines. A unitless ratio (e.g., `1.5`) scales proportionally with font size.

**Google Fonts** provide a large library of free web fonts that can be included via a `<link>` element:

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

_Listing 1.23: Loading and applying a Google Font with fallback families._

### 1.4.7 Borders and Border Radius

Border properties (`border-width`, `border-style`, `border-color`) can be set independently for each side. The shorthand `border: 10px solid black` sets all three values at once.

`border-radius` creates rounded corners. A single value rounds all corners equally; four values set top-left, top-right, bottom-right, and bottom-left independently. Setting `border-radius: 50%` on a square element creates a circle.

### 1.4.8 Backgrounds

**Background properties:**

- `background-color`: Sets a solid background colour.
- `background-image: url("image.webp")`: Sets a background image.
- `background-repeat`: Controls repetition — `repeat`, `no-repeat`, `repeat-x`, `repeat-y`.
- `background-size`: `cover` scales the image to cover the entire container; `contain` scales to fit within the container without cropping.
- `background-attachment`: `fixed` keeps the image stationary during scrolling, creating a parallax effect; `scroll` (default) scrolls with the content.

**RGBA versus opacity**

The `rgba()` colour function applies transparency only to the specific property it is assigned to (e.g., background colour), leaving text and child elements opaque. The `opacity` property applies transparency to the entire element and all of its children (e.g., `opacity: 0.3` makes the element and its text 30% opaque).

**Gradients** create smooth transitions between colours:

- `linear-gradient(direction, colour-stops)`: Produces a linear colour transition. Direction can be a keyword (`to right`, `to top`) or an angle (`45deg`). Colour stops specify where each colour begins (e.g., `red 33%`).
- `radial-gradient(shape, colour-stops)`: Produces a radial colour transition from centre outward.

### 1.4.9 Shadows

`box-shadow` adds depth to elements. Syntax: `box-shadow: h-offset v-offset blur spread colour [inset]`.

- **h-offset / v-offset:** Horizontal and vertical displacement of the shadow.
- **blur:** Blur radius; higher values produce softer shadows.
- **spread:** Expands or contracts the shadow.
- **inset:** Places the shadow inside the element.

Multiple shadows can be comma-separated:

```css
div {
  box-shadow:
    5px 5px 5px 0px lightseagreen inset,
    5px 5px 3px lightblue;
}
```

_Listing 1.24: Dual box-shadow — an inset shadow for inner depth and an outer shadow for elevation._

### 1.4.10 Combinators

Combinators define relationships between selectors:

_Table 1.14: CSS combinators._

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

_Listing 1.25: Adjacent sibling (`+`) versus general sibling (`~`) combinators._

### 1.4.11 Attribute Selectors

Attribute selectors target elements based on their attributes:

- `[attr]` — Has the attribute.
- `[attr="value"]` — Exact value match.
- `[attr^="value"]` — Starts with value.
- `[attr$="value"]` — Ends with value.
- `[attr*="value"]` — Contains value.

These are particularly useful for styling form inputs by type:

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

_Listing 1.26: Attribute selectors styling form inputs differently by type._

### 1.4.12 Pseudo-Classes

Pseudo-classes target elements in specific states or positions. They are appended to a selector with a single colon (`:`).

_Table 1.15: Common pseudo-classes._

| Pseudo-class                   | Description                                                            |
| :----------------------------- | :--------------------------------------------------------------------- |
| `:hover`                       | Mouse pointer is over the element                                      |
| `:active`                      | Element is being activated (clicked)                                   |
| `:focus`                       | Element has input focus                                                |
| `:visited`                     | Link has been visited                                                  |
| `:first-child` / `:last-child` | First or last child of its parent                                      |
| `:nth-child(n)`                | The _n_-th child (supports formulas like `2n` for even, `odd` for odd) |
| `:valid` / `:invalid`          | Form input passes or fails validation                                  |
| `:checked`                     | Checkbox or radio button is selected                                   |

Pseudo-classes can be chained: `input:focus:invalid` styles an input that has focus and is currently invalid.

### 1.4.13 Pseudo-Elements

Pseudo-elements target specific parts of an element or insert generated content. They use double colons (`::`) in modern CSS.

- `::before` / `::after` — Insert generated content before or after an element's content. Both require the `content` property.
- `::first-line` — Styles the first line of text in a block element.
- `::first-letter` — Styles the first letter (useful for drop-cap effects).
- `::selection` — Styles text selected by the user.
- `::placeholder` — Styles placeholder text in input fields.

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

_Listing 1.27: Using `::before` and `::after` to add decorative quotation marks, and combining a pseudo-element with a pseudo-class to create an animated underline on hover._

### 1.4.14 Transitions

CSS transitions create smooth animations between property changes, triggered by state changes such as `:hover`.

**Transition properties:**

- `transition-property`: The CSS property to animate (or `all`).
- `transition-duration`: Duration of the animation (e.g., `800ms`, `0.3s`).
- `transition-timing-function`: The acceleration curve — `ease` (slow–fast–slow), `linear` (constant speed), `ease-in-out` (slow start and end), or `cubic-bezier()` for custom curves.
- `transition-delay`: Delay before the transition starts.

These can be combined in the shorthand: `transition: all 800ms ease-in-out;`.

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

_Listing 1.28: A transition that smoothly animates width and height changes on hover._

### 1.4.15 Positioning

CSS positioning controls how elements are placed within the document.

_Table 1.16: CSS position values._

| Value      | Behaviour                                                                          | Document Flow         | Offset Reference                           |
| :--------- | :--------------------------------------------------------------------------------- | :-------------------- | :----------------------------------------- |
| `static`   | Default; element follows normal flow                                               | In flow               | Offsets have no effect                     |
| `relative` | Offset from its original position; original space is preserved                     | In flow               | Own original position                      |
| `absolute` | Removed from flow; positioned relative to nearest positioned ancestor              | Out of flow           | Nearest positioned ancestor (or viewport)  |
| `fixed`    | Removed from flow; positioned relative to the viewport                             | Out of flow           | Viewport (stays in place during scrolling) |
| `sticky`   | Behaves as `relative` until a scroll threshold is reached, then behaves as `fixed` | In flow (until stuck) | Scroll threshold (`top`, `bottom`, etc.)   |

An element is "positioned" if its `position` value is anything other than `static`. Absolutely and fixedly positioned elements are removed from the normal document flow and can overlap other elements. The `z-index` property controls stacking order among positioned elements.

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

_Listing 1.29: Positioning examples. The container establishes a positioning context for its absolutely positioned child. The fixed element stays in place during scrolling. The sticky element sticks to the top when the user scrolls past it._

### 1.4.16 Centering Techniques

Centering elements is a common layout task:

- **Horizontal centering of block elements:** `margin: 0 auto` (requires a defined width).
- **Centering inline content:** `text-align: center` on the parent.
- **Vertical centering:** `align-content: center` on a container with a defined height, or Flexbox/Grid methods (see below).
- **Full viewport centering:** Set `html` and `body` to `height: 100%`, then use `align-content: center` on the body.

### 1.4.17 Flexbox

Flexbox (Flexible Box Layout) is a one-dimensional layout system that distributes space among items in a row or column.

**Flex container properties** (applied to the parent):

- `display: flex` — Establishes a flex container.
- `flex-direction` — `row` (default) or `column`; determines the main axis.
- `justify-content` — Alignment along the main axis: `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly`.
- `align-items` — Alignment along the cross axis: `stretch` (default), `flex-start`, `flex-end`, `center`.
- `flex-wrap` — `nowrap` (default) or `wrap` (items wrap to a new line).
- `gap` — Spacing between flex items.

**Flex item properties** (applied to children):

- `flex-grow` — How much an item grows relative to others.
- `flex-shrink` — How much an item shrinks when space is insufficient.
- `flex-basis` — The initial size before growing or shrinking.
- `align-self` — Overrides the container's `align-items` for a specific item.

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

_Listing 1.30: Flexbox layout centring card containers with wrapping and gap spacing._

### 1.4.18 CSS Grid

CSS Grid is a two-dimensional layout system that allows precise control over both rows and columns simultaneously.

**Grid container properties:**

- `display: grid` — Establishes a grid container.
- `grid-template-columns` / `grid-template-rows` — Define column and row sizes (e.g., `250px 250px 250px` or `repeat(3, 1fr)`).
- `gap` — Spacing between grid cells (shorthand for `row-gap` and `column-gap`).
- `grid-template-areas` — Defines named areas for intuitive item placement.

**Grid item properties:**

- `grid-column` / `grid-row` — Specify which tracks an item spans (e.g., `grid-column: 1 / 3` spans columns 1 and 2).
- `grid-area` — Assigns an item to a named area.

**Alignment properties** operate at two levels:

_Table 1.17: Grid alignment properties._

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

**Named grid areas** allow a visual mapping of the layout:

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

_Listing 1.31: Grid layout with named areas defining a sidebar, header, body, and footer._

**The `fr` unit** represents one fraction of the available space. `repeat(3, 1fr)` creates three equal columns. `repeat(auto-fit, minmax(300px, 1fr))` creates a responsive grid that automatically adjusts the number of columns, with each column at least 300px wide.

**Grid versus Flexbox:** Use Flexbox for one-dimensional layouts (rows or columns) such as navigation bars and card rows. Use Grid for two-dimensional layouts (rows and columns simultaneously) such as page layouts, dashboards, and bento-style interfaces.

### 1.4.19 Media Queries

Media queries apply different CSS rules based on device characteristics, most commonly viewport width. They are the foundation of responsive design.

**Syntax:** `@media screen and (max-width: 768px) { ... }`

_Table 1.18: Common breakpoints._

| Device Type | Screen Width | Approach                                                        |
| :---------- | :----------- | :-------------------------------------------------------------- |
| Mobile      | ≤ 600px      | Base styles (mobile-first) or smallest override (desktop-first) |
| Tablet      | ≤ 768px      | Medium override                                                 |
| Desktop     | ≥ 769px      | Full layout                                                     |

**Desktop-first** starts with desktop styles and uses `max-width` queries to override for smaller screens. **Mobile-first** starts with mobile styles and uses `min-width` queries to enhance for larger screens. Mobile-first is generally preferred because it aligns with progressive enhancement and ensures base styles are optimised for constrained devices.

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

_Listing 1.32: Desktop-first media queries. Smaller screens inherit desktop styles and override specific properties._

The `@media print { ... }` query applies styles when the page is printed, commonly used to hide navigation, advertisements, and other screen-only elements.

The viewport meta tag `<meta name="viewport" content="width=device-width, initial-scale=1.0">` is essential for responsive design; without it, mobile browsers render the page at a desktop viewport width and scale down.

### 1.4.20 CSS Variables (Custom Properties)

CSS variables (custom properties) store reusable values, improving maintainability and consistency.

Variables are declared with a double-hyphen prefix and accessed via the `var()` function. Declaring variables on the `:root` pseudo-class makes them globally available:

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

_Listing 1.33: CSS custom properties defined on `:root` and consumed via `var()`. Changing a variable value updates all properties that reference it._

Variables can be redefined inside media queries, enabling themes or responsive adjustments from a single source of truth.

---

## 1.5 CSS Framework: Bootstrap

Bootstrap is a free, open-source CSS framework designed for responsive, mobile-first front-end web development. It provides a pre-built grid system, reusable components (typography, forms, buttons, navigation), utility classes, and responsive breakpoints, allowing developers to build professional interfaces rapidly.

### 1.5.1 Getting Started

Bootstrap is included via a CDN link in the HTML `<head>`:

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

_Listing 1.34: Including Bootstrap via CDN._

### 1.5.2 Responsive Breakpoints

Bootstrap defines six responsive breakpoints that control when layouts adapt:

_Table 1.19: Bootstrap responsive breakpoints._

| Breakpoint  | Class Prefix | Viewport Width | Container Width |
| :---------- | :----------- | :------------- | :-------------- |
| Extra small | (none)       | < 576px        | 100%            |
| Small       | `sm`         | ≥ 576px        | 540px           |
| Medium      | `md`         | ≥ 768px        | 720px           |
| Large       | `lg`         | ≥ 992px        | 960px           |
| X-Large     | `xl`         | ≥ 1200px       | 1140px          |
| XX-Large    | `xxl`        | ≥ 1400px       | 1320px          |

### 1.5.3 The 12-Column Grid System

Bootstrap uses a 12-column grid system (not to be confused with CSS Grid). A `row` is a horizontal group of columns; column classes specify how many of the 12 columns an element should span. Columns are responsive: different column widths can be specified for different breakpoints.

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

_Listing 1.35: Bootstrap grid examples. `col-12 col-md-4` means the element takes full width on small screens and 4/12 on medium and larger screens._

Using `col` without a number distributes space equally among columns.

---

## Questions

1. Define the term "web application" and list four key characteristics that distinguish web applications from traditional desktop applications.

2. Compare and contrast Web 1.0, Web 2.0, and Web 3.0 in terms of content model, interactivity, and representative examples.

3. Explain the difference between monolithic and microservices architectures. Under what circumstances would each be appropriate?

4. Describe the basic request/response procedure that occurs when a user navigates to a static web page. How does this procedure differ for dynamically generated pages?

5. Explain the difference between two-tier and multi-tier client-server architectures. Provide an example scenario where a multi-tier architecture would be preferred.

6. List and describe the four components of an HTTP request. Which component is optional, and under what circumstances is it included?

7. For each of the following HTTP status codes, state the class (1xx–5xx), the standard name, and a scenario in which it would be returned: 200, 301, 401, 404, 500.

8. Explain the purpose of the HEAD HTTP method and describe two practical use cases.

9. Explain how HTTPS differs from HTTP. Why is HTTPS necessary for modern web applications?

10. Draw and label all components of the following URL: `https://www.example.com:443/products/shoes?color=red&size=10#reviews`

11. Describe the DNS resolution process from the moment a user types a URL into the browser to the browser establishing a connection with the web server.

12. What is the purpose of SPF and DKIM DNS records? How do they contribute to email security?

13. List and explain the six stages of the browser rendering pipeline.

14. Write an HTML document that demonstrates the basic document structure, including the DOCTYPE declaration, html, head, and body elements, with appropriate metadata.

15. Create an HTML page with a paragraph using `<p>` and `<h1>` elements. Apply `<strong>` to the first word of every sentence and `<em>` to all capital letters.

16. Explain the difference between semantic tags (`<strong>`, `<em>`) and visual tags (`<b>`, `<i>`). Why are semantic tags preferred in modern web development?

17. Write an HTML page that uses sectioning elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`) to create a properly structured layout.

18. What are the attributes of the `<ol>` and `<ul>` list tags? Explain each with an example.

19. Write an HTML code snippet to create a form that collects student information including name (text field), age (number field), email (email field), and course of study (select field with options: Science, Math, and English). The form should have proper labels and a submit button.

20. Write an HTML table with columns for ID, Name, Address, and Age, with a header row and six empty data rows. Apply CSS to add borders and collapse them.

21. Explain the `colspan` and `rowspan` attributes with examples. Create a weekly schedule table that uses both attributes.

22. Create an HTML page containing a paragraph with an embedded iframe. Set the iframe source to a URL of your choice, with height 200px and width 400px.

23. Write an HTML script to insert an audio file into an HTML page using the `controls`, `autoplay`, and `loop` attributes.

24. Create an HTML page with `<header>`, `<article>`, and `<footer>` elements. Insert a mailto link in the footer and set appropriate keywords using the `<meta>` tag.

25. Explain CSS (Cascading Style Sheets). How can external style sheets be inserted into an HTML document? Illustrate with an example.

26. What is CSS? Explain the different ways of adding CSS to an HTML document.

27. Define CSS selectors. Explain different types of CSS selectors with examples.

28. What is the CSS box model? Explain margin, padding, border, and content with a neat diagram.

29. Define block and inline elements. Differentiate between block and inline elements with examples.

30. What is the `display` property in CSS? Explain various values of the display property with examples.

31. What are CSS combinators? Explain different types of combinators with suitable examples.

32. Define pseudo-classes. Explain commonly used pseudo-classes with examples.

33. What are pseudo-elements? Explain different pseudo-elements with practical examples.

34. What is Flexbox? Explain Flexbox layout and its important properties.

35. What is CSS Grid? Explain Grid layout and its advantages over traditional layouts.

36. Define media queries. Explain responsive web design using media queries with examples.

37. What are CSS variables? Explain how CSS variables improve maintainability with examples.

38. What is the RGBA colour model? Differentiate between RGBA and opacity with examples.

39. What is CSS positioning? Explain different positioning techniques with examples.

40. What is a background image in CSS? Explain background properties including gradients.

41. Define text and font properties in CSS. Explain commonly used text and font properties with examples.

42. What is Bootstrap? Explain the role of Bootstrap in responsive web design.

---

## Lab: Portfolio Website

This lab guide walks through building a responsive, mobile-first portfolio website from scratch using HTML and CSS. The project demonstrates practical application of selectors, the box model, Flexbox, Grid, pseudo-elements, transitions, background images, media queries, and CSS variables.

![Portfolio Project Output by Bidur Sapkota](/images/unit-1/7-html-css-op.webp "Portfolio Project Output – Blog by Bidur Sapkota")

_Figure 1.13: The completed portfolio website._

### Project Structure

```text
project/
├── index.html
├── css/
│   ├── globals.css
│   ├── common.css
│   ├── sidebar.css
│   ├── hero.css
│   ├── about.css
│   ├── work-count.css
│   ├── skills.css
│   └── contact.css
└── images/
    ├── profile.png
    ├── bg.jpg
    └── photo.jpg
```

### Step 1: HTML Setup and Global Styles

Create `index.html` with the basic HTML5 structure, linking Google Fonts (Playfair Display and Quicksand), Font Awesome for icons, and the stylesheet `css/globals.css`.

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Bidur Sapkota - Portfolio</title>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;500;600;700&family=Quicksand:wght@300;400;500;600;700&display=swap"
      rel="stylesheet"
    />

    <!-- Font Awesome -->
    <link
      rel="stylesheet"
      href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css"
    />

    <!-- Stylesheets -->
    <link rel="stylesheet" href="css/globals.css" />
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```

_Listing 1.36: Initial HTML setup with Google Fonts, Font Awesome, and global stylesheet._

`globals.css` resets default browser styles and establishes baseline typography:

```css
* {
  box-sizing: border-box;
}
html {
  scroll-behavior: smooth;
}
body {
  font-family: "Quicksand", sans-serif;
  margin: unset;
}
a {
  text-decoration: none;
}
h1,
h2,
h3,
p {
  all: unset;
  display: block;
}
ul,
li {
  all: unset;
}
```

_Listing 1.37: Global CSS reset removing default margins, list styles, and heading formatting._

### Step 2: Hero Section

The hero section uses a full-viewport background image, Flexbox for centring, and custom typography:

```html
<section id="hero">
  <h1 class="hero__job">
    Hi! <br />
    I am Bidur, <br />
    Full Stack Developer
  </h1>
  <h2 class="hero__edu">Electronics, Communication and Information Engineer</h2>
  <button class="hero__btn">Download CV <i class="fa fa-download"></i></button>
</section>
```

```html
<link rel="stylesheet" href="css/hero.css" />
```

```css
#hero {
  background: #efe7ec url("../images/photo.jpg") no-repeat right bottom /
    contain;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  padding: 0 30px;
}
.hero__job {
  font-family: "Playfair Display", serif;
  font-size: 28px;
  line-height: 1.3;
  font-weight: 700;
  margin-bottom: 20px;
}
.hero__edu {
  font-family: "Quicksand", sans-serif;
  line-height: 1.5;
  margin-bottom: 50px;
  font-weight: 300;
  color: black;
}
.hero__btn {
  width: 300px;
  font-size: 12px;
  letter-spacing: 2px;
  font-weight: normal;
  padding: 10px 15px;
  text-transform: uppercase;
  font-family: "Quicksand", sans-serif;
  border-radius: 2px;
  border: 1px solid black;
  cursor: pointer;
  background-color: transparent;
}
```

_Listing 1.38: Hero section HTML and CSS. Flexbox vertically and horizontally positions the content over a background image._

### Step 3: Reusable Section Styles

A `common.css` stylesheet defines shared classes for section titles and subtitles used throughout the page:

```html
<link rel="stylesheet" href="css/common.css" />
```

```css
.section {
  margin-top: 100px;
  padding: 15px;
}
.section__title {
  display: block;
  margin-bottom: 15px;
  font-size: 10px;
  text-transform: uppercase;
  color: #999999;
  font-weight: 500;
  letter-spacing: 5px;
}
.section__subtitle {
  margin-bottom: 45px;
  font-size: 18px;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 5px;
  line-height: 1.8;
  color: black;
  font-family: "Playfair Display", serif;
}
```

_Listing 1.39: Reusable section heading styles applied across about, skills, and contact sections._

### Step 4: About Section

The about section uses a card-based layout with colour-differentiated service boxes using `:nth-child()` pseudo-classes:

```html
<section id="about" class="section">
  <span class="section__title">about us</span>
  <h2 class="section__subtitle">who am i?</h2>

  <p class="about__description">
    <strong>Hi! I am Your Name</strong>
    Lorem ipsum dolor sit amet consectetur adipisicing elit. Voluptatum, sint
    dolorem. Animi nemo officia dolores harum.
  </p>

  <p class="about__description">
    Lorem ipsum dolor sit amet consectetur adipisicing elit. Eius soluta
    laudantium, illo iusto aliquid recusandae.
  </p>

  <div class="about__skills">
    <div class="about__box">
      <i class="fa-solid fa-ear-listen"></i>
      <h3>Graphic design</h3>
    </div>
    <div class="about__box">
      <i class="fa-solid fa-globe"></i>
      <h3>web design</h3>
    </div>
    <div class="about__box">
      <i class="fa-solid fa-database"></i>
      <h3>Software</h3>
    </div>
    <div class="about__box">
      <i class="fa-solid fa-mobile"></i>
      <h3>application</h3>
    </div>
  </div>

  <div class="about__happy">
    <h2>I am happy to know you that 300+ projects done successfully!</h2>
    <button>hire me</button>
  </div>
</section>
```

```html
<link rel="stylesheet" href="css/about.css" />
```

```css
.about__description {
  font-family: "Quicksand", sans-serif;
  font-weight: normal;
  line-height: 1.8;
  color: rgba(0, 0, 0, 0.7);
  font-size: 16px;
  margin-bottom: 10px;
}
.about__description:last-of-type {
  margin-bottom: 40px;
}
.about__box {
  color: #fff;
  border-bottom: 2px solid #2c98f0;
  padding: 24px;
  box-shadow: 0px 0px 56px -8px rgba(0, 0, 0, 0.17);
  margin-bottom: 50px;
}
.about__box > i {
  margin-bottom: 20px;
  color: #2c98f0;
  font-size: 30px;
}
.about__box > h3 {
  font-size: 16px;
  font-family: "Quicksand", sans-serif;
  font-weight: 500;
  color: #000;
  margin-bottom: 30px;
  text-transform: capitalize;
}
.about__box:nth-child(2) {
  border-color: #ec5453;
}
.about__box:nth-child(2) > i {
  color: #ec5453;
}
.about__box:nth-child(3) {
  border-color: #f9bf3f;
}
.about__box:nth-child(3) > i {
  color: #f9bf3f;
}
.about__box:last-child {
  border-color: #a84cb8;
}
.about__box:last-child > i {
  color: #a84cb8;
}
.about__happy {
  padding: 30px;
  background: #f9bf3f;
}
.about__happy > h2 {
  font-family: "Playfair Display", serif;
  color: black;
  font-weight: normal;
  margin-bottom: 30px;
  line-height: 1.5;
  font-size: 30px;
}
.about__happy > button {
  font-family: "Quicksand", sans-serif;
  font-size: 16px;
  font-weight: normal;
  color: #000;
  text-transform: uppercase;
  letter-spacing: 1px;
  border: 1px solid black;
  padding: 2px 10px;
  background: transparent;
}
```

_Listing 1.40: Service cards with colour variations achieved through pseudo-class selectors._

### Step 5: Work Statistics Section

The work statistics section uses a parallax background image with a semi-transparent overlay created using the `::after` pseudo-element:

```html
<section id="work__count">
  <span>309</span>
  <span>cups of coffee</span>
  <span>356</span>
  <span>projects</span>
  <span>30</span>
  <span>clients</span>
  <span>10</span>
  <span>partners</span>
</section>
```

```html
<link rel="stylesheet" href="css/work-count.css" />
```

```css
#work__count {
  background-image: url("../images/bg.jpg");
  background-attachment: fixed;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  /* background: url("../images/bg.jpg") fixed center / cover no-repeat; */
  padding: 70px 15px;
  margin-top: 100px;
  position: relative;
}
#work__count::after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.4);
  z-index: 0;
}
#work__count > span {
  display: block;
  text-align: center;
  z-index: 1;
  position: relative;
}
#work__count > :nth-child(odd) {
  font-size: 40px;
  font-family: "Quicksand", sans-serif;
  font-weight: 700;
  margin-bottom: 20px;
  color: white;
}
#work__count > :nth-child(even) {
  font-size: 14px;
  letter-spacing: 5px;
  text-transform: uppercase;
  font-family: "Quicksand", sans-serif;
  font-weight: normal;
  margin-bottom: 40px;
  color: rgba(255, 255, 255, 0.7);
}
```

_Listing 1.41: Parallax background with `::after` overlay and `:nth-child` alternating styles for statistics._

### Step 6: Skills Section

The skills section displays progress bars using `position: relative` on the bar container and `position: absolute` on the percentage label, with a `::after` pseudo-element creating a circular indicator at the end of each bar:

```html
<section id="skills" class="section">
  <span class="section__title">my speciality</span>
  <span class="section__subtitle">my skills</span>

  <p>
    Lorem ipsum dolor sit amet consectetur adipisicing elit. Sunt maiores
    ducimus id consequatur? Natus obcaecati.
  </p>

  <div class="skill__box">
    <div class="skill">
      <span>Photoshop</span>
      <div class="skill__percent__box">
        <div class="skill__percent">
          <span>75%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>React Js</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 60%; background: #ec5453; color: #ec5453"
        >
          <span>60%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>HTML5</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 85%; background: #f9bf3f; color: #f9bf3f"
        >
          <span>85%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>CSS3</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 90%; background: #a84cb8; color: #a84cb8"
        >
          <span>90%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>Wordpress</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 70%; background: #2fa499; color: #2fa499"
        >
          <span>70%</span>
        </div>
      </div>
    </div>

    <div class="skill">
      <span>SEO</span>
      <div class="skill__percent__box">
        <div
          class="skill__percent"
          style="width: 80%; background: #4054b2; color: #4054b2"
        >
          <span>80%</span>
        </div>
      </div>
    </div>
  </div>
</section>
```

```html
<link rel="stylesheet" href="css/skills.css" />
```

```css
#skills > p {
  font-family: "Quicksand", sans-serif;
  color: rgba(0, 0, 0, 0.7);
  font-weight: normal;
  line-height: 1.8;
  margin-top: 50px;
  margin-bottom: 15px;
}
.skill {
  margin-bottom: 20px;
}
.skill > span {
  font-size: 16px;
  font-family: "Quicksand", sans-serif;
  margin-bottom: 10px;
  color: black;
  font-weight: normal;
  display: block;
}
.skill__percent__box {
  background: #f2f3f7;
  border-radius: 8px;
}
.skill__percent {
  width: 75%;
  height: 6px;
  background: #2c98f0;
  border-radius: 8px;
  position: relative;
  color: #2c98f0;
}
.skill__percent::after {
  content: "";
  position: absolute;
  right: 0;
  top: -2px;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: inherit;
}
.skill__percent > span {
  position: absolute;
  top: -22px;
  right: 0;
  color: inherit;
  font-size: 12px;
  line-height: 1.2;
  font-weight: 600;
}
```

_Listing 1.42: Skill progress bar with pseudo-element indicator and absolutely positioned label._

### Step 7: Contact Form

The contact form uses styled inputs with no default border outline and a coloured submit button:

```html
<section id="contact" class="section">
  <span class="section__title">get in touch</span>
  <h2 class="section__subtitle">contact</h2>

  <form
    action=""
    id="contactForm"
    class="contact__form"
    onsubmit="submitForm(event);"
  >
    <input
      type="text"
      placeholder="Name"
      id="name"
      name="name"
      class="contact__input"
    />
    <textarea
      id="message"
      class="contact__textarea"
      name="message"
      placeholder="Message"
      rows="4"
    ></textarea>
    <button class="contact__button" type="submit">Send Message</button>
  </form>
</section>
```

```html
<link rel="stylesheet" href="css/contact.css" />
```

```css
.contact__input,
.contact__textarea {
  height: 54px;
  width: 100%;
  font-family: "Quicksand", serif;
  font-size: 16px;
  font-weight: normal;
  padding: 10px 20px;
  line-height: 1.4;
  margin-bottom: 15px;
  background-color: #f2f3f7;
  border: none;
  outline: none;
}
.contact__textarea {
  resize: vertical;
  height: 130px;
}
.contact__button {
  cursor: pointer;
  background: #2c98f0;
  color: #fff;
  margin-bottom: 100px;
  font-size: 12px;
  text-transform: uppercase;
  font-weight: normal;
  font-family: "Quicksand", sans-serif;
  letter-spacing: 1px;
  border-radius: 2px;
  padding: 8px 15px;
  border: none;
}
```

_Listing 1.43: Contact form styling with consistent input appearance and a styled submit button._

### Step 8: Sidebar Navigation

The sidebar features a fixed-position panel with a hamburger toggle, profile image, navigation links, and an animated underline on hover using `::after`:

```html
<nav class="sidebar">
  <i id="hamburger" class="fa-solid fa-bars sidebar__hamburger"></i>

  <div class="sidebar__content">
    <img class="sidebar__image" src="images/profile.png" alt="Profile Image" />
    <h1 class="sidebar__name">Bidur Sapkota</h1>
    <h2 class="sidebar__job">Developer <span>in Nepal</span></h2>

    <ul class="sidebar__list">
      <li class="sidebar__list__item">
        <a href="#hero">home</a>
      </li>
      <li class="sidebar__list__item">
        <a href="#about">about</a>
      </li>
      <li class="sidebar__list__item">
        <a href="#skills">skills</a>
      </li>
      <li class="sidebar__list__item">
        <a href="#contact">contact</a>
      </li>
    </ul>

    <p class="sidebar__copyright">
      &copy; 2024 All rights reserved | Made with &#128150; by
      <span>Bidur</span>
    </p>
  </div>
</nav>
```

```html
<link rel="stylesheet" href="css/sidebar.css" />
```

```css
.sidebar__hamburger {
  padding: 30px 15px;
  position: fixed;
  top: 0;
  left: 0;
  cursor: pointer;
  transition-duration: 500ms;
  z-index: 50;
  font-size: 24px;
}
.sidebar__hamburger__translate {
  transform: translateX(300px);
}
.sidebar__content {
  width: 300px;
  height: 100vh;
  background: #f2f3f7;
  position: fixed;
  top: 0;
  left: -300px; /* initially 0 for dev*/
  overflow-y: scroll;
  transition-duration: 500ms;
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 50;
}
.sidebar__hamburger__translate + .sidebar__content {
  transform: translateX(300px);
}
.sidebar__image {
  width: 150px;
  height: 150px;
  object-fit: cover;
  border-radius: 50%;
  margin-top: 50px;
  margin-bottom: 30px;
}
.sidebar__name {
  font-size: 22px;
  color: black;
  margin-bottom: 7.5px;
  font-family: "Playfair Display", serif;
  font-weight: bold;
  text-transform: capitalize;
}
.sidebar__job {
  font-size: 12px;
  font-weight: normal;
  color: #2c98f0;
  text-transform: uppercase;
}
.sidebar__job > span {
  color: rgba(0, 0, 0, 0.7);
}
.sidebar__list {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-top: 30px;
  margin-bottom: 50px;
}
.sidebar__list__item {
  font-size: 12px;
  letter-spacing: 1px;
  padding: 2px;
  margin-bottom: 10px;
  text-transform: uppercase;
  color: rgba(0, 0, 0, 0.7);
  position: relative;
  cursor: pointer;
}
.sidebar__list__item::after {
  content: "";
  width: 0px;
  height: 1px;
  background: #2c98f0;
  position: absolute;
  top: calc(100% + 2px);
  left: 50%;
  transform: translateX(-50%);
  transition: all ease 0.2s;
}
.sidebar__list__item:hover::after {
  width: 120%;
}
.sidebar__copyright {
  padding: 0 20px;
  margin-bottom: 30px;
  color: rgba(0, 0, 0, 0.5);
  text-align: center;
  font-size: 12px;
  line-height: 2;
}
.sidebar__copyright > span {
  color: #2c98f0;
}
```

_Listing 1.44: Sidebar with slide-in transition and animated underline on navigation links._

The hamburger toggle uses a small JavaScript snippet to toggle a CSS class:

```html
<script>
  const hamburger = document.getElementById("hamburger");
  hamburger.addEventListener("click", () => {
    hamburger.classList.toggle("sidebar__hamburger__translate");
  });
</script>
```

_Listing 1.45: JavaScript sidebar toggle using `classList.toggle()`._

### Step 9: Responsive Design

Media queries at `min-width: 768px` adapt the layout for tablet and desktop screens:

```css
/* about.css */
@media screen and (min-width: 768px) {
  .about__skills {
    display: flex;
    justify-content: space-between;
    gap: 30px;
  }
  .about__box {
    flex-grow: 1;
  }
}

/* skills.css */
@media screen and (min-width: 768px) {
  .skill__box {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 30px;
  }
}

/* sidebar.css */
@media screen and (min-width: 768px) {
  body {
    margin-left: 300px;
  }
  .sidebar__hamburger {
    display: none;
  }
  .sidebar__content {
    left: 0 !important;
    transform: unset !important; /*edge case for mobile to desktop mode switch, while sidebar visible*/
  }
}
```

_Listing 1.46: Mobile-first responsive enhancements. The about section switches to Flexbox, skills to a two-column Grid, and the sidebar becomes permanently visible on larger screens._
