# interactive-3d-learning

An interactive learning website built with Three.js, featuring 3D visualizations and interactive models to enhance learning and exploration.

This repository contains interactive 3D learning examples and demos.

Pushed from local Codespace by automated assistant.

## How to run locally

Prerequisites:

- Python 3 (for the simple static server) or a static-file server of your choice.

Start a local HTTP server from the project root and open the pages in your browser:

```bash
# from project root
#python -m http.server 8000
```

Then open in your browser:

- http://localhost:8000/usertest.html (quiz demo)
- http://localhost:8000/left.html (navigation buttons)
- http://localhost:8000/introduce.html

Notes:

- Prefer serving via HTTP (above) rather than opening files with `file://` because some resources (audio/images with non-ASCII paths) and JS may fail to load due to browser file-url restrictions or encoding issues.
- If you use VS Code, the Live Server extension also works and will serve the project files.
- If you modify files, refresh the browser to see changes.

If you want, I can add a `.gitignore` and a short CONTRIBUTING guide.
