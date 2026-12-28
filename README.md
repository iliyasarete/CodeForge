# ⚡ CodeForge — Live Code Playground

<div align="center">
<img src="assets/demo.svg" alt="CodeForge — animated demo" width="100%"/>
</div>


> Write HTML, CSS & JavaScript on the left. Watch it run on the right. Instantly.

**▶ Live demo:** https://iliyasarete.github.io/CodeForge/

## ✨ Features
- 🟧🟦🟨 **Three editors with syntax highlighting** (CodeMirror) + line numbers, plain-textarea fallback if CDN is offline
- 👀 **Live preview** in a sandboxed iframe (`srcdoc`, `allow-scripts`) — auto-runs as you type (debounced) or with **Ctrl+Enter**
- 🖥️ **Real console bridge** — `console.log/warn/error` and uncaught exceptions from your code stream into the console panel via `postMessage`
- 📚 **5 built-in templates** — landing page, counter app, to-do app, canvas snake game, gradient studio
- 💾 **Save snippets** by name (localStorage) — reload them anytime
- ↗️ Open result in a new tab · ⬇️ **Export a single `.html` file** of your creation · 📋 copy any pane

## 🧪 Demo idea for your department
1. Pick the **🐍 Mini canvas game** template → play it live.
2. Change the snake color / speed in CSS+JS → it updates as you type.
3. Export `.html` → open the file anywhere → it works standalone. *"You built that in the browser?"* 😎

## 🚀 Run
Open `index.html` (CodeMirror loads from CDN; editor still works offline without highlighting).

## ❤️ Author
Made by [@iliyasarete](https://github.com/iliyasarete) · MIT License
