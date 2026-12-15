# VeyroAI

A static website for VeyroAI, including a browser-based AI workspace with four model profiles.

## Pages

- `index.html` — VeyroAI destination chooser
- `app.html` — Veyro browser model workspace
- `https://kiramoon1348-creator.github.io/veyroai-site/` — destination chooser
- `https://kiramoon1348-creator.github.io/veyroai-site/AI/Workspace/` — Veyro AI chat workspace
- `https://kiramoon1348-creator.github.io/veyroai-site/VeyroAI/WorkSpace/` — workspace information and steps
- `Landing/page/`, `AI/WorkSpace/`, `VeyroAI/WorkSpace/`, and `VeyroAI/Ai/Workspace/` remain as compatible aliases

## AI models and privacy

The workspace provides four browser-based model profiles:

- **Veyro Astra 1.3** uses Qwen 3.5 and supports image analysis.
- **Veyro Z 1.3** uses Meta Llama 3.2 1B Instruct as its base model, with medium-speed reply limits. It is text-only and is not a separately trained Veyro foundation model.
- **Veyro 5.2** is a text-only profile powered by the same Llama 3.2 1B Instruct weights as Veyro Z.
- **Veyro 6.2** is an image-capable profile powered by the same Qwen 3.5 weights as Veyro Astra.

Veyro 5.2 and 6.2 are usable profiles, not separately trained Veyro foundation models. The selected model downloads on first use; prompts and conversations are processed in the browser and are not sent to an AI API. These profiles do not require API keys. A modern browser and an internet connection are required to load the model and its runtime.

Custom plugins are instruction sets saved in that browser's local storage. They do not execute code or connect to external services.

## Hosting

This site deploys to GitHub Pages on pushes to `main` and uses the repository's standard project-site URL. Enable **Settings → Pages → Build and deployment → GitHub Actions** in the repository if Pages is not already enabled. No custom domain is configured.
