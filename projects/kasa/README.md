# KASA

**MVP specification**

A personal finance concept that separates the account balance from money available after planned debt payments.

## Proposed flow

```mermaid
flowchart LR
    A["Balance"] --> B["Debt due"] --> C["Available amount"]
```

![Illustrative example — 1,000 balance   /   300 due   /   700 available](demo.png)

Synthetic illustration · No live records

The example assumes one payment and no additional obligations. A first prototype could clarify how overdue and partial payments affect the result.

## Evidence and limits

Only a planning document was available. The flow is proposed.

[Back to profile](../../README.md)
