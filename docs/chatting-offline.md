# Chatting Offline

This chapter shows you how to start a conversation with your local AI model. No account, no API keys, no internet needed after the model is downloaded.

## Step 1: Start a chat

Open your terminal or command prompt and run:

```
ollama run llama3.2:3b
```

Replace `llama3.2:3b` with whatever model you downloaded.

Ollama will load the model and show a prompt like `>>>`. You are now chatting.

## Step 2: Type your first message

Type something like:

```
Hello! Can you help me write a short thank-you note?
```

Press Enter. The model will reply right there in your terminal. Everything happens on your computer — nothing is sent over the internet.

Keep typing to continue the conversation. The model remembers what you said earlier in the same chat.

## Step 3: End the chat

When you are done, type:

```
/bye
```

Or press `Ctrl + D`. This exits the chat and returns you to your normal command prompt.

## Useful chat commands

| Command | What it does |
|---------|--------------|
| `/bye` | Exit the chat |
| `/set` | Show or change chat settings |
| `/show` | Show information about the current model |
| `/help` | Show available commands |
| `Ctrl + C` | Stop a response that is mid-stream |

## Chat in a new window

Each time you run `ollama run`, you start a fresh chat. The model does not remember past conversations once you exit — it only remembers messages within the current session. If you want a clean slate, just start a new `ollama run`.

## Tips for better results

- **Be specific.** Instead of "write something," try "write a 3-sentence thank-you note for a birthday gift."
- **Ask it to roleplay.** "Explain this like I'm ten years old" works well.
- **Ask it to revise.** "Make that shorter" or "make it more polite."
- **It can make mistakes.** Local models are helpful but not perfect. Double-check important facts.

## Privacy reminder

Because this runs locally, your conversations stay on your computer. No account is created, no keys are required, and nothing is uploaded to a company.

## What comes next

You are all set. Use the printable checklist to confirm your setup, or explore the FAQ if something comes up.

Next: [Printable setup checklist](printable-checklist.md)
