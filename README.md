# VeyroAI

A static website for Veyro Astra 1.3, including a browser-based AI workspace.

## Pages

- `index.html` — VeyroAI.com destination chooser
- `app.html` — Veyro Astra chat workspace
- `/` — chooser for the AI workspace or workspace steps
- `/AI/Workspace/` — Veyro AI chat workspace
- `/VeyroAI/WorkSpace/` — workspace information and steps
- `Landing/page/`, `AI/WorkSpace/`, `VeyroAI/WorkSpace/`, and `VeyroAI/Ai/Workspace/` remain as compatible aliases

Custom domain routes:

- `https://veyroai.com/`
- `https://veyroai.com/AI/Workspace/`

## AI and privacy

The workspace runs its built-in Qwen 3.5 model in the visitor's browser. The model files download on first use; prompts and conversations are processed in the browser and are not sent to an AI API. A modern browser and an internet connection are required to load the model and its runtime.

Custom plugins are instruction sets saved in that browser's local storage. They do not execute code or connect to external services.

## Hosting

This site deploys to GitHub Pages on pushes to `main`. Enable **Settings → Pages → Build and deployment → GitHub Actions** in the repository if Pages is not already enabled. Point the domain's apex A records to GitHub Pages (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, and `185.199.111.153`).
