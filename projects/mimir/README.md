# MIMIR

**Personal research prototype**

Can a proposed code change pass a small test suite and still break on other inputs? I explore this question alongside local inference, memory, web research and tool selection.

## Workflow

```mermaid
flowchart LR
    A["Local model · Ollama"] --> B["Candidate change"] --> C["WASI checks"] --> D["Human review"]
```

![Illustrative example — 6 of 16   →   16 of 16   /   Review pending](demo.png)

Synthetic illustration · No live records

In experiment 011-C, a combined candidate passed the acceptance set. Two extra JSON inputs, a number and null, triggered TypeError. The next step is to define the input contract and add regression cases.

## Evidence and limits

The experiment report records no installation of this candidate. Results apply only to the tested inputs.

[Back to profile](../../README.md)
