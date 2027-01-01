# LOCAL AGENT

**Python coding assistant prototype**

A local experiment in reviewing model suggestions before they change files. The prototype includes workspace path checks, file reads, creation, editing and backups.

## Workflow

```mermaid
flowchart LR
    A["Workspace file"] --> B["Proposed edit"] --> C["Approval"] --> D["Write and review"]
```

![Illustrative example — example.py   /   Edit awaiting approval](demo.png)

Synthetic illustration · No live records

A separate test path checks Python syntax with ast.parse and asks for permission to run a process with a timeout. Syntax checks cannot establish runtime safety.

## Evidence and limits

No independent test report was available. Path checks and approval prompts still need negative tests.

[Back to profile](../../README.md)
