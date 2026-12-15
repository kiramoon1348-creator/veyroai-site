# VeyroAI

A static website for Veyro Astra 1.3, including a browser-based AI workspace.

## Pages

- `index.html` — public landing page
- `app.html` — Veyro Astra chat workspace
- `VeyroAI/WorkSpace/` — landing page with Veyro information
- `VeyroAI/Ai/Workspace/` — Veyro AI chat workspace
- `Landing/page/` and `AI/WorkSpace/` remain as compatible aliases

On the current GitHub Pages project host, the public routes will be:

- `https://kiramoon1348-creator.github.io/veyroai-site/VeyroAI/WorkSpace/`
- `https://kiramoon1348-creator.github.io/veyroai-site/VeyroAI/Ai/Workspace/`

## AI and privacy

The workspace runs its built-in Qwen 3.5 model in the visitor's browser. The model files download on first use; prompts and conversations are processed in the browser and are not sent to an AI API. A modern browser and an internet connection are required to load the model and its runtime.

Custom plugins are instruction sets saved in that browser's local storage. They do not execute code or connect to external services.

## Hosting

This site deploys to GitHub Pages on pushes to `main`. Enable **Settings → Pages → Build and deployment → GitHub Actions** in the repository if Pages is not already enabled.
