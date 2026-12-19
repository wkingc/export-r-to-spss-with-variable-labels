FROM node:22-bookworm-slim AS codex
RUN npm install --global @openai/codex && codex --version

FROM rocker/r-ver:4.6.2
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
    wget git openssh-client ripgrep python3 pspp \
    libcurl4-openssl-dev libssl-dev libxml2-dev libicu-dev libuv1-dev \
    libfontconfig1-dev libfreetype6-dev libharfbuzz-dev libfribidi-dev \
    libpng-dev libtiff-dev libjpeg-dev \
    && rm -rf /var/lib/apt/lists/*
RUN /rocker_scripts/install_quarto.sh 1.11.9
COPY --from=codex /usr/local/bin/node /usr/local/bin/node
COPY --from=codex /usr/local/lib/node_modules/@openai /usr/local/lib/node_modules/@openai
RUN ln -s /usr/local/lib/node_modules/@openai/codex/bin/codex.js /usr/local/bin/codex \
    && useradd --create-home --shell /bin/bash vscode
USER vscode
