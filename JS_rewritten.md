# Chapter 2: JavaScript and Client-Side Programming

## 2.1 Introduction to JavaScript

### 2.1.1 Scripting Languages

Scripting refers to the practice of writing programs—commonly called scripts—that automate tasks, manipulate data, or add interactivity to applications. Unlike compiled languages such as C or Java, scripting languages are typically interpreted at runtime: the source code is executed line by line without a prior compilation step. This characteristic makes scripting languages flexible and rapid to develop with, albeit generally slower in raw execution speed.

Prominent scripting languages include JavaScript (web browsers, Node.js), Python (general-purpose automation), Bash/Shell (system administration), and PHP (server-side web development). Two defining characteristics of scripting languages are interpreted execution, where code runs line by line without pre-compilation, and dynamic typing, where variable types are determined at runtime rather than declared explicitly.

### 2.1.2 What Is JavaScript?

JavaScript is a high-level, interpreted programming language that enables interactive web pages. Together with HTML and CSS, it forms the triad of core technologies for the World Wide Web: HTML defines structure, CSS defines presentation, and JavaScript defines behaviour.

Originally designed as a client-side scripting language for web browsers, JavaScript has evolved into a versatile, general-purpose language that runs on numerous platforms.

**Web Development:** JavaScript is used for client-side scripting in web browsers, server-side development with Node.js, Progressive Web Applications (PWAs), and Single Page Applications (SPAs).

**Mobile Development:** Cross-platform mobile applications can be built with React Native, hybrid applications with Cordova or Ionic, and native mobile applications with NativeScript.

**Desktop Applications:** JavaScript powers cross-platform desktop applications through Electron (examples include Visual Studio Code, Discord, and Slack), Windows automation via Windows Script Host, and macOS automation via JXA (JavaScript for Automation).

**Server and Backend:** JavaScript is used to build web servers and APIs with Node.js, serverless functions on platforms such as AWS Lambda, Vercel, and Netlify, and microservices architectures.

**Machine Learning:** TensorFlow.js, developed by Google, is the most prominent JavaScript machine learning library. It enables developers to run pre-trained models in browsers and Node.js, train models directly in JavaScript, convert models from Python TensorFlow to JavaScript, and leverage GPU acceleration through WebGL. Machine learning models can thus run on browsers, servers, mobile applications, and desktop applications.

### 2.1.3 Key Characteristics of JavaScript

The following characteristics distinguish JavaScript from many other programming languages:

- **Dynamic typing** — Variables do not require explicit type declarations; types are inferred at runtime.
- **Interpreted execution** — Code is executed directly by an interpreter without a separate compilation step.
- **Event-driven programming** — Excellent support for handling user interactions and asynchronous events through event listeners and callbacks.
- **Cross-platform compatibility** — Code can run on any device with a JavaScript engine, including browsers, servers (Node.js), mobile applications, and desktop applications.
- **Regular expression support** — Built-in support for pattern matching and text manipulation through regular expressions.
- **Extensive ecosystem** — A massive library and framework ecosystem through npm (Node Package Manager), providing solutions for virtually any development need.
- **Asynchronous programming** — Native support for handling asynchronous operations through callbacks, promises, and `async`/`await` syntax.
- **Automatic memory management** — Built-in garbage collection handles memory allocation and deallocation automatically.

### 2.1.4 Structure of a JavaScript Program

A JavaScript program is composed of several fundamental structural elements:

- **Comments** provide explanatory notes within the source code. They are ignored by the JavaScript interpreter and serve to document the code's purpose, author, or usage.
- **Variables** store data values. JavaScript is loosely typed, so the data type need not be specified when declaring a variable.
- **Functions** are reusable blocks of code that perform a specific task. They may accept parameters and return values.
- **Conditional statements** enable decision-making. The most common conditional constructs are `if`, `else if`, and `else`.
- **Loops** allow a block of code to execute repeatedly. Common loop types include `for`, `while`, and `do...while`.
- **Event handling** responds to user interactions such as button clicks and form submissions. Event handlers are functions that execute in response to these events.
- **Objects and classes** support object-oriented programming, enabling the representation of data and behaviour through structured constructs.
- **Error handling** provides mechanisms for managing runtime errors gracefully using `try...catch` blocks.
- **Modules and imports (ES6)** organise code into reusable, independently maintainable files. Functions, classes, and variables can be exported from one module and imported into another.
- **Execution** occurs when the JavaScript engine processes the code, typically within HTML documents via `<script>` tags or through external JavaScript files linked to HTML.

---

## 2.2 The Need for Client-Side Scripting

Client-side scripting refers to code that executes in the user's web browser rather than on a remote server. JavaScript is the dominant client-side scripting language, and its use addresses several critical requirements in web application development:

- **Interactivity** — Client-side scripts enhance the user experience by making web pages responsive to user actions without requiring a round-trip to the server.
- **Input validation** — Form validation can be performed locally before data is submitted to the server, providing immediate feedback to the user and reducing unnecessary server requests.
- **DOM manipulation** — Scripts can dynamically modify the Document Object Model (DOM), changing the content, structure, and visual presentation of a page in real time.
- **Performance** — By handling tasks locally on the user's device, client-side scripting reduces server load and network latency.
- **Asynchronous communication** — Technologies such as AJAX (Asynchronous JavaScript and XML) enable data exchange with the server without requiring a full page reload.

```javascript
// Example: Modifying page content without a server request
document.getElementById("demo").innerHTML =
  "Content changed without page reload!";
```

_Listing 2.1: Dynamically updating page content using client-side JavaScript._

---

## 2.3 Formatting and Coding Conventions

Consistent coding conventions improve readability, maintainability, and collaboration. The following conventions are widely adopted in the JavaScript community:

- Use camelCase for variable and function names (e.g., `userName`, `calculateTotal`).
- Variable names should begin with a letter, underscore (`_`), or dollar sign (`$`); avoid reserved keywords; and use descriptive, meaningful identifiers.
- Use PascalCase for constructor functions and class names (e.g., `PersonRecord`, `HttpClient`).
- Maintain proper indentation and consistent spacing throughout the codebase.
- Terminate statements with semicolons. While JavaScript's automatic semicolon insertion (ASI) mechanism makes explicit semicolons optional in many cases, their consistent use is considered good practice and prevents subtle parsing ambiguities.
- Use curly braces to delimit code blocks, even for single-statement bodies.
- Include comments to explain non-obvious logic and improve code comprehension.
- Incorporate error handling using `try`/`catch` statements to prevent crashes and manage unexpected runtime conditions gracefully.

```javascript
// Recommended formatting
let userName = "John";
let userAge = 25;

function calculateTotal(price, tax) {
  let total = price + price * tax;
  return total;
}

// Poor formatting (avoid)
let n = "John";
let a = 25;
function calc(p, t) {
  return p + p * t;
}
```

_Listing 2.2: Comparison of well-formatted and poorly formatted JavaScript code._

---

## 2.4 Embedding JavaScript in HTML

JavaScript code can be integrated into an HTML document through three distinct methods, each suited to different scenarios.

### 2.4.1 Inline JavaScript

JavaScript can be written directly within HTML elements using event attributes such as `onclick` and `onload`:

```html
<button onclick="alert('Hello!')">Click me</button>
<body onload="console.log('Page loaded')"></body>
```

_Listing 2.3: Inline JavaScript embedded in HTML event attributes._

Inline scripts are suitable only for trivial functionality. For any non-trivial logic, internal or external scripts are preferred.

### 2.4.2 Internal JavaScript

JavaScript code can be placed within `<script>` tags embedded directly in the HTML document:

```html
<script>
  function myFunction() {
    console.log("Hello from internal script");
  }
  myFunction();
</script>
```

_Listing 2.4: Internal JavaScript placed within a script element._

Scripts are loaded and executed in the order they appear in the HTML document, from top to bottom.

### 2.4.3 External JavaScript Files

JavaScript code can be placed in separate files with the `.js` extension and linked to the HTML document using the `src` attribute of the `<script>` tag:

```html
<script src="script.js"></script>
```

_Listing 2.5: Linking an external JavaScript file._

**Advantages of external JavaScript files:**

- **Modularity** — Code is separated from the document structure, making it easier to manage and maintain.
- **Caching** — The browser can cache external JavaScript files, so returning visitors do not need to re-download unchanged scripts, improving page load performance.
- **Reduced HTML size** — Moving script code to external files reduces the size of the HTML document.

External scripts are the preferred approach for production web applications.

---

## 2.5 JavaScript Modules

### 2.5.1 Module Fundamentals

JavaScript modules (introduced in ES6) allow developers to split code into separate files, promoting reusability, maintainability, and clean project organisation. A module is a JavaScript file that possesses its own scope (variables declared in a module are not global by default), can export variables, functions, or classes, and can import exported members from other modules.

To load a file as a module, the `type="module"` attribute must be specified on the `<script>` tag:

```html
<script type="module" src="script.js"></script>
```

_Listing 2.6: Loading a JavaScript module._

### 2.5.2 Named Exports

Named exports allow a module to export multiple members, each identified by name:

```javascript
// math.js
export const add = (a, b) => a + b;
export const sub = (a, b) => a - b;
```

Importing named exports requires curly braces and the exact export names:

```javascript
import { add, sub } from "./math.js";
console.log(add(2, 3)); // 5
```

_Listing 2.7: Named exports and their corresponding imports._

### 2.5.3 Default Exports

Each module may have at most one default export. Default exports do not require curly braces when imported and can be assigned any name by the importing module:

```javascript
// greet.js
export default function greet(name) {
  return `Hello ${name}`;
}
```

```javascript
import greet from "./greet.js";
console.log(greet("Alice")); // Hello Alice
```

_Listing 2.8: Default export and import._

### 2.5.4 Mixed Exports and Import Variations

A module may combine default and named exports:

```javascript
// user.js
export const role = "admin";

export default function getUser() {
  return { name: "Alice", role };
}
```

```javascript
import getUser, { role } from "./user.js";
```

_Listing 2.9: A module with both default and named exports._

Imports can be renamed using the `as` keyword to avoid naming conflicts:

```javascript
import { add as sum } from "./math.js";
```

All exports from a module can be imported as a single namespace object:

```javascript
import * as math from "./math.js";
math.add(2, 3);
```

_Listing 2.10: Importing all exports as a namespace._

### 2.5.5 Benefits of Modules

The module system provides several important advantages:

- **Code reusability** — Shared logic can be written once and imported wherever needed.
- **Avoidance of global pollution** — Module-scoped variables do not leak into the global namespace.
- **Improved project structure** — Code is organised into cohesive, single-responsibility files.
- **Easier testing and maintenance** — Modules can be tested in isolation and updated independently.

---

## 2.6 The NoScript Element

The `<noscript>` element provides fallback content that is displayed only when JavaScript is disabled in the user's browser or when the browser does not support scripting. This is essential for graceful degradation:

```html
<!DOCTYPE html>
<html>
  <body>
    <script>
      document.write("JavaScript is enabled!");
    </script>

    <noscript>
      <p>
        JavaScript is disabled in your browser. Please enable it for full
        functionality.
      </p>
    </noscript>
  </body>
</html>
```

_Listing 2.11: Using the noscript element to provide fallback content._

---

## 2.7 Comments

Comments are annotations within the source code that are ignored by the JavaScript interpreter during execution. They serve to document code intent, provide explanations, and improve readability for other developers (and for the original author at a later date).

JavaScript supports two comment styles:

```javascript
// Single-line comment
let x = 5; // End-of-line comment

/*
  Multi-line comment
  This spans multiple lines
*/
let y = 10;
```

_Listing 2.12: Single-line and multi-line comment syntax._

---

## 2.8 Fundamental Language Constructs

### 2.8.1 Data Types

JavaScript data types are classified into two categories: primitive types and composite (reference) types.

**Primitive Data Types**

Primitive types are immutable values stored directly in memory:

- **Number** — Represents both integer and floating-point numeric values (e.g., `42`, `3.14`).
- **String** — Represents textual data, enclosed in single quotes (`' '`), double quotes (`" "`), or backticks (`` ` ` ``).
- **Boolean** — Represents a logical value: `true` or `false`.
- **Undefined** — Indicates that a variable has been declared but has not been assigned a value.
- **Null** — Represents the intentional absence of any object or value.
- **Symbol (ES6)** — Represents a unique, immutable identifier, commonly used as object property keys to avoid naming collisions.

**Composite (Reference) Data Types**

Composite types are objects stored as references in memory:

- **Object** — A collection of key-value pairs, where values may be of any data type, including other objects.
- **Array** — An ordered, indexed collection of values. Array indices begin at 0.
- **Function** — A callable object that encapsulates a block of code designed to perform a specific task. Functions can be assigned to variables, passed as arguments, and have properties attached to them.

```javascript
// Primitive types
let num = 42; // Number
let greeting = "Hello, World!"; // String
let isActive = true; // Boolean
let unassigned; // Undefined
let emptyValue = null; // Null
let uniqueKey = Symbol("key"); // Symbol

// Composite types
let person = { name: "John", age: 30 }; // Object
let arr = [1, 2, 3, 4, 5]; // Array
function add(a, b) {
  return a + b;
} // Function
```

_Listing 2.13: Examples of primitive and composite data types._

**Symbols in Practice:** Symbols are unique identifiers that are not enumerable by `Object.keys()` or `for...in` loops. They are accessed using bracket notation with the symbol reference. The `Object.getOwnPropertySymbols()` method retrieves all symbol-keyed properties of an object:

```javascript
const email = Symbol("Email");

const employee = {
  name: "Alice",
  age: 30,
  [email]: "alice@example.com",
};

console.log(Object.keys(employee)); // ["name", "age"]
console.log(employee[email]); // "alice@example.com"
console.log(Object.getOwnPropertySymbols(employee)); // [Symbol(Email)]
```

_Listing 2.14: Using symbols as non-enumerable object property keys._

**Functions as Constructors:** Functions can serve as constructors when invoked with the `new` keyword, creating new object instances. The `this` keyword within the constructor refers to the newly created object:

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
  this.greet = function () {
    return `Hi, I am ${this.name}`;
  };
}

const john = new Person("John", 30);
console.log(john.greet()); // Hi, I am John
```

_Listing 2.15: Using a function as a constructor._

The ES6 `class` syntax provides a clearer, more structured alternative:

```javascript
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    return `Hello, my name is ${this.name} and I am ${this.age} years old.`;
  }
}

const alice = new Person("Alice", 25);
console.log(alice.greet());
```

_Listing 2.16: ES6 class declaration with constructor and method._

### 2.8.2 Statements, Expressions, and Keywords

A clear understanding of the distinction between statements and expressions is fundamental to reading and writing JavaScript effectively.

- A **statement** is a syntactic unit that performs an action. Examples include variable declarations, conditional branches, loops, and function declarations.
- An **expression** is a syntactic unit that evaluates to a value. Expressions can appear wherever a value is expected—on the right-hand side of an assignment, within function arguments, or as operands.
- **Keywords** are reserved words with predefined meanings in the language (e.g., `let`, `const`, `if`, `for`, `return`, `function`, `class`).
- A **block** is a sequence of statements enclosed within curly braces `{}`.

```javascript
// Declaration statements
let x;
let y = 5;

// Assignment statement
x = 10;

// Conditional statement
if (x > y) {
  console.log("x is greater than y");
} else if (x === y) {
  console.log("x is equal to y");
} else {
  console.log("x is less than y");
}

// Ternary expression
let age = 16;
let isAdult = age >= 18 ? "Yes" : "No";
```

_Listing 2.17: Examples of statements and expressions._

**Error handling** uses the `try...catch...finally` statement. The `try` block contains code that might throw an error, the `catch` block handles the error, and the optional `finally` block executes regardless of whether an error occurred:

```javascript
try {
  let result = riskyOperation();
  console.log(result);
} catch (error) {
  console.log("An error occurred", error);
  if (error instanceof ReferenceError) {
    throw new Error("Reference Error");
  }
} finally {
  console.log("This will always run");
}
```

_Listing 2.18: Error handling with try, catch, and finally._

**Destructuring expressions** (ES6) provide a concise syntax for extracting values from arrays and properties from objects into distinct variables:

```javascript
let numbers = [1, 2, 3, 4, 5];
let [first, second] = numbers; // first = 1, second = 2

let person = { firstName: "John", age: 30 };
let { firstName, age } = person; // firstName = "John", age = 30
```

_Listing 2.19: Array and object destructuring._

### 2.8.3 Variable Declarations: var, let, and const

JavaScript provides three keywords for declaring variables: `var`, `let`, and `const`. Understanding their differences is essential for writing correct and predictable code.

**`var`** declares a function-scoped (or globally-scoped) variable. Variables declared with `var` can be redeclared within the same scope without error, and they are not confined to block scope (i.e., a `var` declared inside a `for` loop is accessible outside the loop). This behaviour is a historical artefact and is generally considered undesirable.

**`let`** (introduced in ES6) declares a block-scoped variable. Unlike `var`, a variable declared with `let` cannot be redeclared within the same scope, and it is confined to the enclosing block (`{}`). This is the preferred keyword for mutable variables.

**`const`** (introduced in ES6) declares a block-scoped, read-only reference. The variable must be initialised at the time of declaration, and its binding cannot be reassigned. However, if the value is an object or array, the contents of that object or array can still be mutated.

_Table 2.1: Comparison of var, let, and const._

| Feature       | `var`                            | `let`                    | `const`                  |
| :------------ | :------------------------------- | :----------------------- | :----------------------- |
| Scope         | Function / global                | Block                    | Block                    |
| Redeclaration | Allowed                          | Not allowed              | Not allowed              |
| Reassignment  | Allowed                          | Allowed                  | Not allowed              |
| Hoisting      | Yes (initialised as `undefined`) | Yes (temporal dead zone) | Yes (temporal dead zone) |
| Introduced in | ES1                              | ES6                      | ES6                      |

```javascript
// var allows redeclaration (undesirable)
var name = "Alice";
var name = "Bob"; // No error

// let does not allow redeclaration
let surname = "Smith";
// let surname = "Jones"; // SyntaxError

// const prevents reassignment but allows mutation of contents
const fruits = ["apple", "banana"];
fruits.push("cherry"); // Allowed — mutating the array
// fruits = ["grape"];    // TypeError — reassigning the binding

// var is not scoped within block
// block means within curly braces like of for loops
var gods = ["ram", "laxman", "krishna"];
var weapons = ["bow", "arrow", "sudarsan"];

for (var item of gods) {
  // make it let
  console.log(item);
  for (var item of weapons) {
    // make it let
    //
  }
  console.log(item);
}
```

_Listing 2.20: Behaviour differences among var, let, and const._

> **Recommendation:** Use `const` by default. Use `let` only when the variable's value must change. Avoid `var` in modern JavaScript.

---

## 2.9 Operators

Operators are special symbols or keywords that perform operations on operands. Operands may be variables, literal values, or expressions. JavaScript provides several categories of operators.

### 2.9.1 Arithmetic Operators

Arithmetic operators perform mathematical calculations on numeric operands.

_Table 2.2: Arithmetic operators._

| Operator | Operation      | Example   | Result  |
| :------- | :------------- | :-------- | :------ |
| `+`      | Addition       | `10 + 3`  | `13`    |
| `-`      | Subtraction    | `10 - 3`  | `7`     |
| `*`      | Multiplication | `10 * 3`  | `30`    |
| `/`      | Division       | `10 / 3`  | `3.33…` |
| `%`      | Modulus        | `10 % 3`  | `1`     |
| `**`     | Exponentiation | `10 ** 3` | `1000`  |

```javascript
let a = 10,
  b = 3;

console.log(a + b); // 13
console.log(a - b); // 7
console.log(a * b); // 30
console.log(a / b); // 3.333...
console.log(a % b); // 1
console.log(a ** b); // 1000
```

_Listing 2.21: Arithmetic operator examples._

### 2.9.2 Assignment Operators

Assignment operators assign values to variables, often combining assignment with an arithmetic operation.

_Table 2.3: Assignment operators._

| Operator | Equivalent To | Example             |
| :------- | :------------ | :------------------ |
| `=`      | —             | `x = 5`             |
| `+=`     | `x = x + n`   | `x += 3` → `x = 8`  |
| `-=`     | `x = x - n`   | `x -= 2` → `x = 6`  |
| `*=`     | `x = x * n`   | `x *= 4` → `x = 24` |
| `/=`     | `x = x / n`   | `x /= 3` → `x = 8`  |

### 2.9.3 Comparison Operators

Comparison operators compare two values and return a Boolean result. A critical distinction exists between abstract equality (`==`), which performs type coercion before comparison, and strict equality (`===`), which requires both value and type to match.

_Table 2.4: Comparison operators._

| Operator | Description                 | Example     | Result  |
| :------- | :-------------------------- | :---------- | :------ |
| `==`     | Abstract equality (coerces) | `5 == "5"`  | `true`  |
| `===`    | Strict equality             | `5 === "5"` | `false` |
| `!=`     | Abstract inequality         | `5 != "5"`  | `false` |
| `!==`    | Strict inequality           | `5 !== "5"` | `true`  |
| `>`      | Greater than                | `5 > 3`     | `true`  |
| `<=`     | Less than or equal to       | `5 <= 5`    | `true`  |

```javascript
let num1 = 5,
  num2 = "5";

console.log(num1 == num2); // true  (type coercion)
console.log(num1 === num2); // false (strict comparison)
console.log(num1 != num2); // false
console.log(num1 !== num2); // true
```

_Listing 2.22: Abstract versus strict comparison._

> **Recommendation:** Always use strict equality (`===` and `!==`) to avoid unexpected type coercion.

### 2.9.4 Logical Operators

Logical operators combine or invert Boolean values.

_Table 2.5: Logical operators._

| Operator | Name        | Description                                    | Example           | Result  |
| :------- | :---------- | :--------------------------------------------- | :---------------- | :------ |
| `&&`     | Logical AND | Returns `true` only if both operands are true  | `true && false`   | `false` |
| `\|\|`   | Logical OR  | Returns `true` if at least one operand is true | `true \|\| false` | `true`  |
| `!`      | Logical NOT | Inverts the Boolean value                      | `!true`           | `false` |

### 2.9.5 The typeof Operator

The `typeof` operator returns a string indicating the type of its operand:

```javascript
let a = 1;
console.log(typeof a); // "number"
console.log(typeof "hello"); // "string"
console.log(typeof true); // "boolean"
console.log(typeof undefined); // "undefined"
console.log(typeof null); // "object" (historical anomaly)
```

_Listing 2.23: Using the typeof operator._

> Note: `typeof null` returns `"object"` due to a well-known historical bug in the language specification. This behaviour is preserved for backward compatibility.

### 2.9.6 The Spread Operator

The spread operator (`...`), introduced in ES6, expands an iterable (such as an array or string) into individual elements. It is used extensively for array and object manipulation.

**Array operations:**

```javascript
// Shallow copy of an array
const original = [1, 2, 3];
const copy = [...original];

// Concatenating arrays
const array1 = [1, 2, 3];
const array2 = [4, 5, 6];
const combined = [...array1, ...array2]; // [1, 2, 3, 4, 5, 6]

// Inserting elements
const extended = [0, ...original, 4]; // [0, 1, 2, 3, 4]
```

_Listing 2.24: Spread operator with arrays._

**Object operations:**

```javascript
// Shallow copy of an object
const person = { name: "Ram", age: 24 };
const personCopy = { ...person };

// Merging objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const merged = { ...obj1, ...obj2 }; // { a: 1, b: 2, c: 3, d: 4 }

// Extending an object with additional properties
const extended = { ...person, address: "Lalitpur", isActive: true };
```

_Listing 2.25: Spread operator with objects._

**Function arguments with spread operator:** The spread operator can also be used to pass array elements as individual arguments to a function:

```javascript
const numbers = [1, 2, 3];
const sum = (a, b, c) => a + b + c;
console.log(sum(...numbers)); // 6
```

_Listing 2.26: Using the spread operator to pass function arguments._

> The spread operator performs a **shallow copy**. Nested objects and arrays within the copied structure still share references with the original. For deep cloning, use `structuredClone()` or a utility library.

**Rest parameters:** The rest parameter syntax (`...args`) uses the same `...` notation but serves the inverse purpose: it collects an indefinite number of function arguments into an array. This is the modern replacement for the legacy `arguments` object:

```javascript
function sum(...numbers) {
  let total = 0;
  for (let num of numbers) {
    total += num;
  }
  return total;
}

console.log(sum(1, 2)); // 3
console.log(sum(1, 3, 4)); // 8
console.log(sum(10, 20, 30)); // 60
```

_Listing 2.27: Rest parameters for variadic functions._

---

## 2.10 Control Structures

Control structures govern the flow of execution in a program. JavaScript provides conditional statements for branching and loop statements for repetition.

### 2.10.1 The if-else Statement

The `if` statement evaluates a condition and executes the associated block if the condition is truthy. Optional `else if` and `else` clauses handle alternative conditions:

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

_Listing 2.28: if-else conditional branching._

### 2.10.2 The switch Statement

The `switch` statement compares an expression against multiple `case` values using strict equality. The `break` statement prevents fall-through to subsequent cases. A `default` case handles unmatched values:

```javascript
let day = 3;
let dayName;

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

console.log(dayName); // Wednesday
```

_Listing 2.29: Switch statement with multiple cases._

### 2.10.3 Loops

**The for loop** executes a block a predetermined number of times, controlled by an initialiser, a condition, and an update expression:

```javascript
for (let i = 1; i <= 5; i++) {
  console.log("Count: " + i);
}

let colors = ["red", "green", "blue"];
for (let i = 0; i < colors.length; i++) {
  console.log(colors[i]);
}
```

_Listing 2.30: The for loop._

**The while loop** executes a block as long as its condition remains truthy. The condition is evaluated before each iteration:

```javascript
let count = 1;
while (count <= 3) {
  console.log("While loop count: " + count);
  count++;
}
```

_Listing 2.31: The while loop._

**The do-while loop** is similar to the `while` loop, except that the condition is evaluated after each iteration, guaranteeing at least one execution:

```javascript
let num = 1;
do {
  console.log("Do-while count: " + num);
  num++;
} while (num <= 3);
```

_Listing 2.32: The do-while loop._

---

## 2.11 Arrays and Iteration

### 2.11.1 Array Creation and Manipulation

An array is an ordered, indexed collection of values. Arrays in JavaScript are dynamic—they can grow and shrink, and they may contain values of mixed types:

```javascript
let fruits = ["apple", "banana", "orange"];
let numbers = [1, 2, 3, 4, 5];
let mixed = ["text", 42, true, null];
```

_Listing 2.33: Array creation with different value types._

_Table 2.6: Common array manipulation methods._

| Method                       | Description                                   |
| :--------------------------- | :-------------------------------------------- |
| `push(element)`              | Adds an element to the end of the array       |
| `pop()`                      | Removes and returns the last element          |
| `unshift(element)`           | Adds an element to the beginning of the array |
| `shift()`                    | Removes and returns the first element         |
| `splice(start, deleteCount)` | Removes elements starting at the given index  |
| `length`                     | Property returning the number of elements     |

```javascript
fruits.push("grape"); // Add to end
fruits.unshift("mango"); // Add to beginning
let removed = fruits.pop(); // Remove from end
fruits.shift(); // Remove from beginning
fruits.splice(1, 1); // Remove one element at index 1
```

_Listing 2.34: Array manipulation methods._

### 2.11.2 Iteration Methods

JavaScript provides several mechanisms for iterating over arrays.

**The forEach method** executes a provided function once for each array element:

```javascript
let animals = ["cat", "dog", "bird"];

animals.forEach(function (animal, index) {
  console.log(index + ": " + animal);
});

// Arrow function version
animals.forEach((animal, index) => {
  console.log(`${index}: ${animal}`);
});
```

_Listing 2.35: Array iteration with forEach._

**The for...in loop** iterates over the enumerable property keys (indices) of an object or array:

```javascript
for (let index in animals) {
  console.log(index + ": " + animals[index]);
}
```

**The for...of loop** (ES6) iterates directly over the values of an iterable:

```javascript
for (let animal of animals) {
  console.log(animal);
}
```

_Listing 2.36: for...in and for...of loop comparison._

> **Recommendation:** For arrays, prefer `for...of` or `forEach` over `for...in`. The `for...in` loop iterates over all enumerable properties, including inherited ones, which can produce unexpected results with arrays.

**Example: Finding the smallest and largest elements in an array.**

```javascript
const numbers = [15, 3, 22, 7, 8, 19, 27, 4, 1, 12];

let smallest = numbers[0];
let largest = numbers[0];

for (let i = 1; i < numbers.length; i++) {
  if (numbers[i] < smallest) smallest = numbers[i];
  if (numbers[i] > largest) largest = numbers[i];
}

console.log("Smallest:", smallest); // 1
console.log("Largest:", largest); // 27
```

_Listing 2.37: Finding minimum and maximum values using a loop._

Alternatively, the `Math.min()` and `Math.max()` functions can be used with the spread operator:

```javascript
const smallest = Math.min(...numbers);
const largest = Math.max(...numbers);
```

_Listing 2.38: Finding minimum and maximum values using Math functions._

---

## 2.12 Functions

Functions are one of the fundamental building blocks of JavaScript. A function is a reusable block of code that performs a specific task, optionally accepts input (parameters), and optionally produces output (a return value).

### 2.12.1 Function Declarations

A function declaration defines a named function using the `function` keyword:

```javascript
function greet(name) {
  return "Hello, " + name + "!";
}

let message = greet("John");
console.log(message); // Hello, John!
```

_Listing 2.39: Function declaration and invocation._

Function declarations are hoisted, meaning they can be called before their definition appears in the source code.

### 2.12.2 Function Expressions

A function expression assigns an (optionally anonymous) function to a variable:

```javascript
let multiply = function (a, b) {
  return a * b;
};

console.log(multiply(4, 5)); // 20
```

_Listing 2.40: Function expression._

Function expressions are not hoisted — they cannot be called before the variable assignment is executed.

### 2.12.3 Arrow Functions

Arrow functions (introduced in ES6) provide a concise syntax for writing function expressions:

```javascript
let add = (a, b) => a + b;
let square = (x) => x * x;

console.log(add(3, 4)); // 7
console.log(square(5)); // 25
```

_Listing 2.41: Arrow function syntax._

When the function body contains a single expression, the curly braces and `return` keyword can be omitted (implicit return). For multi-line bodies, curly braces and an explicit `return` are required.

### 2.12.4 Default Parameters

Default parameter values (ES6) allow functions to use fallback values when arguments are not provided:

```javascript
function introduce(name = "Guest", age = 0) {
  return `Hi, I'm ${name} and I'm ${age} years old.`;
}

console.log(introduce()); // Hi, I'm Guest and I'm 0 years old.
console.log(introduce("Alice", 25)); // Hi, I'm Alice and I'm 25 years old.
```

_Listing 2.42: Function with default parameter values._

### 2.12.5 Anonymous Functions

An anonymous function is a function without a name. Anonymous functions are commonly used as callback arguments or Immediately Invoked Function Expressions (IIFEs):

```html
<button onclick="(function(){console.log('button clicked');})();">Click</button>
```

_Listing 2.43: Inline anonymous function as an IIFE._

### 2.12.6 Differences Between Regular Functions and Arrow Functions

While arrow functions provide syntactic convenience, they differ from regular functions in several important respects:

_Table 2.7: Comparison of regular functions and arrow functions._

| Feature            | Regular Function                                   | Arrow Function                               |
| :----------------- | :------------------------------------------------- | :------------------------------------------- |
| Syntax             | `function name() {}`                               | `const name = () => {}`                      |
| `this` binding     | Dynamic — determined by how the function is called | Lexical — inherited from the enclosing scope |
| `arguments` object | Available                                          | Not available (use rest parameters)          |
| Constructor usage  | Can be used with `new`                             | Cannot be used with `new`                    |
| Hoisting           | Declarations are hoisted                           | Not hoisted (variable binding rules apply)   |

```javascript
// Regular function: `this` refers to the calling object
const obj1 = {
  value: 10,
  getValue: function () {
    console.log(this.value); // 10
  },
};
obj1.getValue();

// Arrow function: `this` is inherited from the enclosing scope
const obj2 = {
  value: 10,
  getValue: () => {
    console.log(this.value); // undefined (outer scope's `this`)
  },
};
obj2.getValue();
```

_Listing 2.44: Demonstrating the difference in `this` binding._

> **Hoisting behaviour:** Function declarations are hoisted, allowing them to be called before their definition. Function expressions and arrow functions assigned to variables are not hoisted:

```javascript
sayHello("Alice"); // Works — function declaration is hoisted

function sayHello(name) {
  console.log("Hello, " + name + "!");
}

// sayHi("Alice"); // ReferenceError — not hoisted
const sayHi = (name) => {
  console.log("Hello, " + name + "!");
};
sayHi("Alice"); // Works — called after declaration
```

_Listing 2.45: Hoisting behaviour of function declarations versus expressions._

**Example: Factorial using an arrow function:**

```javascript
const factorial = (n) => {
  if (n < 0) return "Invalid input";
  let result = 1;
  for (let i = 2; i <= n; i++) {
    result *= i;
  }
  return result;
};

console.log(`Factorial of 5 is ${factorial(5)}`); // Factorial of 5 is 120
```

_Listing 2.46: Calculating factorial using an arrow function._

---

## 2.13 Objects

### 2.13.1 Classes and Access Modifiers

ES6 introduced the `class` syntax as syntactic sugar over JavaScript's prototype-based inheritance. Classes provide a clear, structured way to define object blueprints with constructors, methods, and access control.

JavaScript supports three levels of property accessibility:

- **Public** properties are accessible from anywhere.
- **Protected** properties are indicated by an underscore prefix (`_property`) as a naming convention. They remain technically accessible but signal to other developers that direct access is discouraged.
- **Private** properties (ES2022) use the hash prefix (`#property`) and are truly inaccessible from outside the class.

```javascript
class Vehicle {
  color; // Public
  _engine; // "Protected" by convention
  #serialNumber; // Private (truly private)

  constructor(color, engine) {
    this.color = color;
    this._engine = engine;
    this.#serialNumber = Math.random().toString(36);
  }

  _startEngine() {
    console.log(`${this._engine} engine starting...`);
  }

  showDetails() {
    console.log(`${this.#serialNumber}: ${this.color} vehicle ready`);
  }
}

class Car extends Vehicle {
  constructor(color, engine, doors) {
    super(color, engine);
    this.doors = doors;
  }

  start() {
    this._startEngine(); // Accessible (convention-based protection)
    // this.#serialNumber;     // SyntaxError (truly private)
    super.showDetails();
  }
}

const car = new Car("red", "V6", 4);
car.start();
```

_Listing 2.47: Class hierarchy with public, protected, and private members._

### 2.13.2 Ways to Create Objects

JavaScript provides multiple mechanisms for creating objects.

**Object literal notation** is the most common and concise method:

```javascript
const person = {
  name: "Ram",
  age: 23,
  address: {
    district: "Lalitpur",
    country: "Nepal",
  },
  greet: function () {
    return `Hello, I am ${this.name}`;
  },
};
```

_Listing 2.48: Creating an object using literal notation._

**Constructor functions** use the `new` keyword to create object instances:

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
}

const person2 = new Person("Ram", 50);
```

_Listing 2.49: Creating an object using a constructor function._

**The Object constructor** creates an object from a plain object passed as argument:

```javascript
const person3 = new Object({
  name: "Alice",
  surname: "Smith",
  age: 25,
});
```

_Listing 2.50: Creating an object using the Object constructor._

**Property access** can use either dot notation (`person.name`) or bracket notation (`person["name"]`). Properties can be added or removed dynamically:

```javascript
person.isAlive = true; // Add property
person["isDead"] = false; // Add property using bracket notation
delete person.isAlive; // Remove property
```

_Listing 2.51: Dynamic property manipulation._

---

## 2.14 Built-in Objects

JavaScript provides several built-in objects with methods and properties for common data manipulation tasks.

### 2.14.1 The String Object

Strings in JavaScript are primitive values, but they are automatically wrapped in `String` objects when methods are called on them.

_Table 2.8: Common String methods._

| Method                              | Description                                           |
| :---------------------------------- | :---------------------------------------------------- |
| `length`                            | Property returning the number of characters           |
| `charAt(index)`                     | Returns the character at the specified index          |
| `includes(substr, start)`           | Returns `true` if the string contains the substring   |
| `indexOf(substr)`                   | Returns the first index of the substring, or `-1`     |
| `lastIndexOf(substr)`               | Returns the last index of the substring, or `-1`      |
| `slice(start, end)`                 | Extracts a section (supports negative indices)        |
| `substring(start, end)`             | Extracts a section (swaps arguments if `start > end`) |
| `split(separator)`                  | Splits the string into an array                       |
| `toUpperCase()`                     | Returns the string in uppercase                       |
| `toLowerCase()`                     | Returns the string in lowercase                       |
| `trim()`                            | Removes whitespace from both ends                     |
| `replace(search, replacement)`      | Replaces the first occurrence                         |
| `startsWith(prefix)`                | Returns `true` if the string starts with the prefix   |
| `endsWith(suffix)`                  | Returns `true` if the string ends with the suffix     |
| `concat(...strings)`                | Concatenates strings                                  |
| `padStart(targetLength, padString)` | Pads the start to reach the target length             |
| `padEnd(targetLength, padString)`   | Pads the end to reach the target length               |

```javascript
let str = "Hello, World!   ";

console.log(str.length); // 16
console.log(str.includes("World")); // true
console.log(str.indexOf("World")); // 7
console.log(str.slice(7, 12)); // "World"
console.log(str.toUpperCase()); // "HELLO, WORLD!   "
console.log(str.trim()); // "Hello, World!"
console.log(str.replace("World", "JavaScript")); // "Hello, JavaScript!   "
console.log(str.startsWith("Hello")); // true
console.log(str.concat(" Welcome to JavaScript!"));
// "Hello, World!   Welcome to JavaScript!"

let num = "2";
console.log(num.padStart(3, "0")); // "002"
```

_Listing 2.52: String method examples._

> All string methods return new strings; they do not modify the original string, since strings are immutable in JavaScript.

### 2.14.2 The Number Object

The `Number` object provides methods and constants for working with numeric values.

**Type conversion** using the `Number()` function:

```javascript
console.log(Number("42")); // 42
console.log(Number(true)); // 1
console.log(Number(false)); // 0
console.log(Number(null)); // 0
console.log(Number("hello")); // NaN
console.log(Number(undefined)); // NaN
```

_Listing 2.53: Type conversion using the Number function._

**Numeric constants:**

_Table 2.9: Number object constants._

| Constant                   | Value          |
| :------------------------- | :------------- |
| `Number.MAX_VALUE`         | ~1.798 × 10³⁰⁸ |
| `Number.MIN_VALUE`         | ~5 × 10⁻³²⁴    |
| `Number.POSITIVE_INFINITY` | `Infinity`     |
| `Number.NEGATIVE_INFINITY` | `-Infinity`    |
| `Number.NaN`               | `NaN`          |

**Validation and parsing methods:**

_Table 2.10: Number validation and parsing methods._

| Method                   | Description                                         |
| :----------------------- | :-------------------------------------------------- |
| `Number.isFinite(val)`   | Returns `true` if the value is a finite number      |
| `Number.isInteger(val)`  | Returns `true` if the value is an integer           |
| `Number.isNaN(val)`      | Returns `true` if the value is `NaN`                |
| `Number.parseFloat(str)` | Parses a string and returns a floating-point number |
| `Number.parseInt(str)`   | Parses a string and returns an integer              |

**Formatting methods:**

```javascript
let num = 123.456;
console.log(num.toFixed(2)); // "123.46"  (rounds to 2 decimal places)
console.log(num.toPrecision(4)); // "123.5"   (4 significant digits)
```

_Listing 2.54: Number formatting methods._

### 2.14.3 NaN (Not a Number)

`NaN` is a special numeric value that indicates the result of an undefined or unrepresentable mathematical operation. Despite its name, `typeof NaN` returns `"number"`, which is a well-known anomaly in the language specification.

**Common causes of NaN:**

```javascript
console.log(0 / 0); // NaN
console.log("hello" - 5); // NaN
console.log(parseInt("abc")); // NaN
console.log(typeof NaN); // "number"
```

_Listing 2.55: Operations that produce NaN._

**Detecting NaN:** The `Number.isNaN()` method is the way to check for `NaN`:

```javascript
console.log(Number.isNaN(NaN)); // true
console.log(Number.isNaN("hello")); // false (the string is not NaN)
```

_Listing 2.56: Checking for NaN using Number.isNaN._

---

### 2.14.4 The Math Object

The `Math` object provides mathematical constants and functions. Unlike other built-in objects, `Math` is not a constructor — all its properties and methods are static and accessed directly (e.g., `Math.PI`, `Math.round()`).

_Table 2.11: Common Math constants and methods._

| Property / Method | Description                                       | Example             | Result    |
| :---------------- | :------------------------------------------------ | :------------------ | :-------- |
| `Math.PI`         | The ratio of a circle's circumference to diameter | `Math.PI`           | `3.1416…` |
| `Math.E`          | Euler's number                                    | `Math.E`            | `2.7183…` |
| `Math.abs(x)`     | Returns the absolute value                        | `Math.abs(-5)`      | `5`       |
| `Math.round(x)`   | Rounds to the nearest integer                     | `Math.round(4.7)`   | `5`       |
| `Math.floor(x)`   | Rounds down to the nearest integer                | `Math.floor(4.7)`   | `4`       |
| `Math.ceil(x)`    | Rounds up to the nearest integer                  | `Math.ceil(4.2)`    | `5`       |
| `Math.max(…vals)` | Returns the largest value                         | `Math.max(1, 3, 2)` | `3`       |
| `Math.min(…vals)` | Returns the smallest value                        | `Math.min(1, 3, 2)` | `1`       |
| `Math.random()`   | Returns a pseudo-random number in [0, 1)          | `Math.random()`     | `0.xxx…`  |
| `Math.sqrt(x)`    | Returns the square root                           | `Math.sqrt(25)`     | `5`       |
| `Math.pow(b, e)`  | Returns base raised to exponent                   | `Math.pow(2, 3)`    | `8`       |
| `Math.sign(x)`    | Returns -1, 0, or 1 indicating the sign           | `Math.sign(-5)`     | `-1`      |

## 2.15 Date Objects

The `Date` object represents a single moment in time and provides methods for creating, reading, and manipulating dates and times.

### 2.15.1 Creating Date Objects

Date objects can be created in several ways:

```javascript
let now = new Date(); // Current date and time
let specificDate = new Date(2024, 0, 15); // January 15, 2024 (months are 0-indexed)
let fromString = new Date("2024-01-15"); // From ISO date string
```

_Listing 2.57: Creating Date objects._

> Note: Month values are zero-indexed in JavaScript — January is `0`, February is `1`, and so on through December (`11`).

### 2.15.2 Getting and Setting Date Components

_Table 2.12: Date getter and setter methods._

| Getter Method   | Description                  | Setter Method    |
| :-------------- | :--------------------------- | :--------------- |
| `getFullYear()` | Four-digit year              | `setFullYear(y)` |
| `getMonth()`    | Month (0–11)                 | `setMonth(m)`    |
| `getDate()`     | Day of the month (1–31)      | `setDate(d)`     |
| `getDay()`      | Day of the week (0–6, Sun=0) | —                |
| `getHours()`    | Hours (0–23)                 | `setHours(h)`    |
| `getMinutes()`  | Minutes (0–59)               | `setMinutes(m)`  |
| `getSeconds()`  | Seconds (0–59)               | `setSeconds(s)`  |

```javascript
let now = new Date();

// Getting components
console.log(now.getFullYear()); // Current year
console.log(now.getMonth()); // Month (0-11)
console.log(now.getDate()); // Day of month
console.log(now.getDay()); // Day of week (0-6)
console.log(now.getHours()); // Hours
console.log(now.getMinutes()); // Minutes

// Setting components
now.setFullYear(2025);
now.setMonth(11); // December
now.setDate(25);

// Formatting
console.log(now.toDateString()); // e.g., "Thu Dec 25 2025"
console.log(now.toTimeString()); // e.g., "10:30:00 GMT+0545"
```

_Listing 2.58: Getting and setting Date components._

### 2.15.3 Practical Example: Live Clock

The following example displays a continuously updating clock on a web page in HH:MM:SS format, using `setInterval` to update the display every second:

```html
<html>
  <head>
    <title>Live Clock</title>
    <style>
      #clock {
        text-align: center;
        margin-top: 100px;
      }
    </style>
  </head>
  <body>
    <h3 id="clock">--:--:--</h3>

    <script>
      function updateClock() {
        const now = new Date();
        let hours = now.getHours().toString().padStart(2, "0");
        let minutes = now.getMinutes().toString().padStart(2, "0");
        let seconds = now.getSeconds().toString().padStart(2, "0");

        const timeString = `${hours}:${minutes}:${seconds}`;
        document.getElementById("clock").textContent = timeString;
      }

      updateClock();
      setInterval(updateClock, 1000);
    </script>
  </body>
</html>
```

_Listing 2.59: A live clock using Date and setInterval._

---

## 2.16 Interacting with the Browser

JavaScript provides access to the browser environment through several built-in objects that are properties of the global `window` object. These objects enable scripts to interact with the browser window, the user's screen, and the browsing context.

### 2.16.1 The Window Object

The `window` object is the global object in browser-based JavaScript. All global variables, functions, and objects are properties of `window`. It provides properties for window dimensions, the current URL, and methods for user interaction and navigation.

```javascript
// Window dimension properties
console.log(window.innerWidth); // Browser viewport width
console.log(window.innerHeight); // Browser viewport height
console.log(window.location.href); // Current page URL

// User interaction methods
window.alert("This is an alert!");
let userResponse = window.confirm("Do you want to continue?");
let userInput = window.prompt("Enter your name:");

// Navigation
window.open("https://example.com", "_blank"); // Open new window/tab
window.location.href = "https://example.com"; // Navigate current window
```

_Listing 2.60: Window object properties and methods._

**Window events:** The `window` object emits events that scripts can listen for using `addEventListener`:

```javascript
// Resize event
window.addEventListener("resize", () => {
  console.log(
    "Window resized to: " + window.innerWidth + "x" + window.innerHeight,
  );
});

// Scroll event
window.addEventListener("scroll", () => {
  console.log("Scroll position: " + window.scrollY);
});
```

_Listing 2.61: Listening for window events._

### 2.16.2 Dialog Boxes

Dialog boxes are pop-up windows provided by the browser for basic user interaction. They are methods of the `window` object and are supported by all browsers. There are three types:

- `alert(message)` — Displays a message to the user with an OK button. The user must dismiss it before interacting with the page.
- `confirm(message)` — Displays a message with OK and Cancel buttons. Returns `true` if the user clicks OK, `false` otherwise.
- `prompt(message, default)` — Displays a message with a text input field. Returns the entered string if the user clicks OK, or `null` if they click Cancel.

```html
<html>
  <body>
    <button onclick="showMessage()">Show Message</button>
    <button onclick="confirmFromUser()">Confirm Delete</button>
    <button onclick="inputName()">Input Name</button>

    <script>
      function showMessage() {
        alert("This is your message");
      }

      function confirmFromUser() {
        let isConfirmed = confirm("Are you sure to delete?");
        isConfirmed ? alert("Deleted") : alert("Cancelled");
      }

      function inputName() {
        let name = prompt("Enter your name");
        name ? alert(`Your name is ${name}`) : alert("Empty");
      }
    </script>
  </body>
</html>
```

_Listing 2.62: Dialog box examples — alert, confirm, and prompt._

**Integrated example:** The following example combines `confirm` and `prompt` to implement a deletion confirmation flow:

```html
<html>
  <body>
    <h1>Project 1</h1>
    <button onclick="deleteProject()">Delete Project</button>
    <script>
      function deleteProject() {
        const isConfirmed = confirm("Are you sure to delete?");
        if (isConfirmed) {
          const projectName = prompt("Type Project Name to Verify Deletion");
          if (projectName == "Project 1") {
            document.body.removeChild(document.getElementsByTagName("h1")[0]);
          } else {
            alert("Project Name did not match");
          }
        } else {
          alert("Deletion Cancelled");
        }
      }
    </script>
  </body>
</html>
```

_Listing 2.63: Multi-step deletion confirmation using dialog boxes._

### 2.16.3 The Screen Object

The `screen` object (accessed as `window.screen` or simply `screen`) provides information about the user's physical display:

```javascript
console.log(screen.width); // Total screen width in pixels
console.log(screen.height); // Total screen height in pixels
console.log(screen.availWidth); // Available width (excluding taskbar)
console.log(screen.availHeight); // Available height (excluding taskbar)
console.log(screen.colorDepth); // Colour depth in bits per pixel
```

_Listing 2.64: Screen object properties._

### 2.16.4 The Navigator Object

The `navigator` object (accessed as `window.navigator` or simply `navigator`) provides information about the browser and the user's system:

```javascript
console.log(navigator.userAgent); // Browser identification string
console.log(navigator.platform); // Operating system platform
console.log(navigator.language); // Browser's preferred language
console.log(navigator.onLine); // Network connectivity status (boolean)
console.log(navigator.cookieEnabled); // Whether cookies are enabled (boolean)
```

_Listing 2.65: Navigator object properties._

---

## 2.17 Windows and Frames

### 2.17.1 Working with Windows

The `window.open()` method creates and opens new browser windows or tabs. It accepts parameters for the URL, window name, and window features (dimensions, toolbar visibility, etc.):

```javascript
let newWindow = window.open("", "myWindow", "width=400,height=300");
newWindow.document.write("<h1>New Window Content</h1>");
// newWindow.close(); // Close the opened window
```

_Listing 2.66: Opening and writing to a new browser window._

### 2.17.2 Working with Frames (Iframes)

The `<iframe>` (inline frame) element embeds another HTML document within the current page. JavaScript can access and manipulate iframe content, subject to same-origin policy restrictions:

```html
<iframe id="myFrame" src="about:blank" width="300" height="200"></iframe>

<script>
  let frame = document.getElementById("myFrame");

  // Set iframe content via src attribute
  frame.src = "data:text/html,<h1>Frame Content</h1>";

  // Load an external page
  // frame.src = "example.html";
</script>
```

_Listing 2.67: Creating and manipulating an iframe._

---

## 2.18 The Document Object Model (DOM)

### 2.18.1 What Is the DOM?

The Document Object Model (DOM) is a programming interface for web documents. It represents the structure of an HTML or XML document as a hierarchical tree of nodes, where each element in the HTML source (such as `<html>`, `<body>`, `<ul>`, `<li>`) becomes a node in this tree. Nodes are related to one another as parents, children, and siblings.

### 2.18.2 Structure of the DOM

![Structure of the DOM](/images/unit-2/dom1.gif "Structure of the DOM")

The DOM tree is organised according to the following structural concepts:

- **Root node:** The `<html>` element is the root of the DOM tree. It contains all other elements.
- **Nodes:** All tags such as `<head>`, `<body>`, `<nav>`, and `<section>` are element nodes. Nodes can also represent text content, attributes, or comments.
- **Parent-child relationships:** For example, `<ul>` is the parent of its `<li>` children, and `<body>` is the parent of elements such as `<nav>` and `<section>`.
- **Leaf nodes:** Nodes without children (e.g., `<img>`, text nodes within `<li>` elements).
- **Branch nodes:** Intermediate nodes that have children (e.g., `<nav>`, `<ul>`).

```html
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <h1>Welcome</h1>
    <p>This is some text.</p>
  </body>
</html>
```

_Listing 2.68: A simple HTML document and its corresponding DOM tree._

### 2.18.3 Importance of the DOM

The DOM is central to client-side web development for several reasons:

- **Dynamic content:** JavaScript can access and modify the DOM to update web pages without reloading, enabling dynamic user interfaces.
- **Interactivity:** The DOM enables scripts to respond to user interactions such as clicks, key presses, and form submissions.
- **Structure and organisation:** The hierarchical tree representation provides a predictable, navigable structure for both developers and browsers.
- **Foundation for frameworks:** Modern JavaScript frameworks such as React, Angular, and Vue.js are built upon DOM concepts, providing higher-level abstractions for efficient DOM management.

### 2.18.4 Selecting Elements

JavaScript provides several methods for selecting DOM elements, each suited to different use cases:

_Table 2.13: DOM element selection methods._

| Method                               | Returns        | Selector Type | forEach Support |
| :----------------------------------- | :------------- | :------------ | :-------------- |
| `document.getElementById(id)`        | Single element | ID            | —               |
| `document.getElementsByClassName(c)` | HTMLCollection | Class name    | No              |
| `document.getElementsByTagName(tag)` | HTMLCollection | Tag name      | No              |
| `document.querySelector(sel)`        | First match    | CSS selector  | —               |
| `document.querySelectorAll(sel)`     | NodeList       | CSS selector  | Yes             |

```javascript
// Select by ID
let elementById = document.getElementById("myId");

// Select by class name (returns HTMLCollection)
let elementsByClass = document.getElementsByClassName("myClass");

// Select by tag name (returns HTMLCollection)
let elementsByTag = document.getElementsByTagName("p");

// Query selector — first matching element
let firstMatch = document.querySelector(".myClass");

// Query selector all — all matching elements (returns NodeList)
let allMatches = document.querySelectorAll(".myClass");
```

_Listing 2.69: DOM element selection methods._

> `getElementsByClassName` and `getElementsByTagName` return an HTMLCollection, which does not have a built-in `forEach` method. To iterate, use `for...of` (which works because HTMLCollection implements the iterable protocol) or convert to an array with `[...collection]`. In contrast, `querySelectorAll` returns a NodeList, which does support `forEach`.

**Complete example:**

```html
<html>
  <body>
    <h1 id="myId">Hello</h1>
    <h1 class="myClass">Hi</h1>
    <h1 class="myClass">Hi</h1>
    <p>Hello</p>
    <p>Hello</p>
    <script>
      window.onload = () => {
        document.getElementById("myId").style.color = "green";

        for (let element of document.getElementsByClassName("myClass")) {
          element.style.background = "yellow";
        }

        for (let element of document.getElementsByTagName("p")) {
          element.style.background = "pink";
        }

        document.querySelector(".myClass").style.color = "red";

        document.querySelectorAll(".myClass").forEach((element) => {
          element.style.fontStyle = "italic";
        });
      };
    </script>
  </body>
</html>
```

_Listing 2.70: Selecting and styling elements using various DOM methods._

### 2.18.5 Manipulating Elements

Once selected, DOM elements can be modified in several ways:

**Changing content:**

```javascript
document.getElementById("demo").innerHTML = "<b>New HTML content</b>";
document.getElementById("demo").textContent = "New text content";
```

**Changing attributes:**

```javascript
let image = document.getElementById("myImage");
image.src = "new-image.jpg";
image.alt = "New image description";
```

**Changing styles:**

```javascript
let element = document.getElementById("myElement");
element.style.color = "red";
element.style.fontSize = "20px";
element.style.display = "none";
```

**Managing CSS classes:**

```javascript
element.classList.add("newClass");
element.classList.remove("oldClass");
element.classList.toggle("toggleClass");
```

_Listing 2.71: Manipulating element content, attributes, styles, and classes._

> `innerHTML` parses and renders HTML markup within the element, while `textContent` sets plain text content (HTML tags are displayed literally, not rendered). For inserting user-generated content, `textContent` is preferred to prevent cross-site scripting (XSS) vulnerabilities.

### 2.18.6 Creating and Removing Elements

Elements can be created programmatically, inserted into the DOM tree, and removed:

```javascript
// Create a new element
let newParagraph = document.createElement("p");
newParagraph.textContent = "This is a new paragraph";
newParagraph.className = "highlight";

// Append to the document body
document.body.appendChild(newParagraph);

// Insert before a specific element
let existingElement = document.getElementById("existing");
document.body.insertBefore(newParagraph, existingElement);

// Remove an element (traditional method)
let elementToRemove = document.getElementById("remove-me");
elementToRemove.parentNode.removeChild(elementToRemove);

// Remove an element (modern method)
// elementToRemove.remove();
```

_Listing 2.72: Creating, inserting, and removing DOM elements._

---

## 2.19 Event Handling

### 2.19.1 What Is an Event?

A JavaScript event is an action or occurrence detected by the browser, such as a user clicking a button, a web page finishing loading, a form being submitted, or a key being pressed. Event handling is the mechanism by which JavaScript code "listens" for and "responds" to these occurrences.

### 2.19.2 Common Event Types

_Table 2.14: Common JavaScript event types._

| Category | Events                              | Description                                   |
| :------- | :---------------------------------- | :-------------------------------------------- |
| Mouse    | `click`, `mouseenter`, `mouseleave` | User mouse interactions                       |
| Keyboard | `keyup`, `keydown`, `keypress`      | Key press and release events                  |
| Form     | `submit`, `change`, `input`         | Form submission and input changes             |
| Focus    | `focus`, `blur`                     | Element gaining or losing focus               |
| Window   | `load`, `resize`, `scroll`          | Page load and window dimension/scroll changes |

### 2.19.3 Registering Event Handlers

There are two primary approaches for attaching event handlers to elements.

**Inline event handlers** embed JavaScript directly in HTML attributes:

```html
<button onclick="alert('Button clicked!')">Click Me</button>
<input type="text" onchange="console.log('Input changed')" />
```

_Listing 2.73: Inline event handlers in HTML attributes._

> Inline event handlers are suitable only for simple demonstrations. For production code, the `addEventListener` method is preferred because it separates behaviour from structure, allows multiple handlers per event, and provides greater control over event propagation.

**The addEventListener method** attaches event handlers programmatically:

```javascript
// Anonymous function handler
document.getElementById("myButton").addEventListener("click", function () {
  alert("Button was clicked!");
});

// Named function handler
function handleClick(event) {
  console.log("Button clicked!");
  console.log("Event type:", event.type);
  console.log("Target element:", event.target);
}

document.getElementById("myButton").addEventListener("click", handleClick);

// Multiple event types on one element
let input = document.getElementById("myInput");
input.addEventListener("focus", function () {
  console.log("Input focused");
});
input.addEventListener("blur", function () {
  console.log("Input lost focus");
});
input.addEventListener("keyup", function (e) {
  console.log("Key pressed:", e.key);
});
```

_Listing 2.74: Using addEventListener with anonymous and named handlers._

### 2.19.4 The Event Object

When an event occurs, the browser automatically creates an event object and passes it to the event handler function. This object contains detailed information about the event:

- **`event.type`** — The type of event (e.g., `"click"`, `"keydown"`).
- **`event.target`** — The element that triggered the event.
- **`event.clientX` / `event.clientY`** — Mouse coordinates relative to the visible viewport.
- **`event.pageX` / `event.pageY`** — Mouse coordinates relative to the entire rendered page (including scrolled areas).
- **`event.screenX` / `event.screenY`** — Mouse coordinates relative to the physical screen.
- **`event.key`** — The key value for keyboard events (e.g., `"a"`, `"Enter"`).
- **`event.preventDefault()`** — Prevents the browser's default action for the event.
- **`event.stopPropagation()`** — Stops the event from bubbling to parent elements.

**Click event example:**

```html
<html>
  <body>
    <button id="myBtn">Click Me</button>
    <script>
      let btn = document.getElementById("myBtn");
      btn.addEventListener("click", function (event) {
        console.log("Event Type: " + event.type); // "click"
        console.log("Target: " + event.target); // <button> element
        console.log("Mouse X: " + event.clientX); // X coordinate
        console.log("Mouse Y: " + event.clientY); // Y coordinate
      });
    </script>
  </body>
</html>
```

_Listing 2.75: Accessing event object properties in a click handler._

**Keyboard event example:**

```html
<html>
  <body>
    <input type="text" id="myInput" placeholder="Type something..." />
    <script>
      let input = document.getElementById("myInput");
      input.addEventListener("keydown", function (event) {
        console.log("Key pressed: " + event.key);
        console.log("Event type: " + event.type);
      });
    </script>
  </body>
</html>
```

_Listing 2.76: Handling keyboard events._

### 2.19.5 Preventing Default Behaviour

The `event.preventDefault()` method cancels the browser's default action for an event. A common use case is preventing a form from submitting (and reloading the page) so that validation can be performed in JavaScript:

```html
<html>
  <body>
    <form id="myForm">
      <input type="text" placeholder="Type something..." />
      <button type="submit">Submit</button>
    </form>

    <script>
      let form = document.getElementById("myForm");
      form.addEventListener("submit", function (event) {
        event.preventDefault();
        console.log("Form submission prevented!");
      });
    </script>
  </body>
</html>
```

_Listing 2.77: Using preventDefault to intercept form submission._

---

## 2.20 Forms and Client-Side Validation

Client-side form validation ensures that user input meets specified requirements before the data is submitted to the server. This improves user experience by providing immediate feedback and reduces unnecessary server requests.

### 2.20.1 Accessing Form Data

JavaScript provides two primary mechanisms for accessing form data:

**Using the FormData API:** The `FormData` object captures all form field values. Individual values are accessed with `get()` for single values and `getAll()` for multiple values (e.g., checkboxes):

```javascript
function handleSubmit(event) {
  event.preventDefault();

  const form = document.forms["myForm"];
  const formData = new FormData(form);

  const name = formData.get("name").trim();
  const gender = formData.get("gender");
  const hobbies = formData.getAll("hobbies");
  const email = formData.get("email").trim();
  const password = formData.get("password").trim();
}
```

_Listing 2.78: Accessing form data using the FormData API._

**Using DOM selectors:** Form values can also be accessed by selecting individual elements:

```javascript
function handleSubmit(event) {
  event.preventDefault();

  const name = document.querySelector("#name").value;
  const gender = document.querySelector("input[name='gender']:checked")?.value;
  const hobbies = [
    ...document.querySelectorAll("input[name='hobbies']:checked"),
  ].map((hobby) => hobby.value);
  const country = document.querySelector("#country").value;
}
```

_Listing 2.79: Accessing form data using DOM selectors._

### 2.20.2 Validation Techniques

Client-side validation involves checking each field against its requirements and providing user feedback (typically via `alert()` or inline error messages). Common validation checks include:

- **Required fields:** Verify that the field is not empty after trimming whitespace.
- **Radio buttons and checkboxes:** Verify that at least one option is selected.
- **Date validation:** Compare the selected date against the current date to prevent past dates.
- **Email validation:** Check for the presence of the `@` character (or use a regular expression for stricter validation).
- **File validation:** Check the file extension against an allowed list and verify that the file size does not exceed a maximum (e.g., 2 MB).
- **Password validation:** Check minimum length and confirm that the password and confirmation fields match.

### 2.20.3 Complete Validation Example

The following example implements a comprehensive form with client-side validation for name, gender, hobbies, appointment date, country, email, resume upload, password, and password confirmation:

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Form Validation</title>
  </head>
  <body>
    <form onsubmit="handleSubmit(event)" name="myForm">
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

        const form = document.forms["myForm"];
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
        const extension = resume.name.split(".").pop().toLowerCase();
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

_Listing 2.80: Comprehensive form with client-side validation._

---

## 2.21 Callbacks

### 2.21.1 What Is a Callback?

A callback is a function passed as an argument to another function, to be executed at a later time — typically after an asynchronous operation completes. Callbacks are fundamental to JavaScript's asynchronous programming model.

JavaScript is single-threaded, meaning it can execute only one operation at a time. However, many tasks are inherently asynchronous: API calls, file reading, timers, and event handling. Callbacks allow JavaScript to continue executing other code while waiting for these tasks to complete, and then execute the callback function when the result is available.

### 2.21.2 Basic Callback Examples

**Timer callback:** The `setTimeout` function accepts a callback that executes after a specified delay:

```javascript
console.log("Start");

setTimeout(function callback() {
  console.log("Executed after 2 seconds");
}, 2000);

console.log("End");
// Output: Start, End, Executed after 2 seconds
```

_Listing 2.81: Basic callback with setTimeout._

**Event listener callback:** Event listeners are callbacks that execute when specific events occur:

```javascript
button.addEventListener("click", () => {
  console.log("Button clicked");
});
```

_Listing 2.82: Event listener as a callback._

### 2.21.3 Sequential Asynchronous Operations

Callbacks enable sequential execution of asynchronous operations by nesting each subsequent call within the previous callback:

```javascript
function fetchData(dataIdentifier, getNextData) {
  setTimeout(() => {
    console.log("data of", dataIdentifier);
    if (getNextData) {
      getNextData();
    }
  }, 2000);
}

fetchData("user", () => {
  fetchData("post", () => {
    fetchData("comment");
  });
});
```

_Listing 2.83: Sequential asynchronous operations using nested callbacks._

### 2.21.4 Callback Hell

When callbacks are nested deeply to handle sequences of asynchronous operations, the resulting code becomes difficult to read, debug, and maintain. This pattern is known as callback hell (or the "pyramid of doom"):

```javascript
fetchData("user", () => {
  fetchData("post", () => {
    fetchData("comment", () => {
      // Further nesting continues...
    });
  });
});
```

_Listing 2.84: Callback hell — deeply nested asynchronous callbacks._

The principal problems with callback hell are poor readability, difficulty in debugging, and complex error handling. The modern solutions to callback hell are Promises and `async`/`await`, discussed in the following section.

### 2.21.5 Error-First Callback Pattern

A common convention for handling errors in callback-based code is the error-first callback pattern, where the first argument of the callback is an error object (or `null` if no error occurred), and the second argument is the result data:

```javascript
function fetchData(dataIdentifier, callback) {
  console.log(`Fetching ${dataIdentifier}...`);

  setTimeout(() => {
    const error = Math.random() < 0.3;

    if (error) {
      callback(`Error fetching ${dataIdentifier}`, null);
      return;
    }

    callback(null, `Data of ${dataIdentifier}`);
  }, 2000);
}

fetchData("user", (err, data) => {
  if (err) return console.error(err);
  console.log(data);

  fetchData("post", (err, data) => {
    if (err) return console.error(err);
    console.log(data);

    fetchData("comment", (err, data) => {
      if (err) return console.error(err);
      console.log(data);
    });
  });
});
```

_Listing 2.85: Error-first callback pattern with sequential operations._

---

## 2.22 Promises and Async/Await

### 2.22.1 What Is a Promise?

A Promise is an object representing the eventual completion (or failure) of an asynchronous operation. A Promise exists in one of three states:

- **Pending** — The initial state; the operation has not yet completed.
- **Fulfilled (resolved)** — The operation completed successfully, and the result is available.
- **Rejected** — The operation failed, and an error reason is available.

A Promise is created using the `Promise` constructor, which takes an executor function with two parameters: `resolve` (called on success) and `reject` (called on failure):

```javascript
function fetchData(dataIdentifier) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve(`data of ${dataIdentifier}`);
    }, 4000);
  });
}
```

_Listing 2.86: Creating a Promise._

### 2.22.2 Consuming Promises with .then(), .catch(), and .finally()

The `.then()` method registers a callback to be called when the Promise is fulfilled. The `.catch()` method handles rejections. The `.finally()` method executes regardless of whether the Promise was fulfilled or rejected:

```javascript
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

_Listing 2.87: Promise chaining with .then(), .catch(), and .finally()._

### 2.22.3 Promise Chaining

Promise chaining is the technique of returning a new Promise from within a `.then()` handler, creating a flat, readable sequence of asynchronous operations — the solution to callback hell:

```javascript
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
  });
```

_Listing 2.88: Promise chaining for sequential asynchronous operations._

### 2.22.4 Complete Promise Example with Error Handling

```javascript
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

_Listing 2.89: Promise with error handling using reject, catch, and finally._

### 2.22.5 Async/Await

The `async`/`await` syntax (introduced in ES2017) is syntactic sugar over Promises that makes asynchronous code appear synchronous, significantly improving readability.

A function declared with the `async` keyword always returns a Promise. Within an `async` function, the `await` keyword pauses execution until the awaited Promise settles, then returns the resolved value:

```javascript
async function fetchAllData() {
  const user = await fetchData("user");
  console.log(user);
  const posts = await fetchData("post");
  console.log(posts);
  const comments = await fetchData("comment");
  console.log(comments);
}

fetchAllData();
```

_Listing 2.90: Async/await for sequential asynchronous operations._

**Async/await with IIFE:** An Immediately Invoked Function Expression can be used to execute asynchronous code at the top level:

```javascript
(async function () {
  const user = await fetchData("user");
  console.log(user);
  const posts = await fetchData("post");
  console.log(posts);
  const comments = await fetchData("comment");
  console.log(comments);
})();
```

_Listing 2.91: Async IIFE for top-level await._

**Error handling with try/catch:** Errors in `async`/`await` code are handled using the standard `try...catch` construct:

```javascript
(async function () {
  try {
    const user = await fetchData("user");
    console.log(user);
    const posts = await fetchData("post");
    console.log(posts);
    const comments = await fetchData("comment");
    console.log(comments);
  } catch (err) {
    console.error("Something went wrong!");
    console.error(err);
  }
})();
```

_Listing 2.92: Error handling in async/await with try/catch._

### 2.22.6 Parallel Execution with Promise.all

When multiple asynchronous operations are independent of each other, they can be executed in parallel using `Promise.all()`, which accepts an array of Promises and returns a single Promise that resolves when all input Promises have resolved:

```javascript
(async function () {
  try {
    const [result1, result2, result3] = await Promise.all([
      fetchData("user"),
      fetchData("post"),
      fetchData("comment"),
    ]);
    console.log(result1, result2, result3);
  } catch (error) {
    console.log(error);
  }
})();
```

_Listing 2.93: Parallel execution using Promise.all with destructuring._

### 2.22.7 Real-World Example with Fetch API

The `fetch` API is the modern, Promise-based mechanism for making HTTP requests. It returns a Promise that resolves to the Response object:

```javascript
(async function () {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/posts/1");
    const data = await res.json();
    console.log(data.title);
  } catch (error) {
    console.error("Error fetching posts:", error);
  }
})();
```

_Listing 2.94: Fetching data from a REST API using fetch and async/await._

---

## 2.23 The JavaScript Execution Model

Understanding JavaScript's execution model is essential for writing effective asynchronous code and diagnosing timing-related issues in web applications.

### 2.23.1 Single-Threaded Execution

JavaScript executes on a single thread, meaning only one piece of code runs at any given time. All synchronous code executes sequentially, from top to bottom:

```javascript
console.log("First");
console.log("Second");
console.log("Third");
// Output: First, Second, Third
```

_Listing 2.95: Sequential single-threaded execution._

Despite being single-threaded, JavaScript handles asynchronous operations efficiently through its event-driven architecture.

### 2.23.2 The Call Stack

The call stack is a data structure that tracks function execution. It operates on a Last-In-First-Out (LIFO) principle: when a function is called, it is pushed onto the stack; when it returns, it is popped off.

```javascript
function multiply(a, b) {
  return a * b;
}

function square(n) {
  return multiply(n, n);
}

function printSquare(n) {
  const result = square(n);
  console.log(result);
}

printSquare(4);
```

_Listing 2.96: Functions and the call stack._

**Call stack progression for `printSquare(4)`:**

1. `printSquare(4)` is pushed onto the stack.
2. `square(4)` is pushed onto the stack.
3. `multiply(4, 4)` is pushed onto the stack.
4. `multiply` returns `16` and is popped off.
5. `square` returns `16` and is popped off.
6. `printSquare` logs `16` and is popped off.

### 2.23.3 The Event Loop

The event loop is JavaScript's mechanism for handling asynchronous operations without blocking the main thread. It coordinates four components:

- **Call stack** — Executes synchronous code.
- **Web APIs** — Browser-provided APIs that handle asynchronous operations (e.g., `setTimeout`, `fetch`, DOM events). These run outside the main thread.
- **Callback queue (task queue)** — Holds callbacks from completed asynchronous operations, waiting to be executed.
- **Event loop** — Continuously monitors the call stack and callback queue. When the call stack is empty, the event loop moves the first callback from the queue onto the stack for execution.

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timeout");
}, 0);

console.log("End");

// Output: Start, End, Timeout
```

_Listing 2.97: Demonstrating the event loop with setTimeout(0)._

**Execution order explained:**

1. `console.log("Start")` executes immediately on the call stack.
2. `setTimeout` registers the callback with the Web API and returns immediately.
3. `console.log("End")` executes immediately on the call stack.
4. The call stack is now empty. The event loop moves the timeout callback to the stack.
5. `console.log("Timeout")` executes.

Even with a delay of `0` milliseconds, the timeout callback does not execute until the call stack is empty, because the event loop only transfers callbacks when the stack has no active frames.

### 2.23.4 Microtasks vs Macrotasks

JavaScript maintains two categories of task queues with different priority levels:

**Microtasks** (higher priority):

- Promise callbacks (`.then()`, `.catch()`, `.finally()`)
- `MutationObserver` callbacks

**Macrotasks** (lower priority):

- `setTimeout` and `setInterval` callbacks
- I/O operations
- UI rendering events

The critical rule is: all microtasks in the queue must complete before the event loop processes the next macrotask. This means Promise callbacks always execute before `setTimeout` callbacks, even if both are ready simultaneously.

```javascript
console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve().then(() => console.log("3"));

console.log("4");

// Output: 1, 4, 3, 2
```

_Listing 2.98: Microtask (Promise) executing before macrotask (setTimeout)._

### 2.23.5 Execution Context

Every time JavaScript code runs, the engine creates an execution context — an internal data structure containing:

- **Variable environment** — The variables and function declarations accessible in the current scope.
- **Scope chain** — Access to variables declared in outer (enclosing) scopes.
- **`this` binding** — The reference to the current object context.

There are two types of execution context:

- **Global Execution Context** — Created when the script is first loaded. There is exactly one global context.
- **Function Execution Context** — Created each time a function is called. Destroyed when the function returns.

### 2.23.6 Comprehensive Example: Microtask and Macrotask Priority

The following example demonstrates the complete interplay between synchronous code, microtasks, and macrotasks:

```javascript
console.log("Script start");

setTimeout(() => {
  console.log("Timeout 1");
  Promise.resolve().then(() => {
    console.log("Promise in Timeout 1");
  });
}, 0);

Promise.resolve().then(() => {
  console.log("Promise 1.1");
  Promise.resolve().then(() => {
    console.log("Promise 1.2");
  });
});

Promise.resolve().then(() => {
  console.log("Promise 2.1");
  Promise.resolve().then(() => {
    console.log("Promise 2.2");
  });
});

setTimeout(() => {
  console.log("Timeout 2");
}, 0);

console.log("Script end");
```

_Listing 2.99: Complex microtask and macrotask interleaving._

**Output:**

```text
Script start
Script end
Promise 1.1
Promise 2.1
Promise 1.2
Promise 2.2
Timeout 1
Promise in Timeout 1
Timeout 2
```

**Execution breakdown:**

**Step 1 — Synchronous code executes:** `"Script start"` and `"Script end"` are logged. Two setTimeout callbacks are registered as macrotasks. Two Promise callbacks are registered as microtasks.

**Step 2 — Microtask queue is processed:** `"Promise 1.1"` logs, and its nested Promise adds `"Promise 1.2"` to the microtask queue. `"Promise 2.1"` logs, and its nested Promise adds `"Promise 2.2"` to the microtask queue.

**Step 3 — Remaining microtasks execute:** `"Promise 1.2"` and `"Promise 2.2"` log. The microtask queue is now empty.

**Step 4 — First macrotask executes:** `"Timeout 1"` logs, which creates a new microtask (Promise in Timeout 1).

**Step 5 — Microtasks from macrotask are processed:** `"Promise in Timeout 1"` logs. The microtask queue is empty again.

**Step 6 — Next macrotask executes:** `"Timeout 2"` logs. All queues are empty.

> **The rule:** All microtasks must complete before any macrotask executes. Nested promises are added to the end of the microtask queue. When the "call stack is empty," it means the current synchronous execution is complete and control returns to the event loop.

---

## 2.24 Cookies

### 2.24.1 What Is a Cookie?

A cookie is a small piece of data, stored as a key–value pair with optional attributes (expiration, path, domain, security flags), that a web server sends to the user's browser. The browser stores it and sends it back with subsequent requests to the same server, enabling the server to remember information about the user across pages and visits.

Key characteristics of cookies:

- Size limit of approximately 4 KB per cookie, with roughly 20 cookies per domain.
- Cookies are sent to the server with every HTTP request — avoid storing sensitive or large data in them.
- For larger or complex data, `localStorage` or IndexedDB is more appropriate.

### 2.24.2 Types of Cookies

**Based on how they are managed:**

_Table 2.15: Cookie management types._

| Type               | Description                                                           | Example                                  |
| :----------------- | :-------------------------------------------------------------------- | :--------------------------------------- |
| HTTP-managed       | Created by the server via the `Set-Cookie` HTTP response header       | `Set-Cookie: sessionId=abc123; HttpOnly` |
| JavaScript-managed | Created or modified by client-side JavaScript using `document.cookie` | `document.cookie = "theme=dark"`         |

**Based on lifetime:**

_Table 2.16: Cookie lifetime types._

| Type       | Description                                                      | Example                               |
| :--------- | :--------------------------------------------------------------- | :------------------------------------ |
| Session    | Exists only until the browser is closed (no `Expires` attribute) | `Set-Cookie: sessionId=abc123`        |
| Persistent | Remains after the browser closes, until a specific expiry date   | `Set-Cookie: theme=dark; Expires=...` |

**Based on domain relationship:**

_Table 2.17: Cookie domain types._

| Type        | Description                                                           | Example                                     |
| :---------- | :-------------------------------------------------------------------- | :------------------------------------------ |
| First-party | Belongs to the same domain as the website the user is visiting        | `Domain=example.com`                        |
| Third-party | Belongs to a different domain (e.g., advertising or analytics domain) | `Domain=ad.com` (from ads on `example.com`) |

### 2.24.3 Creating, Reading, and Deleting Cookies

**Modern approach — Cookie Store API:**

The Cookie Store API provides an asynchronous, Promise-based interface for cookie manipulation:

```html
<script type="module">
  // Set cookie (expires in 7 days)
  await cookieStore.set({
    name: "username",
    value: "john_doe",
    path: "/",
    expires: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
  });

  // Get cookie
  const cookie = await cookieStore.get("username");
  console.log(cookie?.value);

  // Delete cookie
  await cookieStore.delete("username");
</script>
```

_Listing 2.100: Cookie operations using the Cookie Store API._

**Traditional approach — document.cookie:**

The `document.cookie` property provides a string-based interface for cookie manipulation. Helper functions are typically required for reliable usage.

---

## 2.25 Web Storage: Session Storage and Local Storage

The Web Storage API provides two mechanisms for storing key–value pairs in the browser: `sessionStorage` and `localStorage`. Both store values as strings only and provide a synchronous API.

### 2.25.1 Session Storage

`sessionStorage` stores data temporarily for a single tab or session:

- Data persists until the tab or browser window is closed.
- Each tab has its own independent `sessionStorage` — data is not shared across tabs.
- Storage capacity is approximately 5 MB.

```javascript
// Store a value
sessionStorage.setItem("username", "Bidur");

// Read a value
const name = sessionStorage.getItem("username");
console.log(name); // "Bidur"

// Remove a specific item
sessionStorage.removeItem("username");

// Clear all session storage data
sessionStorage.clear();
```

_Listing 2.101: Basic sessionStorage operations._

**Storing objects and arrays:** Since `sessionStorage` only stores strings, objects must be serialised with `JSON.stringify()` and deserialised with `JSON.parse()`:

```javascript
const user = { id: 1, role: "admin" };

// Store object
sessionStorage.setItem("user", JSON.stringify(user));

// Retrieve object
const userData = JSON.parse(sessionStorage.getItem("user"));
console.log(userData.role); // "admin"
```

_Listing 2.102: Storing and retrieving objects in sessionStorage._

### 2.25.2 Local Storage

`localStorage` stores data permanently in the browser until explicitly cleared:

- Data persists even after the browser or system restarts.
- Data is shared across all tabs and windows of the same origin.
- Storage capacity is approximately 5–10 MB.

```javascript
// Storing a string
localStorage.setItem("username", "John Doe");

// Storing an object
const user = {
  name: "John Doe",
  age: 30,
  email: "johndoe@example.com",
};
localStorage.setItem("user", JSON.stringify(user));

// Retrieving a string
const username = localStorage.getItem("username");
console.log(username); // "John Doe"

// Retrieving an object
const userRetrieved = JSON.parse(localStorage.getItem("user"));
console.log(userRetrieved);
// { name: "John Doe", age: 30, email: "johndoe@example.com" }
```

_Listing 2.103: localStorage operations with strings and objects._

### 2.25.3 Comparison: sessionStorage vs localStorage

_Table 2.18: Comparison of sessionStorage and localStorage._

| Feature       | sessionStorage           | localStorage              |
| :------------ | :----------------------- | :------------------------ |
| Lifetime      | Until the tab closes     | Permanent (until cleared) |
| Tab-specific  | Yes                      | No (shared across tabs)   |
| Use case      | Login session, temp data | Preferences, theme        |
| Storage limit | ~5 MB                    | ~5–10 MB                  |

---

## 2.26 Regular Expressions

Regular expressions (regex) are patterns used to match, search, and manipulate text. They are essential for input validation, text searching, and data extraction.

### 2.26.1 Creating Regular Expressions

JavaScript provides two syntaxes for creating regular expressions:

**Literal notation:**

```javascript
let regex1 = /pattern/flags;
```

**Constructor notation:**

```javascript
let regex2 = new RegExp("pattern", "flags");
```

_Listing 2.104: Two syntaxes for creating regular expressions._

### 2.26.2 Flags

Flags modify how the pattern is applied:

_Table 2.19: Regular expression flags._

| Flag | Name             | Description                                                  |
| :--- | :--------------- | :----------------------------------------------------------- |
| `g`  | Global           | Find all matches, not just the first                         |
| `i`  | Case insensitive | Match regardless of letter case                              |
| `m`  | Multiline        | `^` and `$` match at line breaks, not just string boundaries |

```javascript
let text = `hello Hello HELLO hello
hello`;
let globalMatch = text.match(/hello/g); // ["hello", "hello", "hello"]
let caseInsensitive = text.match(/hello/gi); // all five occurrences
let globalMatchStart = text.match(/^hello/g); // ["hello"] (first line only)
let multiline = text.match(/^hello/gm); // ["hello", "hello"] (both lines)
```

_Listing 2.105: Demonstrating regex flags._

### 2.26.3 Pattern Matching Methods

_Table 2.20: Methods used with regular expressions._

| Method                     | Description                                    | Returns             |
| :------------------------- | :--------------------------------------------- | :------------------ |
| `regex.test(string)`       | Tests whether the pattern exists in the string | Boolean             |
| `string.match(regex)`      | Returns an array of matches                    | Array or `null`     |
| `string.replace(regex, r)` | Replaces matches with the replacement string   | New string          |
| `string.split(regex)`      | Splits the string at each match                | Array of substrings |

```javascript
let text = "The quick brown fox jumps over the lazy dog";

// test() — check if pattern exists
console.log(/quick/i.test(text)); // true

// match() — find matches
console.log(text.match(/the/gi)); // ["The", "the"]

// replace() — replace matches
console.log(text.replace(/the/gi, "a"));
// "a quick brown fox jumps over a lazy dog"

// split() — split at pattern
let fruits = "apple,banana;cherry orange";
console.log(fruits.split(/[,;\s]+/));
// ["apple", "banana", "cherry", "orange"]
```

_Listing 2.106: Pattern matching methods with regular expressions._

### 2.26.4 Character Classes

Character classes define sets of characters to match.

**Built-in character classes:**

_Table 2.21: Built-in character classes._

| Pattern | Matches                             | Negation | Matches             |
| :------ | :---------------------------------- | :------- | :------------------ |
| `.`     | Any character except newline        | —        | —                   |
| `\w`    | Word characters (a-z, A-Z, 0-9, \_) | `\W`     | Non-word characters |
| `\d`    | Digits (0-9)                        | `\D`     | Non-digits          |
| `\s`    | Whitespace (space, tab, newline)    | `\S`     | Non-whitespace      |

```javascript
let text = "Hello123_ 456?";

console.log(text.match(/\w/g)); // ['H','e','l','l','o','1','2','3','_']
console.log(text.match(/\d/g)); // ['1','2','3','4','5','6']
console.log(text.match(/\s/g)); // [' ']
console.log(text.match(/\W/g)); // [' ', '?']
console.log(text.match(/\D/g)); // ['H','e','l','l','o','_',' ','?']
```

_Listing 2.107: Built-in and negated character classes._

**Custom character classes:** Square brackets `[]` define custom sets of characters:

```javascript
let text = "apple banana cherry";

// Match a, b, or c
console.log(text.match(/[abc]/g)); // ['a','b','a','a','a','c']

// Match anything except a, b, or c
console.log(text.match(/[^abc]/g)); // ['p','p','l','e',' ','n','n','n',' ','h','e','r','r','y']

// Match characters in range a-g
console.log(text.match(/[a-g]/g)); // ['a','e','b','a','a','a','c','e','e']

// Match digits 0-5
console.log("12345678".match(/[0-5]/g)); // ['1','2','3','4','5']
```

_Listing 2.108: Custom character classes with ranges and negation._

### 2.26.5 Anchors and Boundaries

Anchors specify position in the text rather than matching actual characters.

_Table 2.22: Anchor and boundary patterns._

| Pattern | Matches              |
| :------ | :------------------- |
| `^`     | Start of string/line |
| `$`     | End of string/line   |
| `\b`    | Word boundary        |
| `\B`    | Non-word boundary    |

```javascript
let text1 = "abc";
let text2 = "abc def abc";

// Exact match from start to end
console.log(/^abc$/.test(text1)); // true
console.log(/^abc$/.test(text2)); // false

// Word boundaries — match whole words only
let text3 = "hello world wonderful";
console.log(text3.match(/\bworld\b/)); // ["world"]
console.log(text3.match(/\bwor\b/)); // null (not a complete word)

// Non-word boundary — match within words
console.log(text3.match(/\Bell\B/)); // ["ell"] (within "hello")
```

_Listing 2.109: Anchors and word boundary assertions._

### 2.26.6 Escaped Characters

Special regex characters (`.`, `*`, `+`, `?`, `(`, `)`, `[`, `]`, `{`, `}`, `\`, `^`, `$`, `|`) must be escaped with a backslash `\` to match them literally:

```javascript
// Literal dot
let price = "The price is $5.99";
console.log(price.match(/\./g)); // ["."]

// Literal asterisk
let rating = "Rating: 4* out of 5*";
console.log(rating.match(/\*/g)); // ["*", "*"]

// Tab and newline
let formatted = "Name:\tJohn\nAge:\t25";
console.log(formatted.match(/\t/g)); // ["\t", "\t"]
console.log(formatted.match(/\n/g)); // ["\n"]
```

_Listing 2.110: Escaping special characters in regular expressions._

### 2.26.7 Quantifiers

Quantifiers specify how many times the preceding pattern element should match.

**Basic quantifiers:**

_Table 2.23: Basic quantifiers._

| Pattern | Matches   |
| :------ | :-------- |
| `*`     | 0 or more |
| `+`     | 1 or more |
| `?`     | 0 or 1    |

**Specific quantifiers:**

_Table 2.24: Specific quantifiers._

| Pattern | Matches               |
| :------ | :-------------------- |
| `{n}`   | Exactly n times       |
| `{n,}`  | n or more times       |
| `{n,m}` | Between n and m times |

```javascript
let text = "a aa aaa aaaa aaaaa aaaaaa";

// 1 or more 'a's (greedy)
console.log(text.match(/a+/g)); // ["a", "aa", "aaa", "aaaa", "aaaaa", "aaaaaa"]

// Exactly 3 'a's
console.log(text.match(/a{3}/g)); // ["aaa", "aaa", "aaa", "aaa"]

// 4 or more 'a's
console.log(text.match(/a{4,}/g)); // ["aaaa", "aaaaa", "aaaaaa"]

// Between 2 and 4 'a's
console.log(text.match(/a{2,4}/g)); // ["aa", "aaa", "aaaa", "aaaa", "aaaa"]
```

_Listing 2.111: Quantifier examples._

**Greedy vs lazy quantifiers:** By default, quantifiers are greedy — they match as many characters as possible. Adding `?` after a quantifier makes it lazy, matching as few characters as possible:

```javascript
let html = "<div>content</div><span>more</span>";

// Greedy — matches too much
console.log(html.match(/<.*>/g));
// ["<div>content</div><span>more</span>"]

// Lazy — matches correctly
console.log(html.match(/<.*?>/g));
// ["<div>", "</div>", "<span>", "</span>"]
```

_Listing 2.112: Greedy versus lazy quantifier behaviour._

### 2.26.8 Alternation

The pipe character `|` provides "OR" matching:

```javascript
let text = "I like cats and dogs, but not birds";
console.log(text.match(/cats|dogs/g)); // ["cats", "dogs"]
```

_Listing 2.113: Alternation with the pipe operator._

### 2.26.9 Groups and Capturing

**Capturing groups:** Parentheses `()` create capturing groups that remember the matched text. Captured groups can be referenced in replacement strings using `$1`, `$2`, etc.:

```javascript
let dateString = "Today is 2024-06-23";
let dateMatch = dateString.match(/(\d{4})-(\d{2})-(\d{2})/);
console.log(dateMatch);
// ["2024-06-23", "2024", "06", "23"]
// [full match, group 1, group 2, group 3]

// Use captured groups in replacement
let reformatted = dateString.replace(/(\d{4})-(\d{2})-(\d{2})/, "$3/$2/$1");
console.log(reformatted); // "Today is 23/06/2024"
```

_Listing 2.114: Capturing groups and backreferences in replacements._

**Backreferences:** Previously captured groups can be referenced within the same pattern using `\n` (where n is the group number):

```javascript
// Match repeated words
let text = "This is is a test test";
let repeatedWords = text.match(/\b(\w+)\s+\1\b/g);
console.log(repeatedWords); // ["is is", "test test"]

// Match HTML tags (opening and closing must match)
let html = "<div>content</div>";
let tagMatch = html.match(/<(\w+)>.*<\/\1>/);
console.log(tagMatch); // ["<div>content</div>", "div"]
```

_Listing 2.115: Backreferences for matching repeated patterns._

**Non-capturing groups:** Use `(?:...)` to group without capturing — useful when grouping is needed for alternation or quantifiers but the matched text does not need to be remembered:

```javascript
let captureTest = "redapple".match(/(red)apple/);
console.log(captureTest); // ["redapple", "red"] — captures "red"

let nonCaptureTest = "redapple".match(/(?:red)apple/);
console.log(nonCaptureTest); // ["redapple"] — does not capture "red"
```

_Listing 2.116: Capturing vs non-capturing groups._

### 2.26.10 Lookaround Assertions

Lookaround assertions check what comes before or after a position without including the matched text in the result.

_Table 2.25: Lookaround assertion types._

| Assertion           | Syntax     | Description                            |
| :------------------ | :--------- | :------------------------------------- |
| Positive lookahead  | `(?=...)`  | Matches if followed by the pattern     |
| Negative lookahead  | `(?!...)`  | Matches if NOT followed by the pattern |
| Positive lookbehind | `(?<=...)` | Matches if preceded by the pattern     |
| Negative lookbehind | `(?<!...)` | Matches if NOT preceded by the pattern |

```javascript
// Positive lookahead — numbers followed by " dollars"
let prices = "I have 100 dollars and 50 cents";
console.log(prices.match(/\d+(?= dollars)/g)); // ["100"]

// Negative lookahead — filenames NOT ending in .txt
let files = "file1.txt file2.jpg file3.txt file4.pdf";
console.log(files.match(/file\d+(?!\.txt)/g)); // ["file2", "file4"]

// Positive lookbehind — numbers preceded by "$"
let amounts = "$100 €200 £300";
console.log(amounts.match(/(?<=\$)\d+/g)); // ["100"]

// Negative lookbehind — numbers NOT preceded by "abc"
let mixed = "abc123 def456 ghi789";
console.log(mixed.match(/(?<!abc)\d+/g)); // ["456", "789"]
```

_Listing 2.117: Lookahead and lookbehind assertions._

### 2.26.11 Common Validation Patterns

**Email validation:**

```javascript
function validateEmail(email) {
  let emailRegex = /^[a-zA-Z0-9\.\-_]+@[a-zA-Z0-9\.\-]+\.[a-zA-Z]{2,}$/;
  return emailRegex.test(email);
}

console.log(validateEmail("user@example.com")); // true
console.log(validateEmail("invalid.email")); // false
```

_Listing 2.118: Email validation using a regular expression._

**Phone number validation:**

```javascript
function validatePhone(phone) {
  // Matches: 9xxxxxxxxx (10 digits starting with 9) or 01xxxxxxx (9 digits starting with 01)
  let phoneRegex = /^(?:9\d{9}|01\d{7})$/;
  return phoneRegex.test(phone);
}

console.log(validatePhone("9865711882")); // true
console.log(validatePhone("016221938")); // false
```

_Listing 2.119: Phone number validation using a regular expression._

> The non-capturing group `(?:...)` ensures the anchors `^` and `$` apply to the entire pattern. Without it, `/^9\d{9}|01\d{7}$/` would allow partial matches — the `^` would only anchor the first alternative, and `$` would only anchor the second.

**Password strength validation:**

```javascript
function validatePassword(password) {
  // At least 8 characters, 1 uppercase, 1 lowercase, 1 digit, 1 symbol
  let passwordRegex =
    /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^a-zA-Z\d\s]).{8,}$/;
  return passwordRegex.test(password);
}

console.log(validatePassword("MyPass123#$")); // true
console.log(validatePassword("weakpass")); // false
```

_Listing 2.120: Password strength validation using lookahead assertions._

---

## 2.27 Form Validation with Regular Expressions

The following example demonstrates a complete form with regex-based validation for name, email, phone number, and password:

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Form Validation with Regex</title>
  </head>
  <body>
    <form onsubmit="handleSubmit(event)" name="myForm">
      <label for="name">Name: </label>
      <input type="text" id="name" name="name" placeholder="Name" />
      <br /><br />
      <label for="email">Email: </label>
      <input type="email" id="email" name="email" placeholder="Email" />
      <br /><br />
      <label for="phone">Phone: </label>
      <input type="number" id="phone" name="phone" placeholder="Phone Number" />
      <br /><br />
      <label for="password">Password: </label>
      <input
        type="password"
        id="password"
        name="password"
        placeholder="Password"
      />
      <br /><br />
      <button type="submit">Submit</button>
    </form>

    <script>
      function handleSubmit(event) {
        event.preventDefault();

        const form = document.forms["myForm"];
        const formData = new FormData(form);

        const name = formData.get("name").trim();
        const email = formData.get("email").trim();
        const phone = formData.get("phone");
        const password = formData.get("password").trim();

        if (!name) return alert("Name is required");
        if (!email) return alert("Email is required");

        const emailRegex = /^[a-zA-Z0-9\.\-_]+@[a-zA-Z0-9\.\-]+\.[a-zA-Z]{2,}$/;
        if (!emailRegex.test(email)) return alert("Please enter a valid email");

        if (!phone) return alert("Phone Number is required");

        const phoneRegex = /^(?:9\d{9}|01\d{7})$/;
        if (!phoneRegex.test(phone))
          return alert("Please enter a valid phone number");

        if (!password) return alert("Password is required");

        const passwordRegex =
          /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^a-zA-Z\d\s]).{8,}$/;
        if (!passwordRegex.test(password)) {
          return alert(
            "Password must be at least 8 characters long with at least " +
              "one uppercase letter, one lowercase letter, one number, and one symbol",
          );
        }

        console.log("Form data:", { name, email, password });
        alert("Form submitted successfully!");
      }
    </script>
  </body>
</html>
```

_Listing 2.121: Complete form with regex-based validation._

---

## 2.28 Immediately Invoked Function Expressions (IIFE)

An Immediately Invoked Function Expression (IIFE) is a function that executes immediately after it is defined. IIFEs are used to avoid polluting the global scope and to create private, encapsulated scopes for variables.

```javascript
// IIFE with function declaration syntax
(function () {
  let message = "Hello from IIFE!";
  console.log(message);
})();

// IIFE with arrow function syntax
(() => {
  let message = "Hello from arrow IIFE!";
  console.log(message);
})();
```

_Listing 2.122: IIFE syntax using function declaration and arrow function._

**Use case — avoiding global variable conflicts:**

```html
<script>
  var globalVar = "Outside";

  (function () {
    var globalVar = "Inside";
    console.log("IIFE: " + globalVar); // "Inside"
  })();

  console.log("Global: " + globalVar); // "Outside"
</script>
```

_Listing 2.123: IIFE creating a private scope to avoid global conflicts._

Before the introduction of `let`, `const`, and modules in ES6, IIFEs were the primary mechanism for creating private variable scopes. They remain useful for immediately-executing initialisation code and for wrapping asynchronous operations (as seen in Section 2.22.5 with async IIFEs).

---

## 2.29 Practical Exercises

### 2.29.1 Basic Arithmetic Calculator

![Calculator](/images/unit-2/calculator1.webp "Basic Arithmetic Calculator")

The following example implements a calculator that performs arithmetic operations (addition, subtraction, multiplication, division, modulus) based on user input:

```html
<html>
  <head>
    <title>Basic Arithmetic Functions</title>
    <style>
      body {
        text-align: center;
        margin-top: 50px;
      }
      input,
      button {
        margin: 10px;
        padding: 10px;
        font-size: 16px;
      }
      #container {
        display: inline-block;
        border: 2px solid black;
        padding: 20px;
        border-radius: 15px;
      }
    </style>
  </head>
  <body>
    <div id="container">
      <h2>Basic Arithmetic Functions</h2>
      <input type="number" id="operand1" placeholder="Operand" /><br />
      <input type="number" id="operand2" placeholder="Operand" /><br />
      <button onclick="calculate('add')">Add</button>
      <button onclick="calculate('sub')">Sub</button>
      <button onclick="calculate('mul')">Mul</button><br />
      <button onclick="calculate('div')">Div</button>
      <button onclick="calculate('mod')">Mod</button><br />
      <h3>Result:</h3>
      <input type="text" id="result" readonly />
    </div>

    <script>
      function calculate(operation) {
        const op1 = parseFloat(document.getElementById("operand1").value);
        const op2 = parseFloat(document.getElementById("operand2").value);
        let res;

        if (isNaN(op1) || isNaN(op2)) {
          res = "Invalid input";
        } else {
          switch (operation) {
            case "add":
              res = op1 + op2;
              break;
            case "sub":
              res = op1 - op2;
              break;
            case "mul":
              res = op1 * op2;
              break;
            case "div":
              res = op2 !== 0 ? op1 / op2 : "Divide by 0 error";
              break;
            case "mod":
              res = op2 !== 0 ? op1 % op2 : "Divide by 0 error";
              break;
          }
        }

        document.getElementById("result").value = res;
      }
    </script>
  </body>
</html>
```

_Listing 2.124: Basic arithmetic calculator using DOM manipulation and switch statement._

### 2.29.2 Grid-Based Calculator

![Calculator](/images/unit-2/calculator.webp "Grid-Based Calculator")

The following example implements a grid-based calculator with number and operator buttons:

```html
<html>
  <head>
    <title>Basic Calculator</title>
    <style>
      * {
        box-sizing: border-box;
      }
      body {
        align-content: center;
      }
      .calculator {
        border: 5px solid #aea3b0;
        padding: 10px;
        width: 350px;
        margin: 0 auto;
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 5px;
        background: #8e7f8e;
      }
      input {
        height: 40px;
        font-size: 20px;
        grid-column: 1 / 4;
        background: #aea3b0;
        outline: none;
        border: none;
        color: #333;
      }
      button {
        height: 40px;
        cursor: pointer;
        background: #aea3b0;
        border: none;
        border-radius: 2px;
        color: #333;
      }
    </style>
  </head>
  <body>
    <div class="calculator">
      <input type="text" id="display" readonly />
      <button onclick="clearDisplay()">C</button>
      <button onclick="appendNumber('1')">1</button>
      <button onclick="appendNumber('2')">2</button>
      <button onclick="appendNumber('3')">3</button>
      <button onclick="appendOperator('+')">+</button>
      <button onclick="appendNumber('4')">4</button>
      <button onclick="appendNumber('5')">5</button>
      <button onclick="appendNumber('6')">6</button>
      <button onclick="appendOperator('-')">-</button>
      <button onclick="appendNumber('7')">7</button>
      <button onclick="appendNumber('8')">8</button>
      <button onclick="appendNumber('9')">9</button>
      <button onclick="appendNumber('10')">10</button>
      <button onclick="appendNumber('0')">0</button>
      <button onclick="appendOperator('*')">*</button>
      <button onclick="appendOperator('/')">/</button>
      <button onclick="calculate()">=</button>
    </div>

    <script>
      function appendNumber(num) {
        document.getElementById("display").value += num;
      }

      function appendOperator(op) {
        const display = document.getElementById("display");
        const lastChar = display.value.slice(-1);
        if ("+-*/".includes(lastChar)) return;
        display.value += op;
      }

      function clearDisplay() {
        document.getElementById("display").value = "";
      }

      function calculate() {
        const display = document.getElementById("display");
        try {
          display.value = eval(display.value);
        } catch {
          display.value = "Error";
        }
      }
    </script>
  </body>
</html>
```

_Listing 2.125: Grid-based calculator with dynamic display._

### 2.29.3 Background Colour Changer

The following example changes the page background colour every second using `setInterval` and random hex colour generation:

```html
<html>
  <head>
    <title>Change Background Color</title>
  </head>
  <body>
    <script>
      function getRandomColor() {
        const letters = "0123456789ABCDEF";
        let color = "#";
        for (let i = 0; i < 6; i++) {
          color += letters[Math.floor(Math.random() * 16)];
        }
        return color;
      }

      setInterval(() => {
        document.body.style.backgroundColor = getRandomColor();
      }, 1000);
    </script>
  </body>
</html>
```

_Listing 2.126: Automatic background colour change using setInterval._

### 2.29.4 Image Hover Description

The following example changes a paragraph's description when the user hovers over an image, using `onmouseover` and `onmouseout` events:

```html
<html>
  <head>
    <title>Image Description Change</title>
    <style>
      img {
        width: 200px;
      }
    </style>
  </head>
  <body>
    <img
      src="https://www.bidursapkota.com.np/images/profile3.webp"
      alt="Sample Image"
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

_Listing 2.127: Dynamic paragraph text on image hover._

### 2.29.5 Dynamic Dropdown Menu

The following example creates a navigation bar with a dropdown submenu that toggles visibility when clicked:

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>JS Dynamic Menu</title>
    <style>
      nav {
        background: #333;
      }
      nav ul {
        list-style: none;
        padding: 10px;
        gap: 20px;
      }
      nav > ul {
        display: flex;
        gap: 20px;
      }
      nav li {
        position: relative;
      }
      nav a {
        color: white;
        text-decoration: none;
        padding: 6px 8px;
        display: inline-block;
      }
      nav a:hover {
        text-decoration: underline;
      }
      .dropdown {
        position: absolute;
        top: 32px;
        left: 0;
        background: white;
        min-width: 200px;
        border: 1px solid #ccc;
      }
      .dropdown.hide {
        display: none;
      }
      .dropdown a {
        color: black;
        padding: 8px 10px;
      }
    </style>
  </head>
  <body>
    <nav>
      <ul>
        <li><a href="/home">Home</a></li>
        <li id="services">
          <a href="#">Services</a>
          <ul class="dropdown hide" id="servicesSubMenu">
            <li><a href="/services/web">Web Development</a></li>
            <li><a href="/services/mobile">Mobile Apps</a></li>
            <li><a href="/services/seo">SEO</a></li>
          </ul>
        </li>
        <li><a href="/about">About</a></li>
        <li><a href="/contact">Contact</a></li>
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

_Listing 2.128: Dynamic dropdown menu using classList.toggle._

### 2.29.6 Modal Popup

The following example implements a simple modal dialog that opens and closes on button clicks:

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Modal Popup</title>
    <style>
      .modal {
        display: none;
        position: fixed;
        inset: 0;
        background: rgba(0, 0, 0, 0.5);
      }
      .modal-content {
        background: white;
        padding: 20px;
        width: 200px;
        margin: 100px auto;
        text-align: center;
      }
    </style>
  </head>
  <body>
    <button onclick="openModal()">Open Modal</button>

    <div id="modal" class="modal">
      <div class="modal-content">
        <p>This is a modal</p>
        <button onclick="closeModal()">Close</button>
      </div>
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

_Listing 2.129: Modal popup with open and close functionality._

### 2.29.7 Background Colour Selector with Radio Buttons

The following example changes the page background colour based on which radio button the user selects:

```html
<html>
  <head>
    <title>Background Color Selector</title>
    <style>
      body {
        margin: 0;
        padding: 20px;
        min-height: 100vh;
      }
    </style>
  </head>
  <body>
    <h1>Choose Background Color</h1>
    <form id="form">
      <input type="radio" id="green" name="color" value="green" />
      <label for="green">Green</label><br /><br />
      <input type="radio" id="red" name="color" value="red" />
      <label for="red">Red</label><br /><br />
      <input type="radio" id="blue" name="color" value="blue" />
      <label for="blue">Blue</label><br /><br />
      <input type="radio" id="black" name="color" value="black" />
      <label for="black">Black</label>
    </form>

    <script>
      const radioButtons = document.querySelectorAll('input[name="color"]');

      radioButtons.forEach((radio) => {
        radio.addEventListener("change", function () {
          if (this.checked) {
            document.body.style.backgroundColor = this.value;
          }
        });
      });
    </script>
  </body>
</html>
```

_Listing 2.130: Background colour selection using radio buttons and event listeners._

### 2.29.8 Name Reverser

The following example accepts a user's first and last name and displays them in reverse order:

```html
<html>
  <head>
    <title>Name Reverser</title>
  </head>
  <body>
    <h1>Name Reverser</h1>
    <input type="text" id="firstName" placeholder="Enter your first name" />
    <br /><br />
    <input type="text" id="lastName" placeholder="Enter your last name" />
    <br /><br />
    <button onclick="reverseName()">Reverse Name</button>
    <br /><br />
    <div id="result"></div>

    <script>
      function reverseName() {
        var firstName = document.getElementById("firstName").value.trim();
        var lastName = document.getElementById("lastName").value.trim();

        if (firstName === "" || lastName === "") {
          alert("Please enter both first and last name!");
          return;
        }

        var reversedName = lastName + " " + firstName;
        document.getElementById("result").innerHTML =
          "Reversed Name: " + reversedName;
      }

      document.addEventListener("keypress", function (event) {
        if (event.key === "Enter") {
          reverseName();
        }
      });
    </script>
  </body>
</html>
```

_Listing 2.131: Name reverser using DOM manipulation._

### 2.29.9 Word Highlighter

The following example highlights all words longer than 8 characters with a red background:

```html
<html>
  <head>
    <title>Word Highlighter</title>
  </head>
  <body>
    <h1>Word Highlighter</h1>
    <p id="paragraph">
      Lorem ipsum, dolor sit amet consectetur adipisicing elit. Praesentium
      tenetur esse velit expedita dolor mollitia libero explicabo, quam porro
      tempora perferendis qui suscipit tempore temporibus hic voluptatem!
      Eligendi, ad corrupti?
    </p>

    <button onclick="highlightLongWords()">
      Highlight Words Over 8 Characters
    </button>

    <script>
      function highlightLongWords() {
        const paragraph = document.getElementById("paragraph");
        const text = paragraph.innerText;
        const words = text.split(" ");

        const highlightedText = words
          .map((word) => {
            if (word.length > 8) {
              return `<mark style="background: red">${word}</mark>`;
            }
            return word;
          })
          .join(" ");

        paragraph.innerHTML = highlightedText;
      }
    </script>
  </body>
</html>
```

_Listing 2.132: Highlighting long words using string manipulation and innerHTML._

---

## 2.30 Questions — JavaScript

1. What is JavaScript? What are the potential platforms where JavaScript can be used?
2. Explain the key features of JavaScript.
3. Differentiate between client-side and server-side scripting. What is the need for client-side scripting?
4. What are the different ways to include JavaScript in an HTML document? Explain with examples.
5. What is the `<noscript>` element? Explain with an example.
6. What is `NaN` in JavaScript? When does it occur? Give examples and explain how to detect it.
7. Explain the concept, structure, and importance of the Document Object Model (DOM).
8. Explain different methods available to access DOM elements using ID, class name, tag name, and CSS selectors with suitable examples.
9. Write JavaScript code to print the smallest and largest numbers among 10 elements of an array.
10. Write a program that includes a variadic function `sum()` which adds an arbitrary list of parameters. For example, `sum(1, 2)` should return `3`, and `sum(1, 3, 4)` should return `8`.
11. What is an arrow function? Write JavaScript code to calculate the factorial of a given number using an arrow function.
12. Write a program that displays continuous time on a web page in the format HH:MM:SS.
13. What is a dialog box? Explain the different dialog boxes (`alert`, `confirm`, `prompt`) with suitable examples in JavaScript.
14. What is a JavaScript event? Explain with an example.
15. What is an event object? Explain its properties and methods with examples.
16. Illustrate how an event handler responds to a particular event on a web page.
17. Create a form to input Name, Gender, Hobbies, Appointment Date & Time, Country, Resume, Email, Password, and Confirm Password. Validate all fields using JavaScript: all fields are required; appointment date cannot be in the past; resume must be PDF, Word, or image with size less than 2 MB; email must include `@`; password must be at least 6 characters; password and confirm password must match.
18. Create a form to input Name, Email, Phone, and Password. Validate using regular expressions: all fields are required; email must be valid; phone must match `9*********` or `01*******`; password must be at least 8 characters with at least one uppercase, one lowercase, one digit, and one symbol.
19. Create an HTML signup form with fields Name, Email, Password, and Age. Validate using JavaScript: all fields must not be empty; email must be valid; password must be at least 6 characters, start with an alphabet, and end with a digit; age must be between 8 and 60. **Hint**: passwordRegex = `/^[a-zA-Z][a-zA-Z\d]{4,}\d$/`
20. What are the major differences between sessions and cookies? Compare `sessionStorage` and `localStorage`.
21. What is an Immediately Invoked Function Expression (IIFE)? Explain with a suitable example.
22. Design a form in HTML that performs basic arithmetic operations (addition, subtraction, multiplication, division, modulus) and displays the result using JavaScript.
23. Write JavaScript code to change the background colour of a web page every second.
24. Create an HTML page containing a division with an image and its description in a paragraph. Write JavaScript functions to change the description on `onmouseover` and `onmouseout` events.
25. How can you create a dynamic dropdown menu using HTML, CSS, and JavaScript that toggles a submenu when a menu item is clicked?
26. How can you create a simple modal popup using HTML, CSS, and JavaScript that opens and closes on button clicks?
27. Write HTML and JavaScript code to design a form with radio buttons for colours (green, red, blue, black). Write JavaScript to change the page background colour when the user selects a radio button.
28. Write JavaScript that accepts a user's first and last name and prints them in reverse order with a space between them.
29. Write a JavaScript program that highlights all words over 8 characters long with a red background.

---

## 2.31 jQuery

### 2.31.1 Introduction to jQuery

jQuery is a fast, lightweight JavaScript library that simplifies HTML document manipulation, event handling, animation, and asynchronous server communication (AJAX). Created by John Resig in 2006, jQuery provides a concise, cross-browser API built on top of standard JavaScript. Its core philosophy—"write less, do more"—enables developers to accomplish complex DOM operations, event management, and animation tasks with significantly less code than equivalent vanilla JavaScript.

jQuery abstracts away browser inconsistencies that historically plagued web development. The same jQuery code executes identically across different browsers (Chrome, Firefox, Safari, Internet Explorer, Edge), eliminating the need for browser-specific workarounds. Although modern JavaScript and browser APIs have reduced the necessity of jQuery for new projects, the library remains widely used in legacy codebases and continues to be a valuable pedagogical tool for understanding DOM manipulation concepts.

**Primary uses of jQuery include:**

- **DOM manipulation** — Selecting and modifying HTML elements using concise CSS-style selectors.
- **Event handling** — Attaching handlers for user interactions such as clicks, hovers, key presses, and form submissions.
- **Animation and effects** — Creating visual transitions including fading, sliding, and custom property animations.
- **AJAX communication** — Sending and receiving data from a server asynchronously without requiring a full page reload.
- **Cross-browser compatibility** — Providing a uniform API that functions consistently across different browser environments.
- **Form validation and UI enhancement** — Simplifying common user interface tasks through built-in methods and an extensive plugin ecosystem.

### 2.31.2 JavaScript versus jQuery

It is important to understand that jQuery is not a separate language—it is a library written in JavaScript. The relationship is analogous to that between a programming language and a framework built upon it. Any operation performed using jQuery can also be accomplished using vanilla JavaScript; jQuery simply provides a more concise syntax.

_Table 2.6: Comparison of JavaScript and jQuery._

| Feature                   | **JavaScript**                                        | **jQuery**                                      |
| :------------------------ | :---------------------------------------------------- | :---------------------------------------------- |
| **Type**                  | A programming language                                | A library built with JavaScript                 |
| **Syntax**                | More verbose and explicit                             | Shorter and more concise                        |
| **DOM Manipulation**      | Uses `document.getElementById()` or `querySelector()` | Uses `$("#id")`, `$(".class")`                  |
| **Browser Compatibility** | May require additional code for older browsers        | Handles compatibility automatically             |
| **AJAX and Animations**   | Manual implementation required                        | Built-in methods such as `.ajax()`, `.fadeIn()` |
| **Learning Curve**        | Requires deeper understanding of browser APIs         | Lower barrier to entry for beginners            |

The following example illustrates the syntactic difference between native JavaScript and jQuery for a simple DOM operation:

```javascript
// Native JavaScript
document.getElementById("myElement").style.display = "none";

// jQuery equivalent
$("#myElement").hide();
```

_Listing 2.133: Comparison of native JavaScript and jQuery syntax for hiding an element._

### 2.31.3 Including jQuery in a Project

Before using jQuery, the library must be loaded into the HTML document. There are two standard approaches.

**CDN (Content Delivery Network):** The library is loaded from an external server. This approach benefits from browser caching across different websites that use the same CDN resource:

```html
<script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
```

_Listing 2.134: Including jQuery via CDN._

**Local hosting:** The library file is downloaded and served from the project's own directory structure:

```html
<script src="js/jquery-3.6.0.min.js"></script>
```

_Listing 2.135: Including a locally hosted jQuery file._

### 2.31.4 The Document Ready Handler

jQuery code that manipulates the DOM must execute only after the DOM has been fully constructed by the browser. The `$(document).ready()` method ensures that the enclosed code runs only when the DOM is ready for manipulation, analogous to the native `DOMContentLoaded` event:

```javascript
// Full syntax
$(document).ready(function () {
  // jQuery code executes after the DOM is fully loaded
});

// Shorthand syntax
$(function () {
  // Equivalent to $(document).ready()
});
```

_Listing 2.136: The document ready handler in full and shorthand syntax._

### 2.31.5 Selectors

Selectors are the foundation of jQuery. They identify the DOM elements upon which operations will be performed. jQuery selectors use the same syntax as CSS selectors, enclosed within the `$()` function (also known as the jQuery function or factory function).

#### Basic Selectors

Basic selectors target elements by their ID, class name, or tag name:

```javascript
// Select by ID (returns a single element)
$("#myId");

// Select by class name (returns all matching elements)
$(".myClass");

// Select by tag name (returns all matching elements)
$("p");
```

_Listing 2.137: Basic jQuery selectors._

#### Attribute Selectors

Attribute selectors target elements based on the presence or value of HTML attributes:

```javascript
// Elements possessing a specific attribute
$("[data-toggle]");

// Elements with a specific attribute value
$('[data-toggle="modal"]');
$("img[alt='profile picture']");

// Combining attribute and pseudo-class selectors
$("input[name='gender']:checked");
```

_Listing 2.138: Attribute selectors._

#### Hierarchy Selectors

Hierarchy selectors target elements based on their positional relationship within the DOM tree:

```javascript
// Descendant selector — all <p> elements inside any <div>, at any depth
$("div p");

// Child selector — only direct <p> children of <div>
$("div > p");
```

_Listing 2.139: Hierarchy selectors._

#### Pseudo-Class Selectors

Pseudo-class selectors filter elements based on their position, state, or visibility:

```javascript
// Positional pseudo-classes
$("li:first"); // First <li> element in the document
$("li:last"); // Last <li> element in the document

// Index-based pseudo-classes (zero-indexed)
$("tr:even"); // Even-indexed table rows (0, 2, 4, …)
$("tr:odd"); // Odd-indexed table rows (1, 3, 5, …)

// Visibility pseudo-classes
$(":visible"); // All currently visible elements
$(":hidden"); // All currently hidden elements
```

_Listing 2.140: Pseudo-class selectors._

#### Combined Selector Example

The following complete example demonstrates the use of multiple selector types within a single document:

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>jQuery Selectors Example</title>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <style>
      .highlight {
        background-color: yellow;
      }
      p,
      table {
        border-collapse: collapse;
      }
      td {
        border: 1px solid #aaa;
      }
    </style>
  </head>
  <body>
    <h2>jQuery Selector Examples</h2>

    <!-- Basic Selectors -->
    <div id="myId">This is selected by <b>ID</b>.</div>
    <div class="myClass">This is selected by <b>Class</b>.</div>
    <p>This is selected by <b>Element</b>.</p>

    <hr />

    <!-- Attribute Selectors -->
    <button data-toggle="modal">Open Modal</button>
    <br />
    <label
      ><input type="radio" name="gender" value="male" checked /> Male</label
    >
    <label><input type="radio" name="gender" value="female" /> Female</label>

    <hr />

    <!-- Hierarchy Selectors -->
    <div>
      <p>Paragraph inside div (descendant)</p>
      <span><p>Nested paragraph (still descendant)</p></span>
      <p>Direct child paragraph</p>
    </div>

    <hr />

    <!-- Pseudo-Class Selectors -->
    <ul>
      <li>First item</li>
      <li>Second item</li>
      <li>Third item</li>
    </ul>

    <table>
      <tr>
        <td>Row 1</td>
      </tr>
      <tr>
        <td>Row 2</td>
      </tr>
      <tr>
        <td>Row 3</td>
      </tr>
    </table>

    <p style="display: none">This paragraph is hidden</p>

    <script>
      $(document).ready(function () {
        // Basic selectors
        $("#myId").addClass("highlight");
        $(".myClass").addClass("highlight");
        $("p").first().addClass("highlight");

        // Attribute selectors
        $("[data-toggle]").addClass("highlight");
        $('[data-toggle="modal"]').text(
          "Changed button text by Attribute selector",
        );
        $("input[name='gender']:checked").parent().addClass("highlight");

        // Hierarchy selectors
        $("div p").eq(0).addClass("highlight");
        $("div > p").last().addClass("highlight");

        // Pseudo-class selectors
        $("li:first").addClass("highlight");
        $("li:last").addClass("highlight");
        $("tr:even").addClass("highlight");
        $("tr:odd").css("background-color", "#d0f0d0");
        $(":visible").first().css("border", "2px solid blue");
        $("p:hidden").show().css("color", "red");
      });
    </script>
  </body>
</html>
```

_Listing 2.141: Complete example demonstrating basic, attribute, hierarchy, and pseudo-class selectors._

### 2.31.6 DOM Manipulation

jQuery provides a comprehensive set of methods for reading and modifying the content, attributes, classes, and styles of DOM elements.

#### Getting and Setting Content

The `.text()`, `.html()`, and `.val()` methods retrieve or update the textual content, HTML content, and form element values, respectively. When called without arguments, these methods act as getters; when called with an argument, they act as setters:

```javascript
// Get and set text content
$("#myDiv").text(); // Returns the text content
$("#myDiv").text("New text"); // Sets the text content

// Get and set HTML content
$("#myDiv").html(); // Returns the inner HTML
$("#myDiv").html("<p>New HTML</p>"); // Sets the inner HTML

// Get and set form input values
$("#myInput").val(); // Returns the input value
$("#myInput").val("New value"); // Sets the input value
```

_Listing 2.142: Getting and setting content with jQuery._

#### Working with Attributes

The `.attr()` method reads or writes HTML attributes. The `.removeAttr()` method removes an attribute entirely:

```javascript
// Get an attribute value
$("#myImg").attr("src");

// Set a single attribute
$("#myImg").attr("src", "new-image.jpg");

// Set multiple attributes simultaneously
$("#myImg").attr({
  src: "new-image.jpg",
  alt: "New image description",
});

// Remove an attribute
$("#myImg").removeAttr("alt");
```

_Listing 2.143: Reading, writing, and removing element attributes._

#### Manipulating CSS Classes

jQuery provides dedicated methods for adding, removing, toggling, and checking CSS classes on elements:

```javascript
// Add a single class
$(".myElement").addClass("active");

// Remove a class
$(".myElement").removeClass("active");

// Toggle a class (add if absent, remove if present)
$(".myElement").toggleClass("active");

// Check whether an element has a specific class
$(".myElement").hasClass("active"); // Returns true or false

// Add multiple classes simultaneously
$(".myElement").addClass("class1 class2 class3");
```

_Listing 2.144: CSS class manipulation methods._

#### Manipulating Inline Styles

The `.css()` method reads or writes inline CSS properties:

```javascript
// Get a CSS property value
$("#myDiv").css("color");

// Set a single CSS property
$("#myDiv").css("color", "red");

// Set multiple CSS properties simultaneously
$("#myDiv").css({
  color: "red",
  "font-size": "16px",
  "background-color": "blue",
});
```

_Listing 2.145: Reading and setting inline CSS styles._

#### Creating and Inserting Elements

New DOM elements can be created using the jQuery function and inserted into the document at various positions relative to existing elements:

```javascript
// Create a new element with content
var newDiv = $("<div>Hello World</div>");

// Create a new element with attributes
var newP = $("<p>", {
  text: "Paragraph text",
  class: "my-class",
  id: "my-id",
});

// Insert content at the end of the target element's children
$(".container").append("<p>Added at end</p>");

// Insert content at the beginning of the target element's children
$(".container").prepend("<p>Added at beginning</p>");

// Insert content immediately after the target element
$(".element").after("<p>Added after</p>");

// Insert content immediately before the target element
$(".element").before("<p>Added before</p>");
```

_Listing 2.146: Creating and inserting DOM elements._

#### Removing Elements

The `.remove()` method removes the selected element and all its descendants from the DOM. The `.empty()` method removes all child elements while preserving the parent element itself:

```javascript
// Remove the element and its children
$(".element").remove();

// Remove all child elements, keeping the parent
$(".container").empty();
```

_Listing 2.147: Removing elements from the DOM._

#### Traversing Parent and Child Elements

jQuery provides methods for navigating the DOM tree relative to a selected element:

```javascript
// Select the direct parent of the matched element
$(".child").parent();

// Select all direct children of the matched element
$(".parent").children();

// Select only children matching a specific selector
$(".parent").children(".specific-class");
```

_Listing 2.148: DOM traversal methods for parent and child elements._

### 2.31.7 Event Handling

Event handling is one of jQuery's most widely used features. jQuery normalises event handling across browsers and provides a consistent API for attaching, removing, and responding to user interactions.

#### Common Event Methods

jQuery provides shorthand methods for frequently used events:

```javascript
// Click event
$("#button").click(function () {
  alert("Button clicked!");
});

// Mouse events
$("#element").mouseenter(function () {
  /* handler code */
});
$("#element").mouseleave(function () {
  /* handler code */
});

// Keyboard events
$("#input").keyup(function () {
  /* handler code */
});
$("#input").keydown(function () {
  /* handler code */
});
$("#input").keypress(function () {
  /* handler code */
});

// Form events
$("#form").submit(function () {
  /* handler code */
});
$("#input").focus(function () {
  /* handler code */
});
$("#input").blur(function () {
  /* handler code */
});
$("#input").change(function () {
  /* handler code */
});
```

_Listing 2.149: Common jQuery event methods._

#### The Event Object

When an event handler is invoked, jQuery passes a normalised event object as the first argument. This object contains information about the event and provides methods for controlling event propagation:

```javascript
$("#button").click(function (event) {
  event.preventDefault(); // Prevent the default browser action
  event.stopPropagation(); // Stop the event from bubbling up the DOM tree

  console.log("Event type:", event.type); // e.g., "click"
  console.log("Target element:", event.target); // The DOM element that triggered the event
  console.log("Mouse coordinates:", event.pageX, event.pageY);
});
```

_Listing 2.150: Accessing the jQuery event object._

#### Event Handling Example: Hover Effects and Real-Time Input

The following example demonstrates mouse event handling for hover effects and keyboard event handling for real-time input mirroring:

```html
<html>
  <head>
    <title>Events with jQuery</title>
  </head>
  <body>
    <h1>Hello</h1>
    <br /><br />
    <input type="text" placeholder="Type something" />
    <p></p>

    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
    <script>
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

_Listing 2.151: Hover effects and real-time input mirroring using jQuery events._

In this example, the `mouseenter` and `mouseleave` events change the background colour of the `<h1>` element as the mouse pointer enters and leaves it. The `keyup` event on the input field copies the current input value into the paragraph element in real time.

#### Show/Hide Example

The following example demonstrates element visibility toggling using the `.show()`, `.hide()`, and `.toggle()` methods in response to button click events:

```html
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Show/Hide Div Example</title>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <style>
      #myDiv {
        width: 300px;
        height: 150px;
        background-color: lightblue;
        display: none;
        text-align: center;
        font-size: 20px;
        margin-top: 20px;
      }
      button {
        margin-right: 10px;
        padding: 10px 15px;
        font-size: 16px;
      }
    </style>
  </head>
  <body>
    <button id="showBtn">Show</button>
    <button id="hideBtn">Hide</button>
    <button id="toggleBtn">Toggle</button>

    <div id="myDiv">Hello! I am a div</div>

    <script>
      $(document).ready(function () {
        $("#showBtn").click(function () {
          $("#myDiv").show();
        });

        $("#hideBtn").click(function () {
          $("#myDiv").hide();
        });

        $("#toggleBtn").click(function () {
          $("#myDiv").toggle();
        });
      });
    </script>
  </body>
</html>
```

_Listing 2.152: Showing, hiding, and toggling element visibility with jQuery._

### 2.31.8 Effects and Animations

jQuery provides a rich set of built-in methods for creating visual effects and animations. These methods animate CSS properties over a specified duration, creating smooth transitions.

#### Show, Hide, and Toggle

The `.show()`, `.hide()`, and `.toggle()` methods control element visibility. An optional duration parameter (in milliseconds, or the strings `"slow"` and `"fast"`) animates the transition:

```javascript
// Show an element (instantly or animated)
$(".element").show();
$(".element").show(1000); // Animate over 1 second
$(".element").show("slow"); // Predefined speed

// Hide an element
$(".element").hide();
$(".element").hide("fast");

// Toggle visibility
$(".element").toggle();

// Delay before an animation
$(".element").delay(1000).show("slow");
```

_Listing 2.153: Show, hide, and toggle with optional animation durations._

#### Fading Effects

Fading methods animate the opacity of elements:

```javascript
// Fade in (from hidden to fully visible)
$(".element").fadeIn();
$(".element").fadeIn(2000);

// Fade out (from visible to hidden)
$(".element").fadeOut("slow");

// Fade to a specific opacity level
$(".element").fadeTo(1000, 0.5); // Animate to 50% opacity over 1 second

// Toggle between faded in and faded out
$(".element").fadeToggle();
```

_Listing 2.154: Fading effect methods._

#### Sliding Effects

Sliding methods animate the height of elements, creating a sliding motion:

```javascript
// Slide down (reveal the element)
$(".element").slideDown();

// Slide up (conceal the element)
$(".element").slideUp("fast");

// Toggle between slid down and slid up
$(".element").slideToggle(500);
```

_Listing 2.155: Sliding effect methods._

#### Custom Animations

The `.animate()` method allows animation of arbitrary numeric CSS properties. Multiple `.animate()` calls can be chained to create sequential animation queues:

```javascript
// Animate multiple CSS properties simultaneously
$(".element").animate(
  {
    left: "250px",
    opacity: "0.5",
    height: "150px",
    width: "150px",
  },
  1000,
);

// Chain multiple animations (executed sequentially)
$(".element")
  .animate({ left: "250px" }, 1000)
  .animate({ top: "250px" }, 1000)
  .animate({ opacity: 0.5 }, 500);
```

_Listing 2.156: Custom animations using the .animate() method._

#### Animation Example with Looping

The following example demonstrates a looping animation where an element moves horizontally, pauses, and then repeats:

```html
<html>
  <head>
    <title>jQuery Animation</title>
    <style>
      .box {
        background: #000;
        width: 100px;
        height: 100px;
      }
      #box1 {
        position: relative;
        left: 250px;
      }
    </style>
  </head>
  <body>
    <div id="box1" class="box"></div>

    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
    <script>
      $("#box1")
        .animate({ left: "+=250px", top: "150px", opacity: 0.25 }, 2000)
        .delay(2000)
        .animate({ top: 0, opacity: 1 }, 2000, animateLoop);

      function animateLoop() {
        $("#box1")
          .animate({ left: "-=250px" }, 2000)
          .animate({ left: "+=250px" }, 2000, animateLoop);
      }
    </script>
  </body>
</html>
```

_Listing 2.157: Looping animation with .animate() and callback-based recursion._

The animation begins by moving the box to the right while lowering its opacity, pauses for two seconds using `.delay()`, then restores the original position and opacity. The `animateLoop` callback function creates an infinite oscillation effect.

### 2.31.9 Iteration

jQuery provides methods for iterating over collections of DOM elements and JavaScript data structures.

The `.each()` method iterates over a jQuery object (a collection of matched DOM elements), executing a callback function for each element:

```javascript
$(".item").each(function (index, element) {
  console.log("Index:", index);
  console.log("Element:", element);
  console.log("Text:", $(element).text());
});
```

_Listing 2.158: Iterating over matched DOM elements with .each()._

The `$.each()` utility function iterates over arrays and objects. The `$.map()` utility function transforms each element of an array and returns a new array:

```javascript
// Iterating over an array
$.each(["apple", "banana", "orange"], function (index, value) {
  console.log(index + ": " + value);
});

// Transforming an array
var numbers = [1, 2, 3, 4, 5];
var doubled = $.map(numbers, function (value, index) {
  return value * 2;
});
// doubled = [2, 4, 6, 8, 10]
```

_Listing 2.159: Iterating and mapping over arrays with $.each() and $.map()._

### 2.31.10 String Utilities and Object Extension

jQuery provides several utility methods for common operations.

**String trimming:** The `$.trim()` method removes leading and trailing whitespace from a string:

```javascript
var trimmed = $.trim("  hello world  "); // "hello world"
```

_Listing 2.160: Trimming whitespace with $.trim()._

**Object extension:** The `$.extend()` method merges the properties of two or more objects into a target object. This is functionally analogous to the spread operator (`...`) in modern JavaScript:

```javascript
let object1 = { name: "John" };
let object2 = { age: 30, city: "New York" };
let extendedObject = $.extend({}, object1, object2);
// extendedObject = { name: "John", age: 30, city: "New York" }

// Equivalent using modern JavaScript spread syntax:
// let extendedObject = { ...object1, ...object2 };
```

_Listing 2.161: Merging objects with $.extend()._

### 2.31.11 Method Chaining

One of jQuery's most distinctive features is method chaining. Most jQuery methods return the jQuery object itself, allowing multiple method calls to be linked in a single statement. This produces concise, readable code that performs a sequence of operations without intermediate variable assignments:

```javascript
$(".element")
  .addClass("active")
  .css("color", "red")
  .fadeIn(1000)
  .delay(2000)
  .fadeOut(500);
```

_Listing 2.162: Method chaining in jQuery._

In this example, a single chain of method calls adds a CSS class, changes the text colour, fades the element in over one second, waits two seconds, and then fades it out over half a second.

### 2.31.12 AJAX with jQuery

AJAX (Asynchronous JavaScript and XML) is a technique that enables web pages to communicate with a server asynchronously—exchanging data in the background without requiring a full page reload. jQuery greatly simplifies AJAX operations through its `$.ajax()` method and several shorthand methods.

**Benefits of AJAX:**

- **Asynchronous communication** — Parts of a web page can be updated without refreshing the entire page, enabling features such as live search, chat applications, and auto-saving.
- **Reduced server load and bandwidth usage** — Only the necessary data is transmitted, rather than an entire HTML document.
- **Improved user experience** — The elimination of full page reloads makes web applications feel more responsive, approaching the fluidity of desktop applications.
- **Faster interaction** — Data exchanges are smaller and handled in the background, resulting in quicker response times.
- **Multiple data format support** — AJAX supports JSON (the most common format), XML, HTML, and plain text.

The following example demonstrates a basic AJAX GET request using jQuery:

```html
<html>
  <head>
    <title>AJAX Example (jQuery)</title>
    <script src="https://code.jquery.com/jquery-3.7.1.min.js"></script>
  </head>

  <script>
    function loadContent() {
      $.ajax({
        url: "https://jsonplaceholder.typicode.com/posts",
        method: "GET",
        success: function (data) {
          $("#content").empty();

          data.forEach(function (post) {
            $("#content").append(
              `<p><strong>${post.id}:</strong> ${post.title}</p>`,
            );
          });
        },
        error: function (error) {
          console.error("Error fetching posts:", error);
          $("#content").text("Error fetching posts");
        },
      });
    }
  </script>

  <body>
    <h1>AJAX Demo (jQuery)</h1>
    <button onclick="loadContent()">Load Content</button>
    <div id="content"></div>
  </body>
</html>
```

_Listing 2.163: Fetching and displaying data from a REST API using jQuery AJAX._

In this example, clicking the "Load Content" button triggers an asynchronous GET request to a public REST API. The `success` callback processes the returned JSON data and appends formatted post titles to the `#content` container. The `error` callback handles any network or server errors gracefully.

### 2.31.13 Form Handling and Validation with jQuery

Form validation is a critical aspect of web application development. Client-side validation using jQuery provides immediate feedback to the user, reduces unnecessary server requests, and improves the overall user experience. The following example demonstrates comprehensive form validation covering required fields, date constraints, file type and size restrictions, email and phone number format validation using regular expressions, and password strength enforcement.

**Form Layout:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Form Validation (jQuery)</title>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
  </head>
  <body>
    <form id="myForm">
      <label for="name">Name: </label>
      <input type="text" id="name" name="name" placeholder="Name" />
      <br /><br />

      <label>Gender: </label>
      <input type="radio" name="gender" id="male" value="M" />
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

      <label for="appointment">Appointment Date &amp; Time: </label>
      <input type="datetime-local" id="appointment" name="appointment" />
      <br /><br />

      <label for="country">Country: </label>
      <select id="country" name="country">
        <option value="">-- Select --</option>
        <option value="Nepal">Nepal</option>
        <option value="India">India</option>
        <option value="USA">USA</option>
      </select>
      <br /><br />

      <label for="email">Email: </label>
      <input type="email" id="email" name="email" placeholder="Email" />
      <br /><br />

      <label for="phone">Phone: </label>
      <input type="number" id="phone" name="phone" placeholder="Phone Number" />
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
      />
      <br /><br />

      <label for="confirmPassword">Confirm Password: </label>
      <input
        type="password"
        id="confirmPassword"
        name="confirmPassword"
        placeholder="Confirm Password"
      />
      <br /><br />

      <button type="submit">Submit</button>
    </form>
  </body>
</html>
```

_Listing 2.164: HTML form layout with diverse input types._

**Validation Script:**

```html
<script>
  $(document).ready(function () {
    $("#myForm").on("submit", function (e) {
      e.preventDefault();

      const name = $.trim($("#name").val());
      const gender = $("input[name='gender']:checked").val();
      const hobbies = $("input[name='hobbies']:checked")
        .map(function () {
          return this.value;
        })
        .get();
      const appointment = $("#appointment").val();
      const country = $("#country").val();
      const phone = $.trim($("#phone").val());
      const email = $.trim($("#email").val());
      const resume = $("#resume")[0].files[0];
      const password = $.trim($("#password").val());
      const confirmPassword = $.trim($("#confirmPassword").val());

      if (!name) return alert("Name is required");
      if (!gender) return alert("Please select gender");
      if (!hobbies.length) return alert("Please select at least one hobby");

      if (!appointment) return alert("Please select appointment");
      const now = new Date();
      const selectedDate = new Date(appointment);
      if (selectedDate < now)
        return alert("Appointment date & time cannot be in the past");

      if (!country) return alert("Please select country");

      if (!email) return alert("Email is required");
      const emailRegex = /^[a-zA-Z0-9._-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
      if (!emailRegex.test(email)) return alert("Please enter a valid email");

      if (!phone) return alert("Phone Number is required");
      const phoneRegex = /^(?:9\d{9}|01\d{7})$/;
      if (!phoneRegex.test(phone))
        return alert("Please enter a valid phone number");

      if (!resume) return alert("Please upload resume");
      const allowedExtensions = ["pdf", "jpg", "jpeg", "png", "doc", "docx"];
      const extension = resume.name.split(".").pop().toLowerCase();
      if (!allowedExtensions.includes(extension))
        return alert("Unsupported file format");

      const maxSize = 2 * 1024 * 1024; // 2 MB
      if (resume.size > maxSize)
        return alert("File size should be less than 2MB");

      if (!password) return alert("Password is required");
      const passwordRegex =
        /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^a-zA-Z\d\s]).{8,}$/;
      if (!passwordRegex.test(password))
        return alert(
          "Password must be at least 8 characters long and include " +
            "one uppercase letter, one lowercase letter, one number, and one symbol",
        );

      if (password !== confirmPassword)
        return alert("Password and Confirm Password did not match");

      alert("Form submitted successfully!");
      console.log({
        name,
        gender,
        hobbies,
        appointment,
        country,
        phone,
        email,
        resume,
        password,
        confirmPassword,
      });
    });
  });
</script>
```

_Listing 2.165: Comprehensive jQuery form validation script._

The validation logic proceeds sequentially through each field: it verifies that required fields are not empty, checks that the appointment date is not in the past by comparing with the current `Date` object, validates the uploaded file's extension and size, tests the email and phone number against regular expression patterns, enforces password complexity requirements, and confirms that the password and confirmation fields match.

---

## 2.32 Questions — jQuery

1. What is jQuery? What is the use of jQuery?
2. How does jQuery differ from native JavaScript? Compare the two with examples.
3. Discuss different types of jQuery selectors with examples.
4. Illustrate different types of selectors in jQuery with an appropriate example.
5. Write a sample program to show and hide a `<div>` element using jQuery.
6. Explain jQuery effects and animations with examples of fading, sliding, and custom animations.
7. Create a form to input Name, Gender, Hobbies, Appointment Date & Time, Country, Resume, Email, Password, and Confirm Password. All fields are required. Appointment date cannot be in the past. Resume should be either PDF, MS Word, or image with file size less than 2 MB. Email should be valid. Phone number should be valid. Password must be at least 8 characters long with at least one lowercase letter, one uppercase letter, one number, and one symbol. Password and Confirm Password should match. Validate the form using jQuery.

---
