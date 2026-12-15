# VeyroAI

A static website for Veyro Astra 1.3 and Veyro Z 1.3, including a browser-based AI workspace.

## Pages

- `index.html` — VeyroAI destination chooser
- `app.html` — Veyro Astra and Veyro Z chat workspace
- `https://kiramoon1348-creator.github.io/veyroai-site/` — destination chooser
- `https://kiramoon1348-creator.github.io/veyroai-site/AI/Workspace/` — Veyro AI chat workspace
- `https://kiramoon1348-creator.github.io/veyroai-site/VeyroAI/WorkSpace/` — workspace information and steps
- `Landing/page/`, `AI/WorkSpace/`, `VeyroAI/WorkSpace/`, and `VeyroAI/Ai/Workspace/` remain as compatible aliases

## AI models and privacy

The workspace provides two browser-based model profiles:

- **Veyro Astra 1.3** uses Qwen 3.5 and supports image analysis.
- **Veyro Z 1.3** uses Meta Llama 3.2 1B Instruct as its base model, with medium-speed reply limits. It is text-only and is not a separately trained Veyro foundation model.

The selected model downloads on first use; prompts and conversations are processed in the browser and are not sent to an AI API. These profiles do not require API keys. A modern browser and an internet connection are required to load the model and its runtime.

## Upcoming models

**Veyro 5.2** and **Veyro 6.2** appear as disabled choices until their engines are confirmed. They are not connected to inference and do not accept prompts yet.

Custom plugins are instruction sets saved in that browser's local storage. They do not execute code or connect to external services.

## Hosting

This site deploys to GitHub Pages on pushes to `main` and uses the repository's standard project-site URL. Enable **Settings → Pages → Build and deployment → GitHub Actions** in the repository if Pages is not already enabled. No custom domain is configured.
