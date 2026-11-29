# Trishula Function Grapher & Oscilloscope

> **Architect:** Cliff Finneyfrock  
> **Repository:** [TrishulaSoftware/trishula-function-grapher](https://github.com/TrishulaSoftware/trishula-function-grapher)  
> **Status:** Sovereign, Zero-Dependency Standalone Application

---

## ⚡ Overview
Sovereign dynamic mathematical function grapher with AST parser, calculus tangent slope tracer, and Web Audio synthesis feedback.

This application is **100% self-contained**:
* Zero external npm packages
* Zero external CDNs or remote scripts
* Works fully offline directly in any modern browser
* Packaged in a minimal ~15MB Alpine Nginx container

---

## 🚀 Running Locally

### Option 1: Double-Click File
Simply open `index.html` in any web browser.

### Option 2: Run via Docker
```bash
docker run -d --rm -p 8080:80 ghcr.io/trishulasoftware/trishula-function-grapher:latest
```
Then visit `http://localhost:8080`.

---

## 🛠️ Automated CI/CD Workflows
* **GitHub Pages**: Automatically deploys the static application on push to `main`.
* **GHCR Packages**: Builds and pushes the standalone Docker container to `ghcr.io/trishulasoftware/trishula-function-grapher:latest`.
