# Local AI on Any Computer

A beginner-friendly manual for running AI models entirely on your own computer — no account, no API keys, no internet required after setup.

## Who this is for

You do not need to be a programmer. You do not need a fancy computer. If you can download a file and click an icon, you can follow this guide.

This manual is written in plain English, step by step, like a friend would explain it. It was produced by **Asdale Dynamics, LLC**, an Indiana company focused on beginner-friendly AI education, books, and practical tools.

## What you will learn

1. Install Ollama — the free app that runs local AI models.
2. Pick a model — choose one that fits your computer.
3. Chat offline — talk to your AI with no account and no keys.
4. Printable setup checklist — track your progress on paper.

## What "local AI" means

Most AI tools run on someone else's computer (a server). You send your words over the internet, and a company processes them.

Local AI runs on your own computer instead. Nothing leaves your machine. You do not need an internet connection to chat once the model is downloaded. You do not need to create an account, and you do not need API keys.

## What you need

- A computer (Windows, Mac, or Linux)
- At least 10 GB of free disk space to start
- About 15–30 minutes for setup
- An internet connection for the initial download only

## Quick start

1. Download and install Ollama from https://ollama.com (no account needed).
2. Open a terminal and run `ollama --version` to verify the install.
3. Download a model: `ollama pull llama3.2:3b`
4. Start chatting: `ollama run llama3.2:3b`
5. End the chat with `/bye` or `Ctrl + D`.

Everything after step 3 works offline.

## Project contents

- `docs/` — Markdown version of the manual (intro, install Ollama, picking models, chatting offline, printable checklist, FAQ).
- `site/` — Static HTML mirror of the manual with CSS and print styles. Open `site/index.html` in any browser. No build step required.

## License

MIT License. Copyright (c) 2026 Asdale Dynamics, LLC. See `LICENSE` for details.

## About Asdale Dynamics, LLC

This manual and the companion static HTML site were produced by **Asdale Dynamics, LLC**, an Indiana company (formed October 2026) founded by Dylan Asdale, a registered nurse turned AI author. The LLC focuses on beginner-friendly AI education, books and guides, and practical tools. Dylan's book *The Massive AI Manual* and hub site dylanasdale.github.io explain AI "like a friend would": plain English, step by step, never condescending.
