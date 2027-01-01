# FİRE

**v0.2 · Midnight Violet · In development**

How much raw material does an order need when preparation reduces its weight? FİRE connects customer recipes and orders to stock batches, production loss and actual cost.

## Workflow

```mermaid
flowchart LR
    A["Flutter client"] --> B["FastAPI REST API"] --> C["Python calculations"] --> D["SQLite records"]
```

![Illustrative example — 100 kg raw   /   80 kg net   /   20% loss](demo.png)

Synthetic illustration · No live records

At a constant 20% loss, an 80 kg target requires 100 kg of input. The inverse calculation divides by 0.8. Stock checks must also account for how much is available in each batch. PDF exports provide a separate view of the records.

## Evidence and limits

The January 2027 project report records 33 passing Python tests and 7 passing Flutter tests. Scenarios include duplicate submissions, insufficient stock, cancellation and PDF permissions. Flutter analysis still reported 24 informational findings. Device checks, print review and field validation remain open.

[Back to profile](../../README.md)
