# Local AI queue

Cloud bots hand bulk busy work to local models so they stay fast and cheap.

- Mac mini: qwen3:14b for fast, high-volume work (summaries, sorting, tagging).
- MacBook Pro: qwen3.5:27b for heavier drafts and image checks.
- Both run through Ollama. A shared Google Drive folder is the queue.

## A job file (example, made up)

```json
{
  "id": "example-001",
  "created_by": "Side Hustle Scout",
  "created_at": "2026-12-08T09:00:00-06:00",
  "task": "summarize",
  "route": "mini",
  "prompt": "Summarize the 5 main complaints in these reviews. Return a bulleted list.",
  "input_text": "...review text goes here..."
}
```

A worker on each Mac checks the folder about once a minute, runs the job on the local model, and writes the answer to a "done" folder. Failures go to a "failed" folder.

## Rules
1. Local output is a draft. It never makes a pass or fail call and never writes final customer copy.
2. Every job is self-checked by both Macs against a saved test set before a cloud bot looks at it. The local checks only flag problems. They never fix them.
3. A job gets at most one cloud-checked attempt a day.
4. No passwords, keys or account numbers go into a job file.
5. If both Macs are down, the bot does the work itself.
