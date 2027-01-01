# MIMIR

**Personal research prototype**

Can a proposed code change pass a small test suite and still break on other inputs? I explore this question alongside local inference, memory, web research and tool selection.

## Terminal demo · SQLite memory

A fresh database starts empty. The Python memory module stores one fictional note, retrieves it by keyword and deletes it. The final count returns to zero.

![MemoryStore records and recalls a fictional crate location, then forgets it](terminal.gif)

[Static transcript](memory.png) · The animation replays commands and captured output from the memory module. This run uses no model inference.

## Workflow

```mermaid
flowchart LR
    A["Local model · Ollama"] --> B["Candidate change"] --> C["WASI checks"] --> D["Human review"]
```

In experiment 011-C, a combined candidate passed the acceptance set. Two extra JSON inputs, a number and null, triggered TypeError. The next step is to define the input contract and add regression cases.

## Evidence and limits

The experiment report records no installation of this candidate. Results apply only to the tested inputs.

[Back to profile](../../README.md)
