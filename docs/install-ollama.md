# Install Ollama

Ollama is the free, open-source app that downloads and runs AI models on your computer. It handles the technical parts so you can just chat.

This chapter walks you through installing Ollama on Windows, Mac, and Linux, then verifying it works.

## Step 1: Download Ollama

1. Go to https://ollama.com
2. Click the download button for your computer:
   - **Windows** — choose the Windows installer
   - **Mac** — choose the Mac installer (Apple Silicon or Intel)
   - **Linux** — choose the Linux install option
3. Save the installer somewhere easy to find, like your Downloads folder.

You do not need to create an account to download Ollama.

## Step 2: Install Ollama

### Windows

1. Open the installer you downloaded (usually `OllamaSetup.exe`).
2. Follow the prompts. Accept the default settings unless you have a reason to change them.
3. When it finishes, Ollama runs in the background. You will see a small Ollama icon in your system tray (near the clock).
4. Open a Command Prompt or PowerShell window and type:

   ```
   ollama --version
   ```

   You should see a version number like `0.5.x` or similar. If you see that, Ollama is installed.

### Mac

1. Open the installer you downloaded (usually `Ollama-darwin.zip`, then drag Ollama into your Applications folder).
2. Open Ollama from your Applications folder.
3. Ollama runs in the menu bar (near the clock).
4. Open Terminal and type:

   ```
   ollama --version
   ```

   You should see a version number. If you see that, Ollama is installed.

### Linux

1. Open a terminal.
2. Run the official install script:

   ```
   curl -fsSL https://ollama.com/install.sh | sh
   ```

   This downloads and installs Ollama for you. You do not need an account.
3. When it finishes, type:

   ```
   ollama --version
   ```

   You should see a version number. If you see that, Ollama is installed.

   If the command is not found, close your terminal and open a new one, then try again.

## Step 3: Verify Ollama is running

In your terminal or command prompt, run:

```
ollama list
```

You should see a short list (possibly empty) of models. No error means Ollama is working.

If you get an error like `"ollama" is not recognized`, make sure you finished the install and restarted your terminal.

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| `ollama` command not found | Restart your terminal. On Windows, restart your computer after install. |
| Installer will not open | Make sure you downloaded the right version for your computer (Windows vs. Mac vs. Linux). |
| Ollama icon does not appear | Search your Start menu or Applications folder for "Ollama" and open it manually. |
| Nothing happens after `ollama --version` | Wait a moment, then try again. Ollama may still be starting in the background. |

## What comes next

Ollama is now installed, but it does not have any AI models yet. Think of Ollama as an empty bookshelf.

Next: [Picking a model](picking-models.md)
