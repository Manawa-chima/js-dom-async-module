# Introduction to DOM and Async – Learning Experience  

This README documents my learning experience during the **Introduction to DOM and Async** course. The course focused on building a strong foundation in manipulating the Document Object Model (DOM) and handling asynchronous operations in JavaScript.

## What I Learned  

- **DOM Manipulation**  
  - Selecting, creating, and updating HTML elements with JavaScript.  
  - Structuring code for clear separation between HTML, CSS, and JS.  

- **Event Handling**  
  - Attaching events using `onclick` and `addEventListener`.  
  - Using `.classList.toggle()` to switch between states dynamically.  

- **Styling via JavaScript**  
  - Changing element colors, visibility, and content dynamically.  

- **Asynchronous JavaScript**  
  - Understanding callbacks and promises.  
  - Basics of how async operations work in browsers.  

## Practical Project – Interactive To-Do List  

As part of the course, I built a **Simple Interactive To-Do List**:  
- Added a heading and list items dynamically.  
- Used CSS to define default colors and hidden tick icons.  
- Implemented JavaScript event handling to toggle completed states.  
- Organized files into separate `index.html`, `style.css`, and `script.js` files following best practices.  

## Skills Gained  

- Clearer understanding of DOM structure and manipulation.  
- Ability to make static pages interactive using JavaScript.  
- Improved code organization and maintainability.  
- Basic grasp of asynchronous programming concepts.  

## Repository Structure  

js-dom-async-module/
  README.md
  tasks/
    todo-interactive/
      index.html
      style.css
      script.js
```

## Assignment implemented
The interactive to-do list was implemented to match the instructions provided:

1. A heading `<h1>` with the text **Interactive To Do List** is present in `index.html`.
2. A list is created using the `<ul>` tag. List items are `<li>` elements inside `tasks/todo-interactive/index.html`.
3. Default color for list items is gray (set in `style.css`).
4. A tick/check icon (`✔`) is placed on the right of each item and is hidden by default (`.tick` has `opacity:0`).
5. An **onClick** event handler is implemented using an inline `onclick` attribute on each `<li>` that calls `toggleTask(this)`.
   - The handler uses `classList.toggle('completed')` to change the state.
   - When `completed` is added, the item color changes and the tick icon becomes visible.
6. Toggling between completed and incomplete states is supported (click again to undo).
7. Keyboard support is included: pressing **Enter** or **Space** while an item is focused will toggle it.
