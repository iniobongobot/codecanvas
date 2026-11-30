# CodeCanvas Studio

**CodeCanvas Studio** is a zero-setup, browser-based live web development playground and coding practice environment. Write **HTML**, **CSS**, and **JavaScript** in a sleek split-screen code editor on the left and watch your web application render instantaneously in a sandboxed live preview on the right.

---

## ✨ Key Features

- **Split-Screen IDE Workspace:**
  - **Left Pane (Code Editor):** Synchronized line numbers, cursor line/column telemetry, `Tab` indentation (2 spaces), smart `Enter` auto-indent, and auto-closing brackets and quotes (`{}`, `[]`, `()`, `""`, `''`).
  - **Right Pane (Live Preview):** Real-time debounced rendering inside an isolated `<iframe>` sandbox (`sandbox="allow-scripts allow-modals allow-forms allow-popups"`).
  - **Draggable Split Divider:** Smoothly resize the editor and preview panes to fit your workflow, plus a dedicated mobile tab switcher on smaller screens (`< 768px`).

- **Flexible Editing Modes:**
  - **3-Tab Split Mode:** Organize your HTML, CSS, and JavaScript in dedicated tabs.
  - **Single-File HTML Mode:** Toggle seamlessly into a unified single-file HTML document view, automatically parsing `<style>` and `<script>` tags back and forth between modes.

- **Responsive Viewport Testing:**
  - Switch between **Desktop (`100%`)**, **Tablet (`768px`)**, and **Mobile (`375px`)** viewports with one click to verify responsive layouts.

- **Integrated JavaScript Console:**
  - Intercepts `console.log()`, `console.info()`, `console.warn()`, `console.error()`, uncaught runtime errors, and unhandled promise rejections from the preview iframe via `window.postMessage`.
  - Features error count badges, timestamps, a clear button, and a collapsible panel header.

- **Starter Templates & Code Utilities:**
  - Includes five built-in templates: **Interactive Welcome**, **Glassmorphic Profile Card**, **Task Manager App**, **CSS Orbital Animation**, and **Blank Canvas**.
  - **Auto-Run Toggle & Manual Run:** Toggle live updates on or off, or trigger immediate execution anytime.
  - **Code Formatter:** Lightweight built-in indentation formatter for HTML, CSS, and JS.
  - **One-Click HTML Export:** Download your project as a clean, standalone `.html` file ready for deployment or sharing.

---

## 🚀 Getting Started

CodeCanvas Studio is built as a self-contained single-file web application with zero build steps or server dependencies required.

1. Save the application code as `index.html`.
2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Safari, Edge), or serve it with any static file server:
   ```bash
   # Using Python
   python3 -m http.server 8080

   # Or using Node.js serve
   npx serve .
   ```
3. Start editing code on the left and view your changes live on the right!

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Enter` / `Cmd + Enter` | Immediately execute code and refresh the live preview |
| `Tab` | Insert 2 spaces at the cursor position |
| `Enter` | Preserve current line indentation (and auto-indent inside `{}` or `><` blocks) |
| `{`, `[`, `(`, `"`, `'` | Automatically insert matching closing character |

---

## 🛠️ Tech Stack & Architecture

- **Structure & Logic:** Vanilla HTML5 and ES6+ JavaScript (`DOMParser`, `Blob` API, `window.postMessage`)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) (via Play CDN) with custom dark IDE color tokens
- **Typography:** [Inter](https://fonts.google.com/specimen/Inter) & [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) via Google Fonts
- **Sandboxing:** Native `<iframe>` `srcdoc` injection with isolated console bridging

---

## 📄 License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).