# Printable Setup Checklist

Print this page and check off each step as you go. No account, no keys, everything offline.

## Local AI Setup Checklist

### Before you begin
- [ ] Computer is plugged in or fully charged
- [ ] At least 10 GB of free disk space
- [ ] Internet connection (needed for downloads only)

### 1. Install Ollama
- [ ] Downloaded Ollama from https://ollama.com
- [ ] Ran the installer for Windows / Mac / Linux
- [ ] `ollama --version` shows a version number
- [ ] `ollama list` runs without an error

### 2. Download a model
- [ ] Chose a model (recommended: `llama3.2:3b`)
- [ ] Ran `ollama pull llama3.2:3b`
- [ ] Download finished
- [ ] `ollama list` shows the model

### 3. Chat offline
- [ ] Ran `ollama run llama3.2:3b`
- [ ] Sent a message and received a reply
- [ ] Turned off Wi-Fi / unplugged ethernet
- [ ] Sent another message and received a reply (confirms offline)
- [ ] Ended chat with `/bye` or `Ctrl + D`

### Done
- [ ] Local AI is ready to use anytime, offline, with no account and no keys

---

### Useful commands to keep handy

| Task | Command |
|------|---------|
| Check Ollama version | `ollama --version` |
| List installed models | `ollama list` |
| Download a model | `ollama pull <model-name>` |
| Start a chat | `ollama run <model-name>` |
| End a chat | `/bye` or `Ctrl + D` |
| Remove a model | `ollama rm <model-name>` |

---

Produced by **Asdale Dynamics, LLC** — beginner-friendly AI education, books, and tools.
