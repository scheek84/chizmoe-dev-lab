# 🧪 Chizmoe's Dev Lab

This repository preserves an archived development-container experiment for Python, Node.js, AI tooling, Bash scripting, and GitHub integration.

**Safety note:** The original four configuration files are packaged in `chizmoe-dev-lab.zip`, not installed as a runnable development environment. The archive uses Node.js 18, a privileged Docker service, an older extension configuration, and a setup command that can mask installation failures. Review and modernize the configuration before building it. Do not run it against sensitive files or a production system.

## ⚙️ What's Inside

- **Python 3.11** with AI libraries (transformers, torch, openai)
- **Node.js 18** with Puppeteer, Axios, OpenAI client
- **GitHub CLI** and Copilot support
- **Docker Compose** for managing multi-container projects
- **VS Code Extensions**:
  - Python, Jupyter, Docker, GitHub Copilot
  - Web Inspector, SingleFile, User Scripts
  - ChatGPT integration for real-time code help
- **Auto-open Ports**: 8000, 3000, 5000

## 🚀 Before using the archive

1. Inspect the archived configuration files before extracting or running anything.
2. Update dependencies and use a supported Node.js release; remove unnecessary privileged container access, Docker-in-Docker, extensions and mounts.
3. Review the development container configuration and installation commands before enabling them. The archived setup has not been tested or security validated.
4. Keep local credentials in an environment variable, a platform secret store, or an approved credential manager. Never put a real API key in version-controlled VS Code settings, a ZIP archive, or a repository commit.

## 🔗 GitHub Auth

```bash
gh auth login
```

## 🪄 Project Maintained by

**Chizmoe** aka the Modern-Day Alchemist of Code 🧙‍♂️
