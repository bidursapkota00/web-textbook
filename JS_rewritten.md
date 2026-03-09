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

_Listing 2.29: if-else conditional branching._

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

_Listing 2.30: Switch statement with multiple cases._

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

_Listing 2.31: The for loop._

**The while loop** executes a block as long as its condition remains truthy. The condition is evaluated before each iteration:

```javascript
let count = 1;
while (count <= 3) {
  console.log("While loop count: " + count);
  count++;
}
```

_Listing 2.32: The while loop._

**The do-while loop** is similar to the `while` loop, except that the condition is evaluated after each iteration, guaranteeing at least one execution:

```javascript
let num = 1;
do {
  console.log("Do-while count: " + num);
  num++;
} while (num <= 3);
```

_Listing 2.33: The do-while loop._

---

## 2.11 Arrays and Iteration

### 2.11.1 Array Creation and Manipulation

An array is an ordered, indexed collection of values. Arrays in JavaScript are dynamic—they can grow and shrink, and they may contain values of mixed types:

```javascript
let fruits = ["apple", "banana", "orange"];
let numbers = [1, 2, 3, 4, 5];
let mixed = ["text", 42, true, null];
```

_Listing 2.34: Array creation with different value types._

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

_Listing 2.35: Array manipulation methods._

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

_Listing 2.36: Array iteration with forEach._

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

_Listing 2.37: for...in and for...of loop comparison._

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

_Listing 2.38: Finding minimum and maximum values using a loop._

Alternatively, the `Math.min()` and `Math.max()` functions can be used with the spread operator:

```javascript
const smallest = Math.min(...numbers);
const largest = Math.max(...numbers);
```

_Listing 2.39: Finding minimum and maximum values using Math functions._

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

_Listing 2.40: Function declaration and invocation._

Function declarations are hoisted, meaning they can be called before their definition appears in the source code.

### 2.12.2 Function Expressions

A function expression assigns an (optionally anonymous) function to a variable:

```javascript
let multiply = function (a, b) {
  return a * b;
};

console.log(multiply(4, 5)); // 20
```

_Listing 2.41: Function expression._

Function expressions are not hoisted — they cannot be called before the variable assignment is executed.

### 2.12.3 Arrow Functions

Arrow functions (introduced in ES6) provide a concise syntax for writing function expressions:

```javascript
let add = (a, b) => a + b;
let square = (x) => x * x;

console.log(add(3, 4)); // 7
console.log(square(5)); // 25
```

_Listing 2.42: Arrow function syntax._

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

_Listing 2.43: Function with default parameter values._

### 2.12.5 Anonymous Functions

An anonymous function is a function without a name. Anonymous functions are commonly used as callback arguments or Immediately Invoked Function Expressions (IIFEs):

```html
<button onclick="(function(){console.log('button clicked');})();">Click</button>
```

_Listing 2.44: Inline anonymous function as an IIFE._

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

_Listing 2.45: Demonstrating the difference in `this` binding._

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

_Listing 2.46: Hoisting behaviour of function declarations versus expressions._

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

_Listing 2.47: Calculating factorial using an arrow function._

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

_Listing 2.48: Class hierarchy with public, protected, and private members._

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

_Listing 2.49: Creating an object using literal notation._

**Constructor functions** use the `new` keyword to create object instances:

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
}

const person2 = new Person("Ram", 50);
```

_Listing 2.50: Creating an object using a constructor function._

**The Object constructor** creates an object from a plain object passed as argument:

```javascript
const person3 = new Object({
  name: "Alice",
  surname: "Smith",
  age: 25,
});
```

_Listing 2.51: Creating an object using the Object constructor._

**Property access** can use either dot notation (`person.name`) or bracket notation (`person["name"]`). Properties can be added or removed dynamically:

```javascript
person.isAlive = true; // Add property
person["isDead"] = false; // Add property using bracket notation
delete person.isAlive; // Remove property
```

_Listing 2.52: Dynamic property manipulation._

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

_Listing 2.53: String method examples._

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

_Listing 2.54: Type conversion using the Number function._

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

_Listing 2.55: Number formatting methods._

### 2.14.3 NaN (Not a Number)

`NaN` is a special numeric value that indicates the result of an undefined or unrepresentable mathematical operation. Despite its name, `typeof NaN` returns `"number"`, which is a well-known anomaly in the language specification.

**Common causes of NaN:**

```javascript
console.log(0 / 0); // NaN
console.log("hello" - 5); // NaN
console.log(parseInt("abc")); // NaN
console.log(typeof NaN); // "number"
```

_Listing 2.56: Operations that produce NaN._

**Detecting NaN:** The `Number.isNaN()` method is the way to check for `NaN`:

```javascript
console.log(Number.isNaN(NaN)); // true
console.log(Number.isNaN("hello")); // false (the string is not NaN)
```

_Listing 2.57: Checking for NaN using Number.isNaN._

---
