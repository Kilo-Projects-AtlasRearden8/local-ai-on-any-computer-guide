# Picking a Model

An AI model is the "brain" Ollama runs. Ollama itself is just the runner — you download models separately.

This chapter helps you pick a model that fits your computer, download it, and understand what the names mean.

## Step 1: Understand model sizes

Models come in different sizes. Bigger models are smarter but need more memory (RAM) and disk space. Smaller models run faster on older computers.

| Model size | Rough RAM needed | Good for |
|------------|------------------|----------|
| Small (~1–3 billion parameters) | 4–8 GB | Laptops, older computers, quick questions |
| Medium (~7–8 billion parameters) | 8–16 GB | Most everyday chats, writing help |
| Large (~14–35 billion parameters) | 16–32 GB | Harder reasoning, coding help |
| Very large (70 billion+) | 32–80+ GB | Powerful desktops only |

"Parameters" are just a measure of model size. You do not need to memorize the number — use the RAM column as your guide.

### How to check your RAM

- **Windows:** Press `Ctrl + Shift + Esc`, open Task Manager, go to the Performance tab, and look at Memory.
- **Mac:** Click the Apple menu → About This Mac (or System Settings → General → About) and look for Memory.
- **Linux:** Open a terminal and run `free -h`.

## Step 2: Pick a beginner model

Here are good starter models available on Ollama:

| Model | What it is | Best for |
|-------|------------|----------|
| `llama3.2:3b` | Small, fast general model | Everyday chat, writing, summaries |
| `llama3.2:1b` | Tiny, very fast | Older computers, quick tests |
| `llama3.1:8b` | Strong general model | If you have 16 GB RAM or more |
| `phi3.5` | Small, capable model by Microsoft | Writing and reasoning on modest hardware |
| `qwen2.5:7b` | Strong multilingual model | Everyday use, non-English languages |

**Recommendation:** Start with `llama3.2:3b`. It is small enough for most computers and good enough for everyday chatting. You can always download a bigger one later.

## Step 3: Download the model

Open your terminal or command prompt and run:

```
ollama pull llama3.2:3b
```

You will see a download progress bar. The file is a few gigabytes, so this may take several minutes depending on your internet speed.

You only need the internet for this download. Afterward, everything works offline.

To see your downloaded models:

```
ollama list
```

You should see `llama3.2:3b` in the list.

## Step 4: Download more models (optional)

You can have many models installed and switch between them:

```
ollama pull phi3.5
ollama pull llama3.1:8b
```

Each model takes several gigabytes of disk space, so only download what you have room for. Check your free disk space before downloading large models.

## Step 5: Remove a model you no longer need

```
ollama rm llama3.2:1b
```

This frees up disk space.

## What comes next

Now that you have a model, you can start chatting with it — entirely offline.

Next: [Chatting offline](chatting-offline.md)
