# Chapter 2: JavaScript and Client-Side Programming

## 2.1 JavaScript Essentials

JavaScript is a high-level, interpreted programming language that enables interactive web pages. Together with HTML and CSS, it forms the triad of core web technologies: HTML defines structure, CSS defines presentation, and JavaScript defines behaviour. Originally designed as a client-side scripting language for web browsers, JavaScript has evolved into a versatile, general-purpose language used in web development, mobile development (React Native), desktop applications (Electron), server-side programming (Node.js), and even machine learning (TensorFlow.js).

Scripting languages are interpreted at runtime, meaning the source code is executed line by line without a prior compilation step. JavaScript is dynamically typed, so variable types are determined at runtime rather than declared explicitly.

JavaScript is characterized by dynamic typing, interpreted execution, event-driven programming, cross-platform compatibility, asynchronous programming support through callbacks, promises, and async/await, and automatic memory management via garbage collection.

### Embedding JavaScript in HTML

JavaScript code can be integrated into an HTML document through three methods.

**Inline JavaScript** is written directly within HTML elements using event attributes such as `onclick`:

```html
<button onclick="alert('Hello!')">Click me</button>
```

**Internal JavaScript** is placed within `<script>` tags embedded in the HTML document:

```html
<script>
  function myFunction() {
    console.log("Hello from internal script");
  }
  myFunction();
</script>
```

**External JavaScript** files with the `.js` extension are linked using the `src` attribute:

```html
<script src="script.js"></script>
```

External scripts are the preferred approach for production applications because they promote modularity, enable browser caching, and reduce HTML file size.

### JavaScript Execution Model

JavaScript executes on a single thread, meaning only one piece of code runs at any given time. Despite being single-threaded, JavaScript handles asynchronous operations efficiently through its event-driven architecture consisting of the call stack, Web APIs, the callback queue, and the event loop.

**Call Stack:**

The call stack is a LIFO data structure that tracks function execution. When a function is called, it is pushed onto the stack, and when it returns, it is popped off.

**Event Loop:**

The event loop continuously monitors the call stack and callback queue. When the call stack is empty, the event loop moves the first callback from the queue onto the stack for execution.

```javascript
console.log("Start");
setTimeout(() => {
  console.log("Timeout");
}, 0);
console.log("End");
// Output: Start, End, Timeout
```

Even with a delay of 0 milliseconds, the timeout callback does not execute until the call stack is empty.

**Execution Context:**

Every time JavaScript code runs, the engine creates an execution context, an internal data structure containing:

1. **Variable environment:** The variables and function declarations accessible in the current scope.
2. **Scope chain:** Access to variables declared in outer (enclosing) scopes.
3. **`this` binding:** The reference to the current `this` value.

There are two types of execution context:

1. **Global Execution Context:** Created when the script starts executing. There is one global execution context per script execution environment.
2. **Function Execution Context:** Created each time a function is called. Destroyed when the function returns.

### Data Types

JavaScript data types are classified into primitive types and composite (reference) types.

**Primitive types** are immutable values stored directly in memory: Number (e.g., `42`, `3.14`), String (e.g., `"Hello"`), Boolean (`true` or `false`), Undefined (declared but not assigned), Null (intentional absence of value), and Symbol (ES6, a unique immutable identifier).

**Composite types** are objects stored as references: Object (key-value pairs), Array (ordered indexed collection), and Function (callable block of code).

```javascript
let num = 42; // Number
let greeting = "Hello, World!"; // String
let isActive = true; // Boolean
let unassigned; // Undefined
let emptyValue = null; // Null
let uniqueKey = Symbol("key"); // Symbol
let person = { name: "John", age: 30 }; // Object
let arr = [1, 2, 3, 4, 5]; // Array
function add(a, b) {
  return a + b;
} // Function
```

### Variables: var, let, and const

| `var`                               | `let`                                  | `const`                                |
| :---------------------------------- | :------------------------------------- | :------------------------------------- |
| Function-scoped                     | Block-scoped                           | Block-scoped                           |
| Can be redeclared in the same scope | Cannot be redeclared in the same scope | Cannot be redeclared in the same scope |
| Can be reassigned                   | Can be reassigned                      | Cannot be reassigned                   |
| Introduced in ES1                   | Introduced in ES6                      | Introduced in ES6                      |

`var` declares function-scoped variables that can be redeclared and are not confined to block scope. `let` (ES6) declares block-scoped variables that cannot be redeclared within the same scope. `const` (ES6) declares block-scoped, read-only references that must be initialised at declaration. However, if the value is an object or array, its contents can still be mutated.

### Control Structures

**The if-else statement** evaluates conditions and executes corresponding blocks:

```javascript
let age = 18;
if (age >= 18) {
  console.log("You can vote!");
} else if (age >= 16) {
  console.log("You can get a driver's license!");
} else {
  console.log("You're too young for both!");
}
```

**The switch statement** compares an expression against multiple case values using strict equality:

```javascript
let day = 3;
switch (day) {
  case 1:
    dayName = "Monday";
    break;
  case 2:
    dayName = "Tuesday";
    break;
  case 3:
    dayName = "Wednesday";
    break;
  default:
    dayName = "Unknown day";
}
```

**Loops** include `for`, `while`, and `do...while`. The `for` loop executes a block a predetermined number of times. The `while` loop evaluates the condition before each iteration. The `do...while` loop evaluates the condition after each iteration, guaranteeing at least one execution.

```js
for (let i = 1; i <= 5; i++) {
  console.log("Count: " + i);
}

let colors = ["red", "green", "blue"];
for (let i = 0; i < colors.length; i++) {
  console.log(colors[i]);
}

let count = 1;
while (count <= 3) {
  console.log("While loop count: " + count);
  count++;
}

let num = 1;
do {
  console.log("Do-while count: " + num);
  num++;
} while (num <= 3);
```

For iterating over objects and arrays, JavaScript also provides `for...in`, `for...of`, `forEach()`, and `map()`:

- **`for...in`** iterates over the enumerable property keys of an object.
- **`for...of`** (ES6) iterates directly over the values of iterable objects such as arrays and strings.
- **`forEach()`** is an array method that executes a callback function once for each element and returns `undefined`.
- **`map()`** is an array method that transforms each element with a callback function and returns a new array without modifying the original.

```javascript
// for...in: iterates over object keys
let student = { name: "Asha", age: 21, branch: "BCT" };
for (let key in student) {
  console.log(key + ": " + student[key]);
}

// for...of: iterates over iterable values
let fruits = ["apple", "banana", "cherry"];
for (let fruit of fruits) {
  console.log(fruit);
}

// forEach(): executes a callback for each array element
fruits.forEach(function (fruit, index) {
  console.log(index + ": " + fruit);
});

// map(): creates a new array of transformed elements
let numbers = [1, 2, 3, 4];
let doubled = numbers.map(function (n) {
  return n * 2;
});
console.log(doubled); // [2, 4, 6, 8]
```

### Functions

A function is a reusable block of code that performs a specific task. JavaScript provides several ways to define functions.

**Function declarations** define named functions using the `function` keyword and are hoisted:

```javascript
function greet(name) {
  return "Hello, " + name + "!";
}
```

**Default parameters** (ES6) allow functions to use fallback values when arguments are not provided:

```javascript
function greet(name = "Guest", age = 0) {
  return `Hi, I'm ${name} and I'm ${age} years old.`;
}
```

**Function expressions** assign a function to a variable and are not hoisted:

```javascript
let multiply = function (a, b) {
  return a * b;
};
```

---

## 2.1.2 DOM Manipulation, Events, Form Validation

**_Short Notes on: DOM. [2.5] (2082 Chaitra, Regular - BEI)_**

### The Document Object Model (DOM)

The Document Object Model (DOM) is a programming interface for web documents. It represents the structure of an HTML document as a hierarchical tree of nodes, where each element becomes a node. Nodes are related to one another as parents, children, and siblings.

![Structure of the DOM](/images/unit-2/dom1.gif)

The DOM tree is organized with the `<html>` element as the root node. All tags such as `<head>`, `<body>`, `<nav>`, and `<section>` are element nodes. Parent-child relationships exist between elements, for example `<ul>` is the parent of its `<li>` children. Leaf nodes have no children (e.g., `<img>`, text nodes), while branch nodes have children (e.g., `<nav>`, `<ul>`).

The DOM enables dynamic content updates without page reloads, interactivity through event handling, and forms the foundation for modern frameworks like React, Angular, and Vue.js.

### Selecting Elements

| Method                               | Returns        | Selector Type |
| :----------------------------------- | :------------- | :------------ |
| `document.getElementById(id)`        | Single element | ID            |
| `document.getElementsByClassName(c)` | HTMLCollection | Class name    |
| `document.getElementsByTagName(tag)` | HTMLCollection | Tag name      |
| `document.querySelector(sel)`        | First match    | CSS selector  |
| `document.querySelectorAll(sel)`     | NodeList       | CSS selector  |

```javascript
let elementById = document.getElementById("myId");
let elementsByClass = document.getElementsByClassName("myClass");
let elementsByTag = document.getElementsByTagName("p");
let firstMatch = document.querySelector(".myClass");
let allMatches = document.querySelectorAll(".myClass");
```

`getElementsByClassName` and `getElementsByTagName` return an HTMLCollection, which does not have a built-in `forEach` method, so use `for...of` to iterate over them. `querySelectorAll` returns a NodeList, which support both `forEach` and `for...of`.

### Manipulating Elements

**_Explain DOM manipulation and event handling using JavaScript with suitable code examples. Demonstrate add/remove DOM nodes dynamically. [10] (Model Question)_**

**Changing content:**

```javascript
document.getElementById("demo").innerHTML = "<b>New HTML content</b>";
document.getElementById("demo").textContent = "New text content";
```

`innerHTML` parses and renders HTML markup within the element, while `textContent` sets plain text content. For user-generated content, `textContent` is preferred to prevent XSS vulnerabilities.

**Changing styles and classes:**

```javascript
element.style.color = "red";
element.style.fontSize = "20px";
element.classList.add("newClass");
element.classList.remove("oldClass");
element.classList.toggle("toggleClass");
```

### Creating and Removing Elements

```javascript
let newParagraph = document.createElement("p");
newParagraph.textContent = "This is a new paragraph";
document.body.append(newParagraph);
document.body.prepend(newParagraph);

let existingElement = document.getElementById("existing");
existingElement.before(newParagraph);
existingElement.after(newParagraph);

let elementToRemove = document.getElementById("remove-me");
elementToRemove.remove();
```

### Event Handling

**_What are events in JavaScript? Assume you have an HTML button with `id = "btn"` and a paragraph with `id = "text"`. Write a JavaScript code snippet that: a) Adds a "click" event listener to the button. b) When clicked, changes the text of the paragraph to "Hello, Web Elective" and changes its text color to red. [2+1+2] (2082 Chaitra, Regular - BEI)_**

A JavaScript event is an action or occurrence detected by the browser, such as a user clicking a button, a page loading, or a key being pressed.

Events are actions or occurrences detected by the browser that JavaScript can respond to. Common event types include mouse events (`click`, `mouseenter`, `mouseleave`), keyboard events (`keyup`, `keydown`), form events (`submit`, `change`, `input`), focus events (`focus`, `blur`), and window events (`load`, `resize`, `scroll`).

**Inline event handlers** embed JavaScript in HTML attributes:

```html
<button onclick="alert('Button clicked!')">Click Me</button>
```

**The addEventListener method** is preferred because it separates behaviour from structure and allows multiple handlers:

```html
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Event Handling</title>
  </head>
  <body>
    <p id="text">Original Text</p>
    <button id="btn">Click Me</button>

    <script>
      let btn = document.getElementById("btn");
      let text = document.getElementById("text");

      btn.addEventListener("click", function () {
        text.textContent = "Hello, Web Elective";
        text.style.color = "red";
      });
    </script>
  </body>
</html>
```

**The Event Object** is automatically created by the browser and passed to the handler function. It contains `event.type` (the type of event), `event.target` (the element that triggered the event), `event.clientX`/`event.clientY` (mouse coordinates), `event.key` (key value for keyboard events), `event.preventDefault()` (prevents default action), and `event.stopPropagation()` (stops event bubbling).

### Form Validation

Client-side form validation ensures user input meets requirements before submission. Common validation checks include verifying required fields are not empty, ensuring at least one radio/checkbox is selected, comparing dates, checking email format with `@`, validating file extensions and size, and confirming passwords match.

We can use JavaScript's `FormData` API to access form data in a consistent way, regardless of the input type.

#### Complete Validation Example

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Form Validation</title>
  </head>
  <body>
    <form onsubmit="handleSubmit(event)" id="myForm">
      <label for="name">Name: </label>
      <input type="text" id="name" name="name" placeholder="Name" required />
      <br /><br />

      <label>Gender: </label>
      <input type="radio" name="gender" id="male" value="M" required />
      <label for="male">Male</label>
      <input type="radio" name="gender" id="female" value="F" />
      <label for="female">Female</label>
      <input type="radio" name="gender" id="other" value="O" />
      <label for="other">Other</label>
      <br /><br />

      <label>Hobbies: </label>
      <input type="checkbox" name="hobbies" value="football" id="football" />
      <label for="football">Football</label>
      <input
        type="checkbox"
        name="hobbies"
        value="tableTennis"
        id="tableTennis"
      />
      <label for="tableTennis">Table Tennis</label>
      <input
        type="checkbox"
        name="hobbies"
        value="basketball"
        id="basketball"
      />
      <label for="basketball">Basketball</label>
      <br /><br />

      <label for="appointment">Appointment Date & Time: </label>
      <input
        type="datetime-local"
        id="appointment"
        name="appointment"
        required
      />
      <br /><br />

      <label for="country">Country: </label>
      <select id="country" name="country" required>
        <option value="">-- Select --</option>
        <option value="Nepal">Nepal</option>
        <option value="India">India</option>
        <option value="USA">USA</option>
      </select>
      <br /><br />

      <label for="email">Email: </label>
      <input
        type="email"
        id="email"
        name="email"
        placeholder="Email"
        required
      />
      <br /><br />

      <label for="resume">Upload Resume (PDF / Image / Word): </label>
      <input
        type="file"
        id="resume"
        name="resume"
        accept=".pdf,.jpg,.jpeg,.png,.doc,.docx"
      />
      <br /><br />

      <label for="password">Password: </label>
      <input
        type="password"
        id="password"
        name="password"
        placeholder="Password"
        required
      />
      <br /><br />

      <label for="confirmPassword">Confirm Password: </label>
      <input
        type="password"
        id="confirmPassword"
        name="confirmPassword"
        placeholder="Confirm Password"
        required
      />
      <br /><br />

      <button type="submit">Submit</button>
    </form>

    <script>
      function handleSubmit(event) {
        event.preventDefault();

        const form = document.getElementById("myForm");
        const formData = new FormData(form);

        const name = formData.get("name").trim();
        const gender = formData.get("gender");
        const hobbies = formData.getAll("hobbies");
        const appointment = formData.get("appointment");
        const country = formData.get("country");
        const resume = formData.get("resume");
        const email = formData.get("email").trim();
        const password = formData.get("password").trim();
        const confirmPassword = formData.get("confirmPassword").trim();

        if (!name) return alert("Name is required");
        if (!gender) return alert("Please select gender");
        if (!hobbies.length) return alert("Please select at least one hobby");
        if (!appointment) return alert("Please select appointment");

        const now = new Date();
        const selectedDate = new Date(appointment);
        if (selectedDate < now) {
          return alert("Appointment date & time cannot be in the past");
        }

        if (!country) return alert("Please select country");
        if (!email) return alert("Email is required");
        if (!email.includes("@")) return alert("Please enter a valid email");

        if (!resume.name) return alert("Please upload resume");
        const allowedExtensions = ["pdf", "jpg", "jpeg", "png", "doc", "docx"];
        const extension = resume.name.split(".").pop();
        if (!allowedExtensions.includes(extension)) {
          return alert("Unsupported file format");
        }
        const maxSize = 2 * 1024 * 1024; // 2 MB
        if (resume.size > maxSize) {
          return alert("File size should be less than 2MB");
        }

        if (!password) return alert("Password is required");
        if (password.length < 6) {
          return alert("Password must be at least 6 characters");
        }
        if (password !== confirmPassword) {
          return alert("Password and Confirm Password did not match");
        }

        console.log("Form data:", {
          name,
          gender,
          hobbies,
          appointment,
          country,
          email,
          resume,
          password,
          confirmPassword,
        });
        alert("Form submitted successfully!");
      }
    </script>
  </body>
</html>
```

#### Validation using Regular Expression

Regular expressions (regex) are powerful patterns used to match and manipulate text. They're essential for validation, searching, and text processing.

```js
if (!password) return alert("Password is required");
const passwordRule =
  /^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[^a-zA-Z0-9\s]).{8,}$/;
if (!passwordRule.test(password))
  return alert(
    "Password must be at least 8 chars long and must contain one uppercase, lowercase, number and symbol.",
  );

if (!email) return alert("Email is required.");
const emailRule = /^[a-zA-Z0-9_\.\-]+@[a-zA-Z0-9_\.\-]+\.[a-zA-Z]{2,}$/;
if (!emailRule.test(email)) return alert("Please enter valid email address.");

if (!number) return alert("Phone Number is required");
const numberRule = /^(?:9\d{9}|01\d{7})$/;
if (!numberRule.test(number)) return alert("Please enter valid phone number.");
```

---

## 2.1.3 Local Storage and Session Storage

**_Differentiate arrow function with regular functions. Why do we need local and session storage? Explain. [2+3] (2082 Chaitra, Regular - BEI)_**

The Web Storage API provides two mechanisms for storing key-value pairs in the browser: `sessionStorage` and `localStorage`. Both store values as strings only and provide a synchronous API.

Local storage and session storage are needed because HTTP is a stateless protocol. Without these storage mechanisms, data such as user preferences, authentication tokens, and application state would be lost on every page reload. They reduce unnecessary server requests by keeping data client-side and enable features like remembering user settings, maintaining shopping carts, and preserving form data.

### Session Storage

`sessionStorage` stores data temporarily for a single tab or session. Data persists until the tab or browser window is closed. Each tab has its own independent `sessionStorage`, and data is not shared across tabs. Storage capacity is approximately 5 MB.

```javascript
sessionStorage.setItem("username", "Bidur");
const name = sessionStorage.getItem("username"); // "Bidur"
sessionStorage.removeItem("username");
sessionStorage.clear();
```

**Storing objects:** Since `sessionStorage` only stores strings, objects must be serialized with `JSON.stringify()` and deserialized with `JSON.parse()`:

```javascript
const user = { id: 1, role: "admin" };
sessionStorage.setItem("user", JSON.stringify(user));
const userData = JSON.parse(sessionStorage.getItem("user"));
```

### Local Storage

`localStorage` stores data permanently in the browser until explicitly cleared. Data persists even after the browser or system restarts. Data is shared across all tabs and windows of the same origin. Storage capacity is approximately 5 to 10 MB.

```javascript
localStorage.setItem("username", "John Doe");
const username = localStorage.getItem("username");
localStorage.removeItem("username");
localStorage.clear();

const user = { name: "John Doe", age: 30 };
localStorage.setItem("user", JSON.stringify(user));
const userRetrieved = JSON.parse(localStorage.getItem("user"));
```

_Table: Comparison of sessionStorage and localStorage._

| sessionStorage                                                 | localStorage                                               |
| :------------------------------------------------------------- | :--------------------------------------------------------- |
| Stores data temporarily until the tab or browser window closes | Stores data permanently until explicitly cleared           |
| Tab-specific; data is not shared across tabs                   | Shared across all tabs and windows of the same origin      |
| Suitable for login sessions and temporary data                 | Suitable for user preferences, themes, and persistent data |
| Storage capacity is approximately 5 MB                         | Storage capacity is approximately 5 to 10 MB               |

---

## 2.1.4 GUI Interactions (Basic Dynamic UI)

JavaScript enables dynamic user interface elements such as hover effects, dynamic menus, modals, and interactive colour changes without relying on any external library.

**Dynamic Dropdown Menu** uses `classList.toggle()` to show/hide a submenu on click:

```html
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Dynamic Dropdown Menu</title>
    <style>
      .hide {
        display: none;
      }
    </style>
  </head>
  <body>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li>
          <a href="#" id="services">Services</a>
          <ul id="servicesSubMenu" class="hide">
            <li><a href="#">Web Design</a></li>
            <li><a href="#">App Development</a></li>
            <li><a href="#">SEO</a></li>
          </ul>
        </li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>

    <script>
      const servicesMenu = document.getElementById("services");
      const servicesSubMenu = document.getElementById("servicesSubMenu");

      servicesMenu.addEventListener("click", (event) => {
        event.preventDefault();
        servicesSubMenu.classList.toggle("hide");
      });
    </script>
  </body>
</html>
```

**Modal Popup** uses `style.display` to control visibility:

```html
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Modal Popup</title>
    <style>
      #modal {
        display: none;
        position: fixed;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -50%);
        background: #ffffff;
        border: 1px solid #cccccc;
        padding: 20px;
      }
    </style>
  </head>
  <body>
    <button onclick="openModal()">Open Modal</button>

    <div id="modal">
      <h3>Modal Title</h3>
      <p>This is a simple modal popup.</p>
      <button onclick="closeModal()">Close</button>
    </div>

    <script>
      function openModal() {
        document.getElementById("modal").style.display = "block";
      }
      function closeModal() {
        document.getElementById("modal").style.display = "none";
      }
    </script>
  </body>
</html>
```

**Image Hover Description** changes text on `mouseover` and `mouseout` events:

```html
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Image Hover Description</title>
  </head>
  <body>
    <img
      src="sample.jpg"
      alt="Sample Image"
      width="200"
      height="150"
      onmouseover="changeDescription()"
      onmouseout="resetDescription()"
    />
    <p id="description">This is a sample image description.</p>

    <script>
      function changeDescription() {
        document.getElementById("description").textContent =
          "You are hovering over the image!";
      }
      function resetDescription() {
        document.getElementById("description").textContent =
          "This is a sample image description.";
      }
    </script>
  </body>
</html>
```

---

## 2.1.5 JavaScript Library: jQuery

jQuery is a fast, lightweight JavaScript library that simplifies HTML document manipulation, event handling, animation, and AJAX communication. Created by John Resig in 2006, its core philosophy is "write less, do more." jQuery abstracts away browser inconsistencies, providing a uniform API across different browsers.

### Including jQuery

jQuery can be loaded via CDN or hosted locally:

```html
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
```

### Selectors

jQuery selectors use CSS selector syntax within the `$()` function:

```javascript
$("#myId"); // Select by ID
$(".myClass"); // Select by class
$("p"); // Select by tag
$("[data-toggle]"); // Attribute selector
$("div > p"); // Direct child selector
$("li:first"); // Pseudo-class selector
```

### DOM Manipulation

```javascript
// Content
$("#myDiv").text("New text");
$("#myDiv").html("<p>New HTML</p>");

// CSS Classes
$(".myElement").addClass("active");
$(".myElement").removeClass("active");
$(".myElement").toggleClass("active");

// Inline Styles
$("#myDiv").css({ color: "red", "font-size": "16px" });

// Creating and Inserting
$(".container").append("<p>Added at end</p>");
$(".container").prepend("<p>Added at beginning</p>");
$(".element").after("<p>Added after</p>");
$(".element").before("<p>Added before</p>");

// Removing
$(".element").remove();
```

### Event Handling

```html
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>JQuery Event Handling</title>
  </head>
  <body>
    <h1>JQuery Demo</h1>
    <button id="button">Click Me</button>
    <br /><br />
    <input type="text" />
    <p>What you type in input appears here.</p>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script>
      $("#button").click(function () {
        alert("Button clicked!");
      });

      $("h1")
        .mouseenter(function () {
          $(this).css("background", "red");
        })
        .mouseleave(function () {
          $(this).css("background", "blue");
        });

      $("input").keyup(function () {
        $("p").text($(this).val());
      });
    </script>
  </body>
</html>
```

### AJAX with jQuery

AJAX enables web pages to communicate with a server asynchronously without full page reloads:

```html
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>AJAX with JQuery</title>
  </head>
  <body>
    <div id="content"></div>

    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script>
      $.ajax({
        url: "https://jsonplaceholder.typicode.com/posts",
        method: "GET",
        success: function (data) {
          data.forEach(function (post) {
            $("#content").append(`<p>${post.id}: ${post.title}</p>`);
          });
        },
        error: function (error) {
          console.error("Error fetching posts:", error);
        },
      });
    </script>
  </body>
</html>
```

---

## 2.2 Modern JavaScript (ES6+)

ES6 (ECMAScript 2015) introduced significant improvements to JavaScript including `let`/`const`, arrow functions, template literals, destructuring, the spread/rest operator, classes, modules, promises, and `async`/`await`.

**_List and explain any three features of Modern JavaScript with code snippets (ES6+). [6] (Model Question)_**

**`let` and `const`** provide block-scoped variable declarations, replacing the function-scoped `var`.

**Template literals** use backticks and `${}` for string interpolation:

```javascript
const name = "Alice";
console.log(`Hello, ${name}! You are ${25} years old.`);
```

### 2.2.1 Arrow Functions, Destructuring, Spread/Rest Operators

#### Arrow Functions

Arrow functions (ES6) provide concise syntax. When the body contains a single expression, curly braces and `return` can be omitted:

```javascript
let add = (a, b) => a + b;
const greet = (name) => `Hello, ${name}!`;
```

**_Differentiate arrow function with regular functions. Why do we need local and session storage? Explain. [2+3] (2082 Chaitra, Regular - BEI)_**

**_Differentiate between arrow functions and normal functions in JavaScript with example. Explain JavaScript events with suitable example. [3+3] (2082 Chaitra, Regular - BCT)_**

_Table: Comparison of regular functions and arrow functions._

| Regular Function                                       | Arrow Function                                                 |
| :----------------------------------------------------- | :------------------------------------------------------------- |
| Uses `function name() {}` syntax                       | Uses `const name = () => {}` syntax                            |
| Dynamic `this` binding, determined by how it is called | Lexical `this` binding, inherited from the enclosing scope     |
| Has its own `arguments` object                         | Does not have its own `arguments` object (use rest parameters) |
| Can be used as a constructor with `new`                | Cannot be used as a constructor with `new`                     |
| Function declarations are hoisted                      | Not hoisted (variable binding rules apply)                     |

#### Destructuring

**Destructuring** extracts values from arrays and properties from objects into distinct variables:

```javascript
// Array destructuring
let [first, second] = [1, 2, 3]; // first = 1, second = 2

// Object destructuring
let { firstName, age } = { firstName: "John", age: 30 };
```

#### Spread and Rest Operators

**The spread operator** (`...`) expands iterables or object properties into individual elements:

```javascript
const original = [1, 2, 3];
const copy = [...original];
const combined = [...[1, 2], ...[3, 4]]; // [1, 2, 3, 4]

const person = { name: "Ram", age: 24 };
const extended = { ...person, address: "Lalitpur" };
```

**Rest parameters** (`...`) collect an indefinite number of arguments into a single array:

```javascript
function sum(...numbers) {
  let total = 0;
  for (let num of numbers) total += num;
  return total;
}
console.log(sum(1, 2, 3)); // 6
```

### 2.2.2 Callbacks, Promises, Async/Await

**_Short Notes on: Callbacks. [2.5] (2082 Chaitra, Regular - BCT)_**

#### Callbacks

A callback is a function passed as an argument to another function, to be executed at a later time, typically after an asynchronous operation completes. JavaScript is single-threaded but handles asynchronous tasks through callbacks, allowing continued execution while waiting for operations like API calls, timers, and event handling.

```javascript
console.log("Start");
setTimeout(function callback() {
  console.log("Executed after 2 seconds");
}, 2000);
console.log("End");
// Output: Start, End, Executed after 2 seconds

button.addEventListener("click", () => {
  console.log("Button clicked");
});
```

**Callback Hell** occurs when callbacks are deeply nested to handle sequences of asynchronous operations, making code difficult to read and debug:

```javascript
setTimeout(() => {
  console.log("Fetching user information");
  setTimeout(() => {
    console.log("Fetching posts created by the user");
    setTimeout(() => {
      console.log("Fetching comments on each post");
      // Further nesting...
    }, 1000);
  }, 1000);
}, 1000);
```

#### Promises

A Promise is an object representing the eventual completion or failure of an asynchronous operation. It exists in one of three states:

- **Pending:** Initial state; the operation has not yet completed.
- **Fulfilled (Resolved):** The operation completed successfully and returned a value via `resolve()`.
- **Rejected:** The operation failed and returned an error via `reject()`.

A Promise is created using `new Promise((resolve, reject) => ...)` and consumed with `.then()` (on success), `.catch()` (on failure), and `.finally()` (always runs):

```js
const myPromise = new Promise((resolve, reject) => {
  let success = true;

  if (success) {
    resolve("Operation successful!");
  } else {
    reject("Operation failed!");
  }
});

myPromise
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error);
  });
```

```javascript
// For Understanding Only
function fetchData(dataIdentifier) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      const error = Math.random() < 0.3;
      if (error) {
        reject(`Error fetching ${dataIdentifier}`);
      } else {
        resolve(`data of ${dataIdentifier}`);
      }
    }, 4000);
  });
}

fetchData("user")
  .then((res) => {
    console.log(res);
    return fetchData("post");
  })
  .then((res) => {
    console.log(res);
    return fetchData("comment");
  })
  .then((res) => {
    console.log(res);
    console.log("All data fetched successfully");
  })
  .catch((err) => {
    console.error("Something went wrong");
    console.error(err);
  })
  .finally(() => {
    console.log("Request completed (success or failure)");
  });
```

**The Fetch API** (`fetch()`) is the modern Promise-based mechanism for HTTP requests:

```javascript
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then((res) => res.json())
  .then((user) => console.log(user.name))
  .catch((err) => console.error(err))
  .finally(() => console.log("Request completed"));
```

**Promise chaining** with `.then()`, `.catch()`, and `.finally()` provides a flat, readable sequence that solves callback hell when sequential operations depend on each other:

```javascript
fetch("https://jsonplaceholder.typicode.com/users/1")
  .then((res) => res.json())
  .then((user) => {
    console.log("User:", user.name);
    return fetch(
      `https://jsonplaceholder.typicode.com/posts?userId=${user.id}`,
    );
  })
  .then((res) => res.json())
  .then((posts) => {
    console.log("Post:", posts[0].title);
    return fetch(
      `https://jsonplaceholder.typicode.com/comments?postId=${posts[0].id}`,
    );
  })
  .then((res) => res.json())
  .then((comments) => console.log("Comments:", comments.length))
  .catch((err) => console.error(err))
  .finally(() => console.log("Request completed"));
```

#### Async/Await

The `async`/`await` syntax (ES2017) is syntactic sugar over Promises that makes asynchronous code appear synchronous. A function declared with `async` always returns a Promise. The `await` keyword pauses execution until the awaited Promise settles:

```javascript
async function fetchAllData() {
  try {
    const userRes = await fetch("https://jsonplaceholder.typicode.com/users/1");
    const user = await userRes.json();
    console.log("User:", user.name);

    const postsRes = await fetch(
      `https://jsonplaceholder.typicode.com/posts?userId=${user.id}`,
    );
    const posts = await postsRes.json();
    console.log("Post:", posts[0].title);

    const commentsRes = await fetch(
      `https://jsonplaceholder.typicode.com/comments?postId=${posts[0].id}`,
    );
    const comments = await commentsRes.json();
    console.log("Comments:", comments.length);
  } catch (err) {
    console.error("Something went wrong!", err);
  }
}
fetchAllData();
```

**Parallel execution** with `Promise.all()` runs independent operations concurrently:

```javascript
async function fetchParallel() {
  const [user, post, comment] = await Promise.all([
    fetch("https://jsonplaceholder.typicode.com/users/1").then((res) =>
      res.json(),
    ),
    fetch("https://jsonplaceholder.typicode.com/posts/1").then((res) =>
      res.json(),
    ),
    fetch("https://jsonplaceholder.typicode.com/comments/1").then((res) =>
      res.json(),
    ),
  ]);
  console.log(user.name, post.title, comment.email);
}
fetchParallel();
```

### 2.2.3 Modules and Imports

JavaScript modules (ES6) allow splitting code into separate files, promoting reusability and clean organization. A module has its own scope, can export variables, functions, or classes, and can import from other modules.

```html
<script type="module" src="script.js"></script>
```

**Named exports** allow exporting multiple members by name:

```javascript
// math.js
export const add = (a, b) => a + b;
export const sub = (a, b) => a - b;

// main.js
import { add, sub } from "./math.js";
```

**Default exports** allow one default export per module:

```javascript
// greet.js
export default function greet(name) {
  return `Hello ${name}`;
}

import greet from "./greet.js";
```

Imports can be renamed with `as`, and all exports can be imported as a namespace:

```javascript
import { add as sum } from "./math.js";
import * as math from "./math.js";
```

---

## 2.3 Client-Side Applications

### 2.3.1 Introduction to React JS

React is a JavaScript library for building user interfaces, maintained by Meta (Facebook) and first released in 2013. It focuses exclusively on the view layer, providing a flexible toolkit for constructing interactive, component-driven interfaces.

![React Principles](/images/unit-2/react-principles.webp)

React is built upon three core principles. **Declarative design** means the developer describes what the UI should look like for a given state, and React determines how to update the DOM efficiently. **Unidirectional data flow** means data flows downward from parent to child components through props, producing predictable application structure. **Component-based architecture** means the UI is constructed from reusable, self-contained components that compose together to form complex interfaces.

### Setup

```bash
# Create a new project
npm create vite@latest

# Follow the prompts: provide a project name, select React, select JavaScript

# Navigate to the project directory
cd project_name

# Install dependencies
npm install

# Start the development server
npm run dev

# Stop the server
CTRL + C
```

React uses JSX (JavaScript XML), a syntax extension that allows writing HTML-like markup within JavaScript. JSX is compiled into `React.createElement()` calls. JSX rules include: every component must return a single parent element (use Fragments `<>...</>` for multiple elements), multi-word attributes use camelCase (`onClick`, `className`), and all elements must be explicitly closed.

```jsx
function Greeting() {
  const name = "Alice";
  return (
    <div className="greeting">
      <h1>Hello, {name}!</h1>
    </div>
  );
}

export default Greeting;
```

### 2.3.2 Traditional Multi-Page Apps vs SPAs

**_Differentiate traditional multi-page apps with single-page apps (SPAs). [2] (2082 Chaitra, Regular - BEI)_**

A **Multi-Page Application (MPA)** sends a new HTTP request to the server for each page, which returns a complete HTML document. Each navigation triggers a full page reload. An MPA is suitable for content-heavy websites, SEO-critical pages, and static content.

A **Single-Page Application (SPA)** loads a single HTML document and dynamically updates content as the user interacts, without full page reloads. JavaScript fetches data from APIs in the background and updates the DOM in place. SPAs are suitable for interactive applications, real-time apps, and dashboard-style interfaces.

| MPA                                    | SPA                                     |
| :------------------------------------- | :-------------------------------------- |
| Full page reload on each navigation    | No page reload, dynamic content updates |
| Server renders complete HTML each time | Client-side rendering via JavaScript    |
| Slower navigation                      | Faster navigation after initial load    |
| Better SEO by default                  | Requires additional SEO setup           |
| Simpler architecture                   | More complex client-side architecture   |

### 2.3.3 React Components and Props

**_What are components in react? Demonstrate how props are passed to react components. [2+3] (2082 Chaitra, Regular - BEI)_**

Components are the fundamental building blocks of a React application. A component is a JavaScript function that returns JSX. Component names must begin with a capital letter.

**Props** (properties) pass data from parent to child components. Props are read-only, and the child cannot modify them:

```jsx
// ProductCard.jsx
export default function ProductCard({ name, price }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Price: Rs. {price}</p>
    </div>
  );
}

// App.jsx
export default function App() {
  return (
    <div>
      <ProductCard name="Acer Predator" price={300000} />
      <ProductCard name="Macbook Air" price={150000} />
    </div>
  );
}
```

**The children prop** contains JSX elements placed between a component's opening and closing tags:

```jsx
// ProductCard.jsx
export default function ProductCard({ name, price, children }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Price: Rs. {price}</p>
      <div>{children}</div>
    </div>
  );
}

// App.jsx
export default function App() {
  return (
    <div>
      <ProductCard name="Acer Predator" price={300000}>
        <p>This is the best laptop for gaming.</p>
      </ProductCard>
    </div>
  );
}
```

**Rendering lists with map():** Each rendered element requires a unique `key` prop:

```jsx
// App.jsx
import ProductCard from "./ProductCard";

export default function App() {
  const laptops = [
    {
      id: 1,
      name: "Acer Predator",
      price: 300000,
      description: "This is the best laptop for gaming.",
    },
    {
      id: 2,
      name: "Macbook Air",
      price: 150000,
      description: "This is the best laptop for students.",
    },
  ];
  return (
    <div>
      {laptops.map((laptop, index) => (
        <ProductCard {...laptop} key={index}>
          <p>{laptop.description}</p>
        </ProductCard>
      ))}
    </div>
  );
}
```

**Styling:**

```css
/* App.css */
.card {
  border: 1px solid black;
  padding: 10px;
  display: inline-block;
  margin-right: 10px;
}
```

```jsx
// App.jsx
import "./App.css";
```

### 2.3.4 State Management and Data Flow

#### useState Hook

Local variables in a component do not persist across re-renders and do not trigger updates. The `useState` hook provides a state variable that persists and a setter function that triggers re-renders:

```jsx
// Counter.jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h3>Count: {count}</h3>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### useEffect Hook

The useEffect hook performs side effects like data fetching, event listeners, and timers. It accepts a callback and an optional dependency array:

| Dependency Array     | When the Effect Runs                                 |
| :------------------- | :--------------------------------------------------- |
| Omitted (no array)   | After every render                                   |
| Empty array `[]`     | Only once, after initial render (mounting)           |
| With values `[a, b]` | After initial render, and whenever `a` or `b` change |

Cleanup functions returned from `useEffect` execute on unmount:

```jsx
useEffect(() => {
  window.addEventListener("resize", handleResize);
  return () => window.removeEventListener("resize", handleResize);
}, []);
```

![React Component Life Cycle](/images/unit-2/comp-life-cycle.webp)

**_Create a react component named counter with title that a) Displays a counter starting at 0. b) Has a button labeled "Increment" to increase the counter by 1. c) Updates the document title to reflect the current counter value whenever it changes. d) Reset counter to 0 after reaching 10. [8] (2082 Chaitra, Regular - BCT)_**

```jsx
import { useState, useEffect } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
    if (count >= 10) {
      setCount(0);
    }
  }, [count]);

  return (
    <div>
      <h3>Count: {count}</h3>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

React enforces one-way data flow. Data flows from parent to child via props. When the state changes, only the affected parts of the component tree re-render. State updates are asynchronous and batched for performance in React 18.

**Rules of Hooks:** Hooks must be called at the top level of the component function, not inside loops, conditions, or nested functions. Hook names must start with `use`. When the new state depends on the previous state, use the functional updater form: `setState(prev => prev + 1)`.

### 2.3.5 Client-Side Routing (React Router)

React Router enables client-side routing in SPAs. It intercepts navigation events and renders the appropriate component without a full page reload.

```bash
npm install react-router-dom
```

Core components include `<BrowserRouter>` (wraps the app, provides routing context), `<Routes>` (renders the first matching route), `<Route>` (maps a URL path to a component), `<Link>` (navigates without page reload), and `useParams()` (extracts dynamic URL parameters).

```jsx
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useParams,
} from "react-router-dom";

function Home() {
  return <h2>Home Page</h2>;
}
function About() {
  return <h2>About Page</h2>;
}
function UserProfile() {
  const { userId } = useParams();
  return <h2>User Profile: {userId}</h2>;
}

export default function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link> | <Link to="/about">About</Link> |{" "}
        <Link to="/user/123">User 123</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/user/:userId" element={<UserProfile />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### 2.3.6 Fetch API: Fetching, Displaying Data, Handling Errors and Loading States

The `useEffect` hook combined with the `fetch` API is the standard pattern for data fetching in React:

```jsx
import { useState, useEffect } from "react";

export default function FetchUsers() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch(
          "https://jsonplaceholder.typicode.com/users",
        );
        if (!response.ok) throw new Error("Failed to fetch users");
        const data = await response.json();
        setUsers(data);
      } catch (err) {
        setError(err.message || "Something went wrong");
      } finally {
        setLoading(false);
      }
    };
    fetchUsers();
  }, []);

  if (loading) return <p>Loading users...</p>;
  if (error) return <p style={{ color: "red" }}>Error: {error}</p>;

  return (
    <div>
      <h2>User List</h2>
      <ul>
        {users.map((user) => (
          <li key={user.id}>
            {user.name} - {user.email}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

The `async` function is defined inside the `useEffect` callback because the callback itself cannot be async. The empty dependency array ensures data is fetched only once on mount. Three state variables manage the data (`users`), loading status (`loading`), and error message (`error`).

### 2.3.7 React vs Angular vs Vue

**_A college wants to develop a Single Page Application (SPA) for course selection using React JS. C. Compare React with Angular and Vue. [Part of 10] (Model Question)_**

_Table: Comparison of React, Angular, and Vue._

| React                                                   | Angular                                                    | Vue                                                 |
| :------------------------------------------------------ | :--------------------------------------------------------- | :-------------------------------------------------- |
| JavaScript UI library                                   | Full-fledged web framework                                 | Progressive JavaScript framework                    |
| Maintained by Meta (Facebook)                           | Maintained by Google                                       | Maintained by Evan You and community                |
| Uses JavaScript and JSX                                 | Uses TypeScript with HTML templates                        | Uses HTML templates with optional JSX               |
| Uses Virtual DOM                                        | Uses Real DOM with incremental compilation                 | Uses Virtual DOM                                    |
| Supports one-way data binding                           | Supports two-way data binding                              | Supports both one-way and two-way data binding      |
| Minimal built-in features (view layer only)             | Comprehensive built-in features (routing, forms, HTTP, DI) | Core library with official companion packages       |
| Has a moderate learning curve                           | Has a steep learning curve                                 | Has a gentle learning curve                         |
| Best for SPAs, mobile apps (React Native), and startups | Best for enterprise applications and large teams           | Best for small-to-medium apps and rapid prototyping |

![React App Architecture](/images/unit-2/React-App-Architecture.webp)
