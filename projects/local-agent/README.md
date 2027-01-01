# LOCAL AGENT

**Python coding assistant prototype**

A local experiment in reviewing model suggestions before they change files. The prototype includes workspace path checks, file reads, creation, editing and backups.

## Terminal demo · Approval before execution

The Python runner checks the syntax of a disposable sample, displays its code and asks for permission. The demo supplies `e` (Turkish for yes) to the approval prompt. The sample prints `25` and exits successfully.

![Python syntax check, approval prompt and successful test output](terminal.gif)

[Static transcript](runner.png) · This animation replays the commands and output of a real test run in a temporary workspace. It demonstrates the test runner only. No model was called.

## Workflow

```mermaid
flowchart LR
    A["Workspace file"] --> B["Proposed edit"] --> C["Approval"] --> D["Write and review"]
```

A separate test path checks Python syntax with ast.parse and asks for permission to run a process with a timeout. Syntax checks cannot establish runtime safety.

## Evidence and limits

No independent test report was available. Path checks and approval prompts still need negative tests.

[Back to profile](../../README.md)
