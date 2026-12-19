# Overview

This is the code used to create the tutorial at <a href="https://www.kingcopeland.com/export-r-to-spss-with-variable-labels/" target="_blank">https://www.kingcopeland.com/export-r-to-spss-with-variable-labels/</a>.

## Dev container

With Docker running and the Dev Containers extension installed in VS Code,
open this folder and run **Dev Containers: Reopen in Container** from the
Command Palette. The first setup restores the R packages from `renv.lock`
inside the container. This can take several minutes. If you already have a
container, run **Dev Containers: Rebuild Container** to use R 4.6.2 and
Quarto 1.11.9.

- **Codex** — Open Codex in the VS Code sidebar or run `codex` in the
  container terminal. Sign in when prompted.
- **HTML preview** — Right-click `index.html` or another HTML file in the
  Explorer and select **Show Preview**. The checked-in tutorial is ready to
  view without rendering.
- **Browser preview** — Run `python3 -m http.server 8000 --bind 127.0.0.1`
  from the repo root and open [localhost:8000](http://localhost:8000/).
  Stop the server with Ctrl+C.
- **Rebuild the tutorial** — Run `sh render.sh` in the container terminal.
  This runs Quarto, R and PSPP and rewrites `index.html` and the export files.
