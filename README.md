# js-dom-async-module

## Task folder (structure)
```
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

## How to run
1. Open `tasks/todo-interactive/index.html` in a browser.
2. Click any list item to mark it completed. Click again to mark it incomplete.

## Git push procedure (no drag-and-drop)
1. Create a new repository on GitHub named `js-dom-async-module`.
2. From your project root (the folder that contains `js-dom-async-module`), run:
```bash
cd js-dom-async-module
git init
git add .
git commit -m "Initial commit - interactive to-do list"
git remote add origin https://github.com/YOUR-USERNAME/js-dom-async-module.git
git branch -M main
git push -u origin main
```

> Replace `YOUR-USERNAME` with your GitHub username.

## Notes
- The required behavior (onClick + `classList.toggle`) was implemented exactly as requested.
- The folder structure matches the submission format in the assignment screenshot.
