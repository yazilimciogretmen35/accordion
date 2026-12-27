# JavaScript Accordion Component

An interactive accordion component built with HTML, CSS, and JavaScript.

The component allows users to expand and collapse content sections by clicking on their respective buttons. It provides a simple and intuitive way to organize information within a limited screen space.

## Project Overview

This project demonstrates how to create an interactive accordion interface using vanilla JavaScript.

It consists of three expandable sections:

- About Us
- Our Vision
- Our Mission

Each section has an independent toggle button that controls the visibility of its content and switches between plus and minus icons.

## Features

- Three independent accordion sections.
- Expand and collapse functionality.
- Dynamic plus and minus icon switching.
- Individual event listeners for each accordion.
- DOM manipulation using JavaScript.
- CSS-based visibility control.
- Font Awesome icons.

## Technologies Used

- **HTML5:** Accordion structure and content.
- **CSS3:** Layout, styling, shadows, and visibility management.
- **JavaScript (ES6):** Interactive behavior and event handling.
- **Font Awesome:** Plus and minus icons.

## How It Works

1. JavaScript selects all elements with the `.accordion` class using `querySelectorAll()`.
2. The `forEach()` method iterates through each accordion element.
3. Each accordion's button receives an individual click event listener.
4. When clicked, `classList.toggle()` changes the visibility state of the content.
5. The plus and minus icons are also toggled to reflect the current state.

Each accordion operates independently, allowing multiple sections to remain open simultaneously.

## Project Structure

```text
JavaScript-Accordion/
│
├── index.html
├── sty lim.css
├── scriptim.js
└── README.md
```

## Key JavaScript Concepts

- `querySelectorAll()` – Selecting multiple DOM elements.
- `forEach()` – Iterating through a collection of elements.
- `querySelector()` – Selecting child elements within a specific parent.
- `addEventListener()` – Handling click events.
- `classList.toggle()` – Dynamically adding or removing CSS classes.

## Learning Outcomes

Through this project, I practiced:

- Working with multiple DOM elements.
- Implementing independent event listeners.
- Understanding parent-child element relationships.
- Dynamically changing CSS classes.
- Building reusable interactive UI components.
- Separating structure, styling, and functionality.

## Future Improvements

- Add smooth expand and collapse animations.
- Implement an option to keep only one section open at a time.
- Improve accessibility with ARIA attributes.
- Add keyboard navigation.
- Make the component fully responsive.

## Author

**Metin Yüksel**

GitHub: [yazilimciogretmen35](https://github.com/yazilimciogretmen35)
