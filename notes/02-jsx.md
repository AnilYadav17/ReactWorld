# JSX

- It stands for **JavaScript XML**.
- It is a syntax extension for JavaScript that allows us to write HTML-like code inside JavaScript.
- In React, we use JSX to describe what the user interface should look like.
- JSX is not HTML — it looks similar to HTML, but it follows JavaScript and JSX syntax rules.

## Advantages

- Easy to write and understand.
- HTML-like syntax makes UI development easier.
- JavaScript expressions can be used inside JSX.
- Makes complex UI structures more readable.
- Supports component-based development.
- Helps combine UI and JavaScript logic.

## Why JSX?

Before JSX, React elements could be created using `React.createElement(type, props, children)`.

- **`type`**: Element name such as `h1`, `p`, `div`.
- **`props`**: Attributes/properties such as `id`, `className`, `style`.
- **`children`**: Content inside the element.

Example (`App.jsx`):

```jsx
import React from 'react'

function App() {
  return (
    // React.createElement("h1", null, "Hello Buddy")
    React.createElement(
      "h1",
      { id: "1", className: "heading", style: { color: "blue" } },
      "HelloBuddy"
    )
  )
}

export default App
```

## JSX Rules

### 1. Single Parent Element

JSX must have a single parent element — you cannot directly return multiple sibling JSX elements:

```jsx
// Parse error: Adjacent JSX elements must be wrapped in an enclosing tag
return (
  <h1>Hello</h1>
  <h2>Heyyy</h2>
)
```

To solve this, wrap sibling elements in a React Fragment (`<>...</>`) or an enclosing tag (such as `<span>...</span>` or `<div>...</div>`):

```jsx
function App() {
  return (
    <>
      <h1>Hello</h1>
      <h2>Heyyy</h2>
    </>
  )
}
```

or:

```jsx
function App() {
  return (
    <span>
      <h1>Hello</h1>
      <h2>Heavyy</h2>
    </span>
  )
}
```

### 2. Use `className` Instead of `class`

In JSX, we use `className` instead of `class` because JSX is closely integrated with JavaScript and `class` is a reserved keyword in JavaScript.

```jsx
function App() {
  return (
    <h1 className="heading">HelloBuddy</h1>
  )
}
```

### 3. All Tags Must Be Closed

Every tag in JSX must be closed (including self-closing elements such as `<img src={demoImg} alt="Demo" />`).
