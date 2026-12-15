# VeyroAI

A static website for Veyro Astra 1.3, including a browser-based AI workspace.

## Pages

- `index.html` — VeyroAI destination chooser
- `app.html` — Veyro Astra chat workspace
- `https://kiramoon1348-creator.github.io/veyroai-site/` — destination chooser
- `https://kiramoon1348-creator.github.io/veyroai-site/AI/Workspace/` — Veyro AI chat workspace
- `https://kiramoon1348-creator.github.io/veyroai-site/VeyroAI/WorkSpace/` — workspace information and steps
- `Landing/page/`, `AI/WorkSpace/`, `VeyroAI/WorkSpace/`, and `VeyroAI/Ai/Workspace/` remain as compatible aliases

## AI and privacy

The workspace runs its built-in Qwen 3.5 model in the visitor's browser. The model files download on first use; prompts and conversations are processed in the browser and are not sent to an AI API. A modern browser and an internet connection are required to load the model and its runtime.

Custom plugins are instruction sets saved in that browser's local storage. They do not execute code or connect to external services.

## Hosting

This site deploys to GitHub Pages on pushes to `main` and uses the repository's standard project-site URL. Enable **Settings → Pages → Build and deployment → GitHub Actions** in the repository if Pages is not already enabled. No custom domain is configured.
