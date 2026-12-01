# Module 6 Week 2 Day 1 In-Class Exercise / Demo — Redux Counter (Vanilla JS)

**Student Name:** Migo Sea  
**Student GitHub:** [https://github.com/MigoSea](https://github.com/MigoSea)  
**Repository:** [m6-w2-d1-demo](https://github.com/MigoSea/m6-w2-d1-demo)  
**Course:** Full Stack Web Development (WEB503 / WEB803) — Westcliff University  
**Submission:** GAP Week 6 Day 1 Exercise  

---

## 📌 Overview
This repository implements the **Redux Counter (Vanilla CDN)** in-class exercise/demo (`counter-Vanilla`). It demonstrates Redux core concepts (`store`, `reducer`, `getState()`, `dispatch()`, and `subscribe()`) using Vanilla JavaScript without React or build bundlers.

---

## 📂 Project Structure
```text
m6-w2-d1-demo/
│
├── counter-Vanilla/
│   ├── index.html          # HTML buttons + Redux CDN + reducer, store, render & click handlers
│   └── package.json        # Basic dependencies and scripts
│
├── screenshots/            # Multi-portion verification screenshots
│   ├── 01_terminal_npm_install.png
│   ├── 02_vscode_index_html_part1.png
│   ├── 03_vscode_index_html_part2.png
│   ├── 04_vscode_index_html_part3.png
│   ├── 05_vscode_package_json.png
│   ├── 06_browser_counter_initial.png
│   └── 07_browser_counter_active.png
│
├── .gitignore
└── README.md
```

---

## ⚙️ Implemented Features (`counter-Vanilla/index.html`)

1. **Reducer Function (`counter(state, action)`):**
   - Initializes default state to `0` when `typeof state === 'undefined'`.
   - Handles `'INCREMENT'` (`state + 1`) and `'DECREMENT'` (`state - 1`) actions.
2. **Redux Store & Subscription:**
   - Creates the store using `Redux.createStore(counter)`.
   - Renders state into `#value` via `render()` and subscribes to store updates with `store.subscribe(render)`.
3. **Interactive Controls:**
   - **`+` (`#increment`):** Dispatches `{ type: 'INCREMENT' }`.
   - **`-` (`#decrement`):** Dispatches `{ type: 'DECREMENT' }`.
   - **`Increment if odd` (`#incrementIfOdd`):** Dispatches `{ type: 'INCREMENT' }` only when `store.getState() % 2 !== 0`.
   - **`Increment async` (`#incrementAsync`):** Waits `1000ms` via `setTimeout` and dispatches `{ type: 'INCREMENT' }`.

---

## 🚀 Setup & Running Locally

1. Navigate to the `counter-Vanilla` folder:
   ```bash
   cd counter-Vanilla
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Preview `index.html` using VS Code **Live Server** or open `counter-Vanilla/index.html` directly in your browser.

---

## 📸 Visual Verification Screenshots

| Portion # | File Name | Description |
|:---|:---|:---|
| **Portion 1** | `screenshots/01_terminal_npm_install.png` | Terminal: Running `npm install` inside `counter-Vanilla` |
| **Portion 2** | `screenshots/02_vscode_index_html_part1.png` | VS Code: HTML layout, Redux CDN & `counter` reducer |
| **Portion 3** | `screenshots/03_vscode_index_html_part2.png` | VS Code: `Redux.createStore`, `render()`, `subscribe()` & `+`/`-` handlers |
| **Portion 4** | `screenshots/04_vscode_index_html_part3.png` | VS Code: `incrementIfOdd` & `incrementAsync` (`1000ms`) handlers |
| **Portion 5** | `screenshots/05_vscode_package_json.png` | VS Code: `package.json` inside `counter-Vanilla` |
| **Portion 6** | `screenshots/06_browser_counter_initial.png` | Browser Preview: Initial state (`Clicked: 0 times`) |
| **Portion 7** | `screenshots/07_browser_counter_active.png` | Browser Preview: Working state after actions (`Clicked: 15 times`) |
