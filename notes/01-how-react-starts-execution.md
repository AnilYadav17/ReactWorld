# How React Starts Its Execution

## 1. `index.html`

1. `index.html` is the main HTML file of a React application.
2. The browser loads this file first.
3. It contains the basic HTML structure.
4. It provides a `<div>` element with `id="root"`.
5. This root element acts as a container for the React application.
6. React renders its UI inside this container.
7. It contains a `<script>` tag to load `main.jsx`.
8. The script uses `type="module"` to load JavaScript modules.
9. It connects the HTML document with the React entry file.
10. It provides the initial structure for the application.

## 2. `main.jsx`

1. `main.jsx` is the entry point of a typical React application.
2. It imports the React library.
3. It imports `ReactDOM` from `react-dom/client`.
4. It imports the main `App` component from `App.jsx`.
5. `document.getElementById('root')` finds the root element in HTML.
6. `ReactDOM.createRoot()` creates a React root.
7. It connects React with the browser DOM.
8. The `render()` method displays the `App` component.
9. `<App />` represents the `App` component using JSX.
10. It starts the rendering process of the React application.

## 3. `App.jsx`

1. `App.jsx` contains the main application component.
2. It defines the UI of the application.
3. It generally uses a JavaScript function to create a component.
4. A function component returns JSX.
5. JSX allows us to write HTML-like syntax inside JavaScript.
6. It can contain headings, paragraphs, buttons, images, etc.
7. It can include other reusable components.
8. It acts as the parent component of the application.
9. `export default App` makes the component available to other files.
10. React renders the returned JSX inside the root element.

## 4. Execution Flow

```text
index.html
    ↓
main.jsx
    ↓
ReactDOM.createRoot()
    ↓
document.getElementById('root')
    ↓
render(<App />)
    ↓
App.jsx
    ↓
UI displayed in Browser
```

## 5. Remember

- `index.html` → Provides the root container.
- `main.jsx` → Connects React to the DOM.
- `App.jsx` → Defines the main application UI.
