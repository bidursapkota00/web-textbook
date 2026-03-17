# Chapter 4: Client-Side Programming with React

## 4.1 Introduction to React

### 4.1.1 What Is React?

React is a JavaScript library for building user interfaces, maintained by Meta (Facebook) and first released in 2013. Unlike full-fledged frameworks such as Angular, React focuses exclusively on the view layer of an application, providing developers with a flexible and efficient toolkit for constructing interactive, component-driven interfaces. React is used in production by major technology companies including Facebook, Instagram, Netflix, and Airbnb.

_Table 4.1: Key characteristics of React._

| Characteristic                   | Description                                                                            |
| :------------------------------- | :------------------------------------------------------------------------------------- |
| **JSX Syntax**                   | Uses JavaScript XML, a syntax extension that combines HTML-like markup with JavaScript |
| **Component-Based Architecture** | The UI is composed of small, reusable, self-contained components                       |
| **Virtual DOM**                  | Maintains a lightweight in-memory representation of the real DOM for efficient updates |
| **One-Way Data Binding**         | Data flows in a single direction—from parent components to child components            |
| **Unopinionated**                | Does not enforce a specific project structure or tooling choices                       |
| **Large Ecosystem**              | Extensive third-party libraries, community support, and documentation                  |

### 4.1.2 Core Principles of React

React is built upon three foundational principles that guide its architecture and usage.

**Declarative Design.** In React, the developer describes _what_ the user interface should look like for a given application state, rather than imperatively specifying _how_ to change the DOM step by step. The developer declares the desired outcome, and React determines the most efficient way to update the DOM to match that declaration.

**Unidirectional Data Flow.** React enforces a one-way data binding pattern. Data flows downward from parent components to child components through a mechanism called _props_ (properties). When the application state changes, it triggers a cascade of updates that flow in one direction through the component tree. This unidirectional flow produces a predictable and easier-to-debug application structure.

**Component-Based Architecture.** The user interface is constructed from reusable, self-contained components. Each component manages its own state and rendering logic, and components compose together to form complex interfaces. This architecture promotes modularity, reusability, and maintainability.

![React Principles](/images/unit-2/react-principles.webp)

_Figure 4.1: The three core principles of React: declarative design, unidirectional data flow, and component-based architecture._

---

## 4.2 Setting Up a React Development Environment

### 4.2.1 Vite as a Build Tool

Vite is a modern build tool that provides a fast development experience for React applications. It offers significantly faster startup times and hot module replacement (HMR) compared to older tools such as Create React App, making it the preferred choice for new React projects.

The following steps create a new React project using Vite:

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

_Listing 4.1: Creating a new React project with Vite._

### 4.2.2 Project Structure

A newly scaffolded Vite + React project contains the following directory structure:

```text
my-react-app/
├── node_modules/
├── public/
├── src/
│   ├── components/
│   │   ├── Button.jsx
│   │   └── Card.jsx
│   ├── context/
│   │   └── ThemeContext.jsx
│   ├── hooks/
│   │   └── useWindowSize.js
│   ├── pages/
│   │   ├── Home.jsx
│   │   └── About.jsx
│   ├── App.jsx
│   ├── main.jsx
│   └── App.css
├── index.html
├── package.json
└── vite.config.js
```

_Listing 4.2: Standard directory structure of a Vite + React project._

_Table 4.2: Key files and directories in a React project._

| File/Directory      | Purpose                                                                                               |
| :------------------ | :---------------------------------------------------------------------------------------------------- |
| `node_modules/`     | Contains all installed dependencies; the packages listed in `package.json` reside here                |
| `public/`           | Contains static assets served directly without processing (images, fonts, favicon)                    |
| `index.html`        | The single HTML file; contains a `<div id="root">` element that serves as the application mount point |
| `src/`              | The application source code; all component, hook, and style files reside here                         |
| `src/main.jsx`      | The JavaScript entry point that renders the root component into the DOM                               |
| `src/App.jsx`       | The root component of the application                                                                 |
| `.gitignore`        | Specifies files and directories that Git should exclude from version control                          |
| `package.json`      | Project metadata, dependency list, and script definitions                                             |
| `package-lock.json` | A snapshot of the entire dependency tree, ensuring reproducible installs                              |
| `vite.config.js`    | Vite-specific configuration (plugins, build options, server settings)                                 |

### 4.2.3 Recommended IDE Extensions

The following Visual Studio Code extensions enhance the React development experience:

1. **Auto Rename Tag** — Automatically renames the matching HTML/JSX tag when one is edited.
2. **ES7+ React/Redux/React-Native Snippets** — Provides code snippets for common React patterns (e.g., `rafce` for an arrow function component with export, `rfce` for a regular function component with export).
3. **Glean** — Simplifies extracting JSX into new components.
4. **Prettier** — Automatic code formatting on save and paste.

The following workspace configuration enables automatic formatting:

```json
{
  "editor.formatOnPaste": true,
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

_Listing 4.3: VS Code workspace settings for automatic code formatting._

---

## 4.3 JSX — JavaScript XML

### 4.3.1 What Is JSX?

JSX (JavaScript XML) is a syntax extension for JavaScript that allows developers to write HTML-like markup directly within JavaScript code. JSX is not valid JavaScript—it is compiled (typically by Babel or the Vite build tool) into standard `React.createElement()` function calls that the browser can execute.

The following example demonstrates the equivalence between JSX and its compiled JavaScript output:

```jsx
// JSX syntax
return (
  <div>
    <h2>hello world</h2>
  </div>
);

// Equivalent compiled JavaScript
return React.createElement(
  "div",
  {},
  React.createElement("h2", {}, "hello world"),
);
```

_Listing 4.4: JSX syntax and its equivalent React.createElement() calls._

### 4.3.2 JSX Rules

JSX imposes several syntactic rules that differ from standard HTML. Understanding these rules is essential for writing valid React components.

**Rule 1: Single Parent Element.** Every component must return a single parent element. If multiple elements need to be returned, they must be wrapped in a parent container—either a semantic HTML element (such as `<section>` or `<article>`), a `<div>`, or a React Fragment:

```jsx
// Using React.Fragment (full syntax)
return <React.Fragment>...rest of the return</React.Fragment>;

// Using Fragment shorthand
return <>...rest of the return</>;
```

_Listing 4.5: Using React Fragments to return multiple elements without adding extra DOM nodes._

Fragments allow grouping of elements without introducing additional nodes into the DOM tree, keeping the rendered HTML clean.

**Rule 2: camelCase Property Names.** HTML attributes that are multi-word must be written in camelCase in JSX, because JSX is closer to JavaScript than to HTML:

```jsx
// JSX (camelCase)
return (
  <div tabIndex={1}>
    <button onClick={myFunction}>click me</button>
    <label htmlFor="name">Name</label>
    <input readOnly={true} id="name" />
  </div>
);

// Equivalent HTML (lowercase)
// <div tabindex="1">
//     <button onclick="myFunction()">click me</button>
//     <label for='name'>Name</label>
//     <input readonly id='name' />
// </div>
```

_Listing 4.6: Comparison of JSX camelCase attributes with their HTML equivalents._

**Rule 3: className Instead of class.** Since `class` is a reserved keyword in JavaScript, JSX uses `className` to specify CSS classes:

```jsx
return <div className="someValue">hello</div>;
```

_Listing 4.7: Using className in JSX instead of the HTML class attribute._

**Rule 4: Self-Closing Tags.** Every element in JSX must be explicitly closed. Elements that are self-closing in HTML (such as `<img>` and `<input>`) must use the self-closing slash syntax:

```jsx
return <img />;
// or
return <input />;
```

_Listing 4.8: Self-closing tags in JSX._

**Rule 5: JavaScript Expressions in Curly Braces.** JavaScript expressions are embedded within JSX using curly braces `{}`. Any valid JavaScript expression—variables, function calls, arithmetic operations, ternary operators—can appear inside curly braces:

```jsx
function Greeting() {
  const name = "Alice";
  const age = 25;

  return (
    <div className="greeting">
      <h1>Hello, {name}!</h1>
      <p>You are {age} years old.</p>
      <p>Next year you'll be {age + 1}.</p>
    </div>
  );
}

export default Greeting;
```

_Listing 4.9: Embedding JavaScript expressions within JSX using curly braces._

---

## 4.4 React Application Architecture

A React application is organised as a hierarchical tree of components connected by a unidirectional data flow. Figure 4.2 illustrates the complete architecture—from the initial mount through routing, component composition, state management, data fetching, and the Virtual DOM reconciliation cycle. Each box represents a logical unit and each arrow indicates the direction of control or data flow.

![React App Architecture](/images/unit-2/React-App-Architecture.webp)

_Figure 4.2: Complete architecture of a React application showing the component tree, routing, state management, and the Virtual DOM reconciliation pipeline._

**Mounting and Root Component.** The entry point is `ReactDOM.createRoot()`, which mounts the entire application by attaching the React component tree to a DOM element (typically `<div id="root">`). It renders the `App` root component, which in turn always mounts two persistent layout elements—`Header` and `Footer`—that remain visible regardless of the current route.

**Routing.** `App` wraps its page content inside a `BrowserRouter`, a context provider that synchronises the browser URL with the component tree. Inside the router, the `Routes` component acts as a URL-driven switch: it evaluates the current path and renders the matching page component—`HomePage` for the path `/`, `AboutPage` for `/about`, or `NotFoundPage` for any unmatched path (the wildcard `*` route).

**Component Composition.** Each page component (such as `HomePage` or `AboutPage`) renders further child components that fall into two categories. _Presentational components_ are concerned solely with how things look—they receive data via props and render UI markup. _Container components_ also receive props but additionally handle business logic, side effects, and data fetching, often delegating reusable logic to custom hooks.

**Data Fetching.** Container components call custom hooks that encapsulate data-fetching logic. These hooks issue HTTP requests to a REST or GraphQL API. The API sends a response back to the hook, which in turn supplies the retrieved data to the component for rendering.

**State Management.** State—managed through `useState`, the Context API, or an external store—can be read and written by the `App` component and container components. Presentational components do not interact with state directly; they receive data solely through props. Any state change triggers a re-render of the affected parts of the component tree, which feeds into the Virtual DOM pipeline described below.

**Virtual DOM and Reconciliation.** Presentational and container components produce JSX, which React converts into VDOM nodes—a lightweight, in-memory representation of the UI. When a state change triggers a re-render, React builds a new Virtual DOM tree. The Reconciler performs a diff of the new tree against the previous one and computes the minimal set of changes required. Only those minimal updates are committed to the real browser DOM, keeping the rendering process efficient and performant.

---

## 4.5 Styling in React

### 4.5.1 Overview of Styling Approaches

React supports multiple approaches to styling components. Each approach has distinct characteristics and trade-offs suitable for different project requirements.

### 4.5.2 External CSS Files

The most familiar approach is to write styles in a separate CSS file and import it into the component. Styles defined this way are global—they apply to any element in the application that matches the selector:

```css
/* Button.css */
.button {
  background-color: #007bff;
}
```

```jsx
// Button.jsx
import "./Button.css";

function Button() {
  return <button className="button">Click Me</button>;
}

export default Button;
```

_Listing 4.10: Styling a component using an external CSS file._

### 4.5.3 CSS Modules

CSS Modules provide locally scoped styles by automatically generating unique class names at build time. This eliminates the risk of naming collisions between components. CSS Module files use the convention `ComponentName.module.css`:

```css
/* Button.module.css */
.button {
  background-color: #007bff;
}
```

```jsx
// Button.jsx
import styles from "./Button.module.css";

function Button() {
  return <button className={styles.button}>Click Me</button>;
}

export default Button;
```

_Listing 4.11: Styling a component using CSS Modules for locally scoped class names._

### 4.5.4 Inline Styles

Inline styles are specified as JavaScript objects passed to the `style` prop. Property names use camelCase (matching the JavaScript DOM API), and values are strings:

```jsx
function InlineStyled() {
  const titleStyle = {
    color: "#333",
    marginBottom: "10px",
  };

  return (
    <div>
      <h3 style={titleStyle}>Card Title</h3>
      <p>This card uses inline styles</p>
    </div>
  );
}

export default InlineStyled;
```

_Listing 4.12: Applying inline styles using a JavaScript object._

The `style` prop accepts a JavaScript object, hence the double curly braces when written inline: the outer braces enter JavaScript expression mode, and the inner braces define the object literal.

_Table 4.3: Comparison of React styling approaches._

| Approach      | Scope   | Dynamic Styling | Naming Collisions | Build-Time Processing |
| :------------ | :------ | :-------------- | :---------------- | :-------------------- |
| External CSS  | Global  | Limited         | Possible          | No                    |
| CSS Modules   | Local   | Limited         | Prevented         | Yes                   |
| Inline Styles | Element | Full            | Not applicable    | No                    |

---

## 4.6 Components

### 4.6.1 Functional Components

Components are the fundamental building blocks of a React application. A component is a JavaScript function that returns JSX describing a portion of the user interface. Component names must begin with a capital letter to distinguish them from standard HTML elements.

```jsx
// Welcome.jsx
function Welcome() {
  return (
    <div>
      <h2>Welcome to React!</h2>
      <p>This is a functional component.</p>
    </div>
  );
}

export default Welcome;
```

_Listing 4.13: A basic functional component._

Components are rendered by including them as JSX elements in a parent component. A component can be rendered multiple times, each instance being independent:

```jsx
// App.jsx
import Welcome from "./Welcome";

function App() {
  return (
    <div>
      <Welcome />
      <Welcome />
    </div>
  );
}

export default App;
```

_Listing 4.14: Rendering a component multiple times within a parent component._

---

## 4.7 Props — Passing Data to Components

### 4.7.1 What Are Props?

Props (short for _properties_) are the mechanism by which data is passed from a parent component to a child component. Props are **read-only**—a child component receives props but cannot modify them. This constraint enforces unidirectional data flow and ensures that the parent component remains the single source of truth for the data it passes down.

### 4.7.2 Receiving Props

Props are received as a single object argument in the component function. There are several patterns for accessing prop values.

**Without destructuring:** The entire props object is accessed using dot notation:

```jsx
// ProductCard.jsx
function ProductCard(props) {
  return (
    <div className="card">
      <h3>{props.name}</h3>
      <p>Price: ${props.price}</p>
    </div>
  );
}

export default ProductCard;

// App.jsx
function App() {
  return (
    <div>
      <h2>Products:</h2>
      <ProductCard name="Acer Predator" price={300000} />
      <ProductCard name="Macbook Air" price={150000} />
      <ProductCard name="Lenovo Legion" price={200000} />
    </div>
  );
}

export default App;
```

_Listing 4.15: Passing and accessing props without destructuring._

**With destructuring:** Props are destructured directly in the function parameter list for cleaner syntax:

```jsx
function ProductCard({ name, price }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Price: ${price}</p>
    </div>
  );
}
```

_Listing 4.16: Destructuring props in the function parameter._

### 4.7.3 Passing Objects as Props

An entire object can be passed as a single prop, which the child component then destructures:

```jsx
function ProductCard(props) {
  const { name, price } = props.laptop;
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Price: ${price}</p>
    </div>
  );
}

function App() {
  const laptop1 = { name: "Acer Predator", price: 300000 };
  const laptop2 = { name: "Macbook Air", price: 150000 };
  const laptop3 = { name: "Lenovo Legion", price: 200000 };

  return (
    <div>
      <h2>Products:</h2>
      <ProductCard laptop={laptop1} />
      <ProductCard laptop={laptop2} />
      <ProductCard laptop={laptop3} />
    </div>
  );
}
```

_Listing 4.17: Passing an entire object as a prop._

### 4.7.4 Rendering Lists with map()

The `Array.prototype.map()` method is used to transform an array of data into an array of JSX elements. Each rendered element requires a unique `key` prop to help React efficiently identify which items have changed, been added, or been removed during re-rendering:

```jsx
function App() {
  const laptops = [
    { name: "Acer Predator", price: 300000 },
    { name: "Macbook Air", price: 150000 },
    { name: "Lenovo Legion", price: 200000 },
  ];

  return (
    <div>
      <h2>Products:</h2>
      {laptops.map((laptop, index) => (
        <ProductCard key={index} name={laptop.name} price={laptop.price} />
      ))}
    </div>
  );
}
```

_Listing 4.18: Rendering a list of components using map() with key props._

The **spread operator** provides a concise alternative for passing all properties of an object as individual props:

```jsx
{
  laptops.map((laptop, index) => <ProductCard key={index} {...laptop} />);
}
```

_Listing 4.19: Using the spread operator to pass all object properties as props._

Keys should be stable, predictable, and unique. Using array indices as keys is acceptable for static lists but can cause subtle bugs with dynamic lists where items may be reordered, inserted, or deleted. In such cases, a unique identifier from the data (such as a database ID) should be used instead.

### 4.7.5 The children Prop

The `children` prop is a special prop that contains any JSX elements placed between the opening and closing tags of a component. This pattern enables the creation of wrapper or container components that can render arbitrary content:

```jsx
// ProductCard.jsx
function ProductCard({ name, price, children }) {
  return (
    <div className="card">
      <h3>{name}</h3>
      <p>Price: Rs. {price}</p>
      <div>{children}</div>
    </div>
  );
}

export default ProductCard;

// App.jsx
import ProductCard from "./ProductCard";

function App() {
  const laptops = [
    { name: "Acer Predator", price: 300000 },
    { name: "Macbook Air", price: 150000 },
    { name: "Lenovo Legion", price: 200000 },
  ];

  return (
    <div>
      <h2>Products:</h2>
      {laptops.map((laptop, index) => (
        <ProductCard key={index} {...laptop}>
          <p>
            This is a <strong>description</strong>
          </p>
        </ProductCard>
      ))}
    </div>
  );
}

export default App;
```

_Listing 4.20: Using the children prop to render nested content within a component._

The `children` prop is particularly useful when building reusable layout components (such as cards, modals, and sidebars) and is extensively used with the Context API for state management.

---

## 4.8 Images in React

### 4.8.1 Image Sources in React

React applications can display images from three sources: external URLs, the `public` folder, and the `src` folder. Each approach has distinct characteristics.

**External images** require only a URL and are loaded from a remote server:

```jsx
<img src="https://example.com/image.jpg" alt="External Image" />
```

### 4.8.2 Local Images from the Public Folder

Images placed in the `public/` directory are served directly by the development server and are accessible via a relative path. Any asset placed in `public/` is immediately available at `domain/asset`:

```jsx
const Image = () => (
  <img src="./images/book-1.jpg" alt="Interesting Facts For Curious Minds" />
);
```

_Listing 4.21: Displaying an image from the public folder._

This approach is straightforward but does not benefit from build-time optimisations.

### 4.8.3 Local Images from the src Folder

Images placed in the `src/` directory and imported as JavaScript modules benefit from build-time optimisations—Vite applies **hashing** (for cache-busting) and **asset processing** that improve loading performance:

```jsx
import ProductCard from "./ProductCard";
import acerImage from "./images/acer-predator.jpeg";
import macImage from "./images/macbook-air.jpg";
import lenovoImage from "./images/lenovo-legion.jpg";

function App() {
  const laptops = [
    { name: "Acer Predator", price: 300000, image: acerImage },
    { name: "Macbook Air", price: 150000, image: macImage },
    { name: "Lenovo Legion", price: 200000, image: lenovoImage },
  ];

  return (
    <div>
      <h2>Products:</h2>
      {laptops.map((laptop, index) => (
        <ProductCard key={index} {...laptop} />
      ))}
    </div>
  );
}

export default App;
```

_Listing 4.22: Importing and displaying images from the src folder for optimised asset loading._

Each image requires a separate `import` statement. The imported variable contains the resolved path (or base64-encoded data for small images) that Vite generates during the build process.

_Table 4.4: Comparison of image source approaches in React._

| Approach      | Optimised | Cache Busting | Requires Import | Use Case                  |
| :------------ | :-------- | :------------ | :-------------- | :------------------------ |
| External URL  | No        | No            | No              | Third-party hosted images |
| Public Folder | No        | No            | No              | Static assets, favicons   |
| src Folder    | Yes       | Yes           | Yes             | Application images, icons |

![Laptop Product Output](/images/unit-2/laptop-product.webp)

_Figure 4.3: Rendered output of the ProductCard component displaying product images, names, and prices._

---

## 4.9 State Management with useState

### 4.9.1 The Need for State

In React, local variables declared within a component function do not persist across re-renders and do not trigger the component to update when their values change. Consider the following example:

```jsx
const ErrorExample = () => {
  let count = 0;

  const handleClick = () => {
    count = count + 1;
    console.log(count);
    // The value increments in the console, but the UI does not update
  };

  return (
    <div>
      <h2>{count}</h2>
      <button type="button" className="btn" onClick={handleClick}>
        increment
      </button>
    </div>
  );
};

export default ErrorExample;
```

_Listing 4.23: Demonstrating why regular variables fail to update the UI—no re-render is triggered._

Although the `count` variable increments in the console, the displayed value remains `0` because React does not know that the variable has changed—there is no mechanism to trigger a re-render.

### 4.9.2 The useState Hook

The `useState` hook solves this problem by providing a state variable that persists across re-renders and a setter function that triggers a re-render when invoked. The hook is imported from the `react` package and returns an array of two elements:

1. The current state value.
2. A function to update the state.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1);
  };

  return (
    <div>
      <h2>Count: {count}</h2>
      <button onClick={handleClick}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}

export default Counter;
```

_Listing 4.24: A counter component using the useState hook._

The `useState(0)` call initialises the state with a default value of `0`. Calling `setCount(newValue)` updates the state and triggers a re-render with the new value.

### 4.9.3 Initial Render and Re-Renders

The **initial render** (also called _mounting_) is the first time a component tree is rendered to the DOM. It occurs when the application first loads or when a component is first inserted into the tree.

**Re-renders** occur when a component's state or props change, and the component needs to be updated in the DOM to reflect those changes. React uses the Virtual DOM to optimise this process, computing the minimum set of DOM operations required. Re-renders can be triggered in two ways:

- By changing the component's state (via a setter function) or receiving new props.
- When a parent component re-renders, all of its child components also re-render by default.

### 4.9.4 Rules of Hooks

React hooks follow strict rules that must be observed to ensure correct behaviour:

_Table 4.5: Rules governing the use of React hooks._

| Rule                                   | Explanation                                                                                                             |
| :------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| Naming convention                      | Hook names must start with `use` (e.g., `useState`, `useEffect`, `useRef`)                                              |
| Top-level invocation only              | Hooks must be called at the top level of the component function body, not inside loops, conditions, or nested functions |
| No conditional calls                   | Hooks must not be called conditionally; they must execute in the same order on every render                             |
| Functional updater for dependent state | When the new state depends on the previous state, use the functional form: `setState(prev => prev + 1)`                 |

### 4.9.5 Asynchronous Nature of State Updates

State updates in React are **asynchronous**—the new value is not available immediately after calling the setter function. The updated value is accessible only after the next re-render:

```jsx
const handleClick = () => {
  // count is zero initially
  setCount((count) => count + 1);
  console.log(count); // Prints 0, not 1 — the update has not yet taken effect
};
```

_Listing 4.25: Demonstrating that state updates are not immediately reflected._

When the new state depends on the previous state, the **functional updater form** should be used. This is especially important in asynchronous contexts (such as `setTimeout` or event handlers) where the closure may capture a stale value:

```jsx
const handleClick = () => {
  setTimeout(() => {
    setCount((count) => count + 1); // Functional form ensures the latest value is used
  }, 3000);
};
```

_Listing 4.26: Using the functional updater form inside setTimeout to avoid stale closures._

### 4.9.6 Automatic Batching

In React 18, multiple state updates that occur within the same event handler (or asynchronous callback) are **batched** into a single re-render. This optimisation minimises the number of DOM updates and improves performance:

```jsx
const handleClick = () => {
  setCount((count) => count + 1);
  setCount((count) => count + 1);
  setCount((count) => count + 1);
  setCount((count) => count + 1);
  console.log(count); // Still 0 — batched updates have not been applied yet
};
```

_Listing 4.27: Multiple state updates batched into a single re-render._

React 18 extends automatic batching to all contexts—event handlers, asynchronous operations, timeouts, and intervals—ensuring consistent behaviour regardless of where state updates originate.

### 4.9.7 The Infinite Loop Pitfall

Calling a state setter function directly within the component body (outside of an event handler or effect) creates an infinite loop: the state change triggers a re-render, which calls the setter again, which triggers another re-render, and so on indefinitely:

```jsx
const handleClick = () => {
  setCount(count + 1);
};
handleClick(); // DANGER: Called during render — causes infinite loop
```

_Listing 4.28: An infinite loop caused by calling a state-updating function during render._

State-updating functions should only be called in response to user interactions (event handlers) or within effects (`useEffect`), never directly during the render phase.

---

## 4.10 Conditional Rendering

### 4.10.1 Techniques for Conditional Rendering

React leverages standard JavaScript operators—the ternary operator (`? :`), the logical AND operator (`&&`), and `if/else` statements—to conditionally render elements. Since JSX is an expression (not a statement), `if/else` blocks cannot be used directly inside JSX; however, the ternary and `&&` operators can:

```jsx
import { useState } from "react";

function LoginStatus() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);

  return (
    <div>
      {/* Ternary operator: renders one of two alternatives */}
      <h2>{isLoggedIn ? "Welcome back!" : "Please log in"}</h2>

      {/* Logical AND: renders the element only if the condition is true */}
      {isLoggedIn && <p>You have 3 new messages</p>}

      {!isLoggedIn && <p>Log in to see your messages</p>}

      {/* Toggle button */}
      <button onClick={() => setIsLoggedIn(!isLoggedIn)}>
        {isLoggedIn ? "Logout" : "Login"}
      </button>
    </div>
  );
}

export default LoginStatus;
```

_Listing 4.29: Conditional rendering using the ternary operator and logical AND._

The ternary operator is suitable when one of two alternatives must be rendered. The logical AND (`&&`) operator is suitable when an element should be rendered only if a condition is true—if the condition is false, nothing is rendered (React ignores `false`, `null`, and `undefined` in JSX output).

---

## 4.11 Forms and Controlled Components

### 4.11.1 Controlled Components

In React, a **controlled component** is a form element whose value is controlled by React state rather than by the DOM. The component's state is the "single source of truth," and the displayed value always reflects the current state. Updates occur through event handlers that call state setter functions.

This pattern provides full programmatic control over form data, enabling real-time validation, conditional logic, and dynamic form behaviour.

### 4.11.2 Managing Form State

The following example demonstrates a registration form with multiple controlled inputs. A single state object holds all form field values, and a shared `handleChange` function uses the input's `name` attribute to update the correct field:

```jsx
import { useState } from "react";

function RegistrationForm() {
  const [formData, setFormData] = useState({
    username: "",
    email: "",
    age: "",
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({
      ...formData,
      [name]: value,
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log("Form submitted:", formData);
    alert(`Welcome ${formData.username}!`);
  };

  return (
    <form onSubmit={handleSubmit}>
      <div>
        <label>Username:</label>
        <input
          type="text"
          name="username"
          value={formData.username}
          onChange={handleChange}
        />
      </div>

      <div>
        <label>Email:</label>
        <input
          type="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
        />
      </div>

      <div>
        <label>Age:</label>
        <input
          type="number"
          name="age"
          value={formData.age}
          onChange={handleChange}
        />
      </div>

      <button type="submit">Register</button>

      <div>
        <h3>Form Data:</h3>
        <pre>{JSON.stringify(formData, null, 2)}</pre>
      </div>
    </form>
  );
}

export default RegistrationForm;
```

_Listing 4.30: A registration form with multiple controlled inputs managed by a single state object._

The `handleChange` function uses the spread operator (`...formData`) to preserve existing field values while updating only the field that triggered the change event, identified by `e.target.name`. The `e.preventDefault()` call in `handleSubmit` prevents the default browser form submission, which would cause a full page reload.

---

## 4.12 The useEffect Hook — Side Effects

### 4.12.1 What Are Side Effects?

A **side effect** is any operation that reaches outside the component's rendering logic to interact with the external world. Examples include fetching data from an API, subscribing to event listeners, setting up timers, and directly manipulating the DOM. These operations cannot be performed during the render phase because they may be asynchronous, produce different results on different calls, or require cleanup when the component is removed.

The `useEffect` hook enables functional components to perform side effects. It accepts two arguments:

1. A **callback function** containing the side-effect logic.
2. An optional **dependency array** that controls when the effect executes.

_Table 4.6: Behaviour of useEffect based on the dependency array._

| Dependency Array     | When the Effect Runs                                           |
| :------------------- | :------------------------------------------------------------- |
| Omitted (no array)   | After every render (initial render and every re-render)        |
| Empty array `[]`     | Only once, after the initial render (mounting)                 |
| With values `[a, b]` | After the initial render, and again whenever `a` or `b` change |

The callback function passed to `useEffect` **cannot be asynchronous** (it cannot return a Promise). To use `async/await` within an effect, define an async function inside the callback and invoke it immediately.

### 4.12.2 Event Listeners and Cleanup

Side effects that create subscriptions or event listeners must be cleaned up when the component is removed from the DOM (_unmounted_) to prevent memory leaks. The cleanup function is returned from the `useEffect` callback:

```jsx
import { useState, useEffect } from "react";

function WindowResizeListener() {
  const [windowWidth, setWindowWidth] = useState(window.innerWidth);

  useEffect(() => {
    const handleResize = () => {
      setWindowWidth(window.innerWidth);
      console.log("Window resized:", window.innerWidth);
    };

    window.addEventListener("resize", handleResize);
    console.log("Event listener added");

    // Cleanup function — executed when the component unmounts
    return () => {
      window.removeEventListener("resize", handleResize);
      console.log("Event listener removed");
    };
  }, []); // Empty dependency array: runs once on mount

  return (
    <div>
      <h2>Window Resize Example</h2>
      <p>Current window width: {windowWidth}px</p>
    </div>
  );
}

export default WindowResizeListener;
```

_Listing 4.31: Using useEffect to add a window resize listener with a cleanup function._

The cleanup function (`return () => { ... }`) is called when the component unmounts or before the effect re-runs (if dependencies change). This ensures that the event listener is properly removed, preventing memory leaks.

**Testing cleanup behaviour:** The following component demonstrates unmounting by conditionally rendering the `WindowResizeListener` component:

```jsx
import React from "react";
import WindowResizeListener from "./Test.jsx";

export default function Unmount() {
  const [isMounted, setIsMounted] = React.useState(true);

  const handleUnmount = () => {
    setIsMounted(!isMounted);
  };

  return (
    <>
      {isMounted && <WindowResizeListener />}
      <button onClick={handleUnmount}>Unmount</button>
    </>
  );
}
```

_Listing 4.32: Testing cleanup by toggling component mounting and unmounting._

### 4.12.3 Fetching Data from an API

One of the most common uses of `useEffect` is fetching data from an external API when the component mounts. The following example fetches user data from the JSONPlaceholder API and manages loading and error states:

```jsx
import { useState, useEffect } from "react";

function FetchUsers() {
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
        setLoading(false);
      } catch (err) {
        setError(err.message || "Something went wrong");
        setLoading(false);
      }
    };

    fetchUsers();
  }, []); // Empty dependency array: fetch once on mount

  if (loading) return <p>Loading users...</p>;
  if (error) return <p style={{ color: "red" }}>Error: {error}</p>;

  return (
    <div>
      <h2>User List</h2>
      <ul>
        {users.map((user) => (
          <li key={user.id}>
            <strong>{user.name}</strong> — {user.email}
          </li>
        ))}
      </ul>
    </div>
  );
}

export default FetchUsers;
```

_Listing 4.33: Fetching data from an API using useEffect with loading and error state management._

The `async` function is defined _inside_ the `useEffect` callback because the callback itself cannot be async. The empty dependency array ensures that the data is fetched only once, when the component first mounts.

---

## 4.13 The React Component Lifecycle

### 4.13.1 Lifecycle Phases

Every React component passes through three primary phases during its existence: **Mounting**, **Updating**, and **Unmounting**. Understanding these phases is essential for managing side effects and resource cleanup correctly.

![React Component Life Cycle](/images/unit-2/comp-life-cycle.webp)

_Figure 4.4: The three phases of a React component lifecycle: Mounting, Updating, and Unmounting._

**Mounting** is the phase in which a component is first created and inserted into the DOM. During this phase, the initial state is established, the component renders for the first time, and any side effects associated with mounting are executed.

**Updating** occurs whenever a component receives new props or its state changes. React re-evaluates the component's JSX output, compares it with the previous Virtual DOM tree via the diffing algorithm, and applies the minimum necessary updates to the real DOM.

**Unmounting** occurs when a component is removed from the DOM. This phase provides an opportunity to clean up resources—such as event listeners, timers, and subscriptions—to prevent memory leaks.

### 4.13.2 Lifecycle Management with useEffect

In class-based React (prior to hooks), lifecycle methods such as `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` were used to manage these phases. In modern functional React, the `useEffect` hook consolidates all lifecycle management into a single, flexible API:

```jsx
import React, { useState, useEffect } from "react";

export default function Home() {
  const [count, setCount] = useState(0);

  // 1. MOUNTING & UPDATING: Runs after every render
  useEffect(() => {
    console.log("Component rendered or updated");
  });

  // 2. MOUNTING ONLY: Runs once (empty dependency array)
  useEffect(() => {
    console.log("Component mounted - like componentDidMount");
  }, []);

  // 3. CONDITIONAL UPDATES: Runs when specific values change
  useEffect(() => {
    console.log("Count changed - like componentDidUpdate");
  }, [count]);

  // 4. UNMOUNTING: Cleanup function
  useEffect(() => {
    const timer = setInterval(() => {
      console.log("Timer running...");
    }, 1000);

    // Cleanup function - like componentWillUnmount
    return () => {
      console.log("Cleaning up timer before unmount");
      clearInterval(timer);
    };
  }, []);

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

_Listing 4.34: Using useEffect to manage all three lifecycle phases in a functional component._

_Table 4.7: Mapping class-based lifecycle methods to useEffect patterns._

| Lifecycle Phase | Class Method               | useEffect Equivalent                             |
| :-------------- | :------------------------- | :----------------------------------------------- |
| Mounting        | `componentDidMount`        | `useEffect(() => { ... }, [])`                   |
| Updating        | `componentDidUpdate`       | `useEffect(() => { ... }, [dependency])`         |
| Unmounting      | `componentWillUnmount`     | `useEffect(() => { return () => { ... } }, [])`  |
| Every render    | (combination of the above) | `useEffect(() => { ... })` (no dependency array) |

---

## 4.14 The useRef Hook

### 4.14.1 Purpose and Behaviour

The `useRef` hook creates a mutable reference object that persists across re-renders. Unlike `useState`, updating a ref's `.current` property **does not trigger a re-render**. This makes `useRef` suitable for two primary use cases:

1. **Accessing DOM elements directly** — by attaching the ref to a JSX element via the `ref` attribute.
2. **Storing mutable values** that need to persist across renders without triggering updates — such as render counts, previous state values, or timer IDs.

### 4.14.2 Example: DOM Access and Render Counting

```jsx
import { useRef, useState } from "react";

function FocusInput() {
  const inputRef = useRef(null);
  const renderCount = useRef(0);
  const [name, setName] = useState("");

  // Increment on every render (does not cause re-render)
  renderCount.current = renderCount.current + 1;

  const focusInput = () => {
    inputRef.current?.focus();
  };

  const handleChange = (e) => {
    setName(e.target.value);
  };

  return (
    <div>
      <h3>Render count: {renderCount.current}</h3>
      <input
        ref={inputRef}
        type="text"
        value={name}
        onChange={handleChange}
        placeholder="Enter your name"
      />
      <button onClick={focusInput}>Focus Input</button>
      <p>Name: {name}</p>
    </div>
  );
}

export default FocusInput;
```

_Listing 4.35: Using useRef to access a DOM element and count renders without triggering re-renders._

In this example, `inputRef` is attached to the `<input>` element, allowing the `focusInput` function to programmatically focus it by calling `inputRef.current?.focus()`. The `renderCount` ref tracks how many times the component has rendered without itself causing additional renders.

_Table 4.8: Comparison of useState and useRef._

| Characteristic          | `useState`                             | `useRef`                                                    |
| :---------------------- | :------------------------------------- | :---------------------------------------------------------- |
| Triggers re-render      | Yes                                    | No                                                          |
| Persists across renders | Yes                                    | Yes                                                         |
| Primary use case        | Values that affect the rendered output | DOM references, mutable values that do not affect rendering |
| Access pattern          | `[value, setValue]` array              | `ref.current` property                                      |

---

## 4.15 React Router — Client-Side Navigation

### 4.15.1 What Is React Router?

React Router is a third-party library that enables **client-side routing** in React applications. In a traditional multi-page application, navigating to a new page triggers a full HTTP request to the server, which returns a new HTML document. In a React single-page application (SPA), React Router intercepts navigation events and renders the appropriate component _without_ a full page reload, providing a faster and smoother user experience.

React Router is installed as a dependency:

```bash
npm install react-router-dom
```

_Listing 4.36: Installing React Router._

### 4.15.2 Core Components

React Router provides several components for defining routes and navigation:

- **`<BrowserRouter>`** — Wraps the entire application and provides the routing context.
- **`<Routes>`** — A container for `<Route>` elements that renders the first route matching the current URL.
- **`<Route>`** — Maps a URL path to a component.
- **`<Link>`** — Renders an anchor tag that navigates to a route without a full page reload.
- **`useParams()`** — A hook that extracts dynamic parameters from the current URL.

### 4.15.3 Implementing Routes

The following example demonstrates a basic multi-page application with navigation, static routes, and a dynamic route:

```jsx
import {
  BrowserRouter,
  Routes,
  Route,
  Link,
  useParams,
} from "react-router-dom";

// Home Page
function Home() {
  return <h2>Home Page</h2>;
}

// About Page
function About() {
  return <h2>About Page</h2>;
}

// User Profile with dynamic route parameter
function UserProfile() {
  const { userId } = useParams();
  return <h2>User Profile: {userId}</h2>;
}

// Navigation Component
function Navigation() {
  return (
    <nav>
      <Link to="/">Home</Link> | <Link to="/about">About</Link> |
      <Link to="/user/123">User 123</Link>
    </nav>
  );
}

// App with Router
function App() {
  return (
    <BrowserRouter>
      <div>
        <Navigation />

        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/user/:userId" element={<UserProfile />} />
        </Routes>
      </div>
    </BrowserRouter>
  );
}

export default App;
```

_Listing 4.37: A complete React Router implementation with static and dynamic routes._

The `:userId` segment in the path `/user/:userId` is a **dynamic parameter**. When the URL matches this pattern, React Router extracts the value and makes it available through the `useParams()` hook.

### 4.15.4 Single-Page Applications (SPAs)

A **Single-Page Application (SPA)** is a web application that loads a single HTML document and dynamically updates its content as the user interacts with it, without requiring full page reloads. The page never refreshes in the traditional sense—JavaScript fetches data and updates the DOM in place.

The SPA workflow operates as follows:

1. The initial load downloads the HTML shell, CSS, and JavaScript bundles.
2. Subsequent navigation and interactions are handled entirely on the client side by JavaScript.
3. Data is fetched from APIs (typically returning JSON) in the background.
4. The URL can change (via the browser's History API) to reflect the current view without triggering a server request.

_Table 4.9: When to use SPAs versus traditional multi-page applications._

| SPAs Are Suitable For                                       | SPAs Are Not Suitable For                                      |
| :---------------------------------------------------------- | :------------------------------------------------------------- |
| Highly interactive applications with complex UIs            | Content-heavy websites (blogs, news sites, documentation)      |
| Real-time applications (chat apps, collaborative tools)     | Marketing or landing pages with mostly static content          |
| App-like experiences (Gmail, Figma, Notion)                 | SEO-critical websites                                          |
| Dashboards with filtering, sorting, and data manipulation   | Performance-sensitive applications on slow devices or networks |
| Applications requiring offline capabilities or PWA features |                                                                |

### 4.15.5 Hybrid Approaches

Modern frameworks offer middle-ground solutions that combine the performance benefits of server-side rendering with the interactivity of SPAs. Frameworks such as **Next.js** (React), **Nuxt.js** (Vue), **Remix** (React), and **Astro** provide server-side rendering (SSR), static site generation (SSG), and client-side hydration, delivering the best of both paradigms.

---

## 4.16 React vs Angular vs Vue — A Comparative Analysis

### 4.16.1 Overview

The three most prominent JavaScript technologies for building user interfaces are React, Angular, and Vue. Although all three support component-based architecture, they differ significantly in scope, philosophy, and trade-offs.

### 4.16.2 React

React is a **JavaScript library** (not a framework) maintained by Meta (Facebook), first released in 2013. It focuses exclusively on the view layer and uses JSX syntax, a Virtual DOM, and one-way data binding. React is unopinionated—it does not prescribe project structure or tooling—and requires additional libraries for routing (`react-router-dom`) and state management (`Redux`, `Zustand`, `Recoil`).

**Strengths:** High flexibility, massive ecosystem, excellent performance, strong community, code reusability, mobile development with React Native, and a large job market.

**Weaknesses:** Requires decisions on architecture and tooling, JSX can be unfamiliar to beginners, frequent updates may introduce breaking changes, and the lack of official conventions can lead to inconsistent codebases.

### 4.16.3 Angular

Angular is a **full-fledged framework** maintained by Google, originally released as AngularJS in 2010 and completely rewritten as Angular (2+) in 2016. It uses TypeScript with HTML templates, a real DOM with incremental compilation, two-way data binding, and includes built-in solutions for routing, forms, HTTP communication, and dependency injection.

**Strengths:** Complete solution out of the box, excellent TypeScript integration, powerful CLI, comprehensive testing utilities, consistent structure across projects, and strong architectural patterns.

**Weaknesses:** Steepest learning curve of the three, verbose and complex for smaller projects, large bundle size, frequent major version updates requiring migration effort, and a restrictive opinionated nature.

### 4.16.4 Vue

Vue is a **progressive framework** maintained by Evan You and the open-source community, first released in 2014. It uses HTML templates with optional JSX, a Virtual DOM similar to React, and supports both one-way and two-way data binding. Vue includes a core library with official routing (`vue-router`) and state management (`Pinia`) libraries.

**Strengths:** Easiest to learn, excellent documentation, lightweight and fast, flexible for gradual adoption, intuitive API, and less boilerplate code.

**Weaknesses:** Smaller community and job market compared to React and Angular, less corporate backing, fewer third-party resources, and perceived risk in large enterprises.

### 4.16.5 Comparative Summary

_Table 4.10: Comprehensive comparison of React, Angular, and Vue._

| Criterion             | React                                 | Angular                                  | Vue                                           |
| :-------------------- | :------------------------------------ | :--------------------------------------- | :-------------------------------------------- |
| **Type**              | Library                               | Framework                                | Progressive Framework                         |
| **Maintainer**        | Meta (Facebook)                       | Google                                   | Evan You and community                        |
| **First Release**     | 2013                                  | 2010 (AngularJS), 2016 (Angular 2+)      | 2014                                          |
| **Language**          | JavaScript/JSX                        | TypeScript with HTML templates           | HTML templates with optional JSX              |
| **DOM Strategy**      | Virtual DOM                           | Real DOM with incremental compilation    | Virtual DOM                                   |
| **Data Binding**      | One-way                               | Two-way                                  | One-way and two-way                           |
| **Built-in Features** | Minimal (view layer only)             | Comprehensive (routing, forms, HTTP, DI) | Core library with official companion packages |
| **Opinionatedness**   | Unopinionated, flexible               | Highly opinionated, strict structure     | Moderately opinionated but flexible           |
| **Learning Curve**    | Moderate                              | Steep                                    | Gentle                                        |
| **Best For**          | SPAs, mobile (React Native), startups | Enterprise applications, large teams     | Small-to-medium apps, rapid prototyping       |
| **Adopted By**        | Facebook, Instagram, Netflix, Airbnb  | Google, Microsoft, IBM                   | Alibaba, GitLab, Nintendo                     |

---

## 4.17 Questions

1. What is React? Explain the key features of React that make it popular for building user interfaces. (4 marks)
2. Differentiate between a library and a framework. Explain why React is considered a library rather than a framework. (4 marks)
3. Explain the concept of the Virtual DOM in React. How does it improve performance compared to traditional DOM manipulation? (5 marks)
4. What is JSX? Explain its syntax with examples. How is JSX different from HTML? (5 marks)
5. Write a React component that demonstrates the following JSX features: (6 marks)
   - Embedding JavaScript expressions
   - Using `className` instead of `class`
   - Self-closing tags
   - Conditional rendering
6. Explain the rules and limitations of JSX. Why can a component not return multiple elements without a parent wrapper? (4 marks)
7. What are JSX fragments? Why are they useful? Write code examples showing two ways to use fragments. (5 marks)
8. Explain the component-based architecture of React. What are the advantages of decomposing an application into components? (5 marks)
9. Describe the concept of unidirectional data flow in React. How does it differ from two-way data binding? (6 marks)
10. Draw and explain the React component lifecycle. Describe the three main phases with examples. (7 marks)
11. What is the difference between declarative and imperative programming? How does React follow the declarative approach? (5 marks)
12. Explain the three methods of styling React components — inline styles, external CSS files, and CSS Modules — with examples. (6 marks)
13. Write a React component that demonstrates inline styling with dynamic styles based on props. (5 marks)
14. What are CSS Modules? How do they prevent CSS naming conflicts? Provide an example. (5 marks)
15. Explain the concept of component composition in React. Write code showing how to compose multiple components together. (7 marks)
16. Write a functional component that displays a user profile card with the following information: name, email, and profile picture. (5 marks)
17. What is the difference between stateful and stateless components? When should each type be used? (5 marks)
18. What are props in React? Explain how data flows from parent to child components using props. (5 marks)
19. What is prop drilling? Explain its disadvantages and suggest solutions to avoid it. (6 marks)
20. Explain the concept of the `children` prop in React. Write an example showing how to create a reusable Card component using `children`. (6 marks)
21. Differentiate between props and state in React with examples. (7 marks)
22. Write a React component that displays an image from: (5 marks)
    - The public folder
    - The `src` folder (imported)
    - An external URL
23. What is state in React? Explain the `useState` hook with its syntax and usage examples. (6 marks)
24. Write a component that manages form state using `useState` for multiple input fields (name, email, age). (7 marks)
25. What is the `useEffect` hook? Explain the dependency array in `useEffect`. What happens when: (7 marks)
    - No dependency array is provided
    - An empty dependency array is provided
    - Dependencies are specified
26. Write a component that fetches data from an API using `useEffect` and displays it. Handle loading and error states. (8 marks)
27. What is the cleanup function in `useEffect`? When and why is it used? Provide examples. (7 marks)
28. What is React Router? Explain its importance in building single-page applications. (6 marks)
29. Write code to implement a multi-page application with navigation between Home, About, and Contact pages using React Router. (7 marks)
30. Compare React, Angular, and Vue on the following parameters: (8 marks)
    - Type (library vs framework)
    - Learning curve
    - Performance
    - Community support
    - Use cases
31. Discuss the advantages and disadvantages of React compared to Angular and Vue. (8 marks)
