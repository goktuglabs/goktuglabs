# FİRE

**v0.2 · Midnight Violet · Working web app in development**

How much raw material does an order need when preparation reduces its weight? FİRE connects customer recipes and orders to stock batches, production loss and actual cost.

## Desktop walkthrough

The dashboard shows 16 kg of production and 5 kg of production loss. The next two screens show available stock by batch and loss percentages by material. This seven-second loop uses three screenshots captured in Chrome from a running Flutter web build connected to FastAPI and a fresh SQLite database seeded with fictional DEMO records.

![Dashboard, inventory batches and loss analysis in the running web app](tour.gif)

[Dashboard](dashboard.png) · [Stock by batch](stock.png) · [Loss analysis](loss.png)

## Mobile web

The same session at 390 × 844 pixels shows the compact dashboard and bottom navigation. This is a browser viewport capture. Native Android device testing remains separate.

<img src="mobile.png" width="320" alt="FİRE mobile web dashboard with production and order cards">

## Workflow

```mermaid
flowchart LR
    A["Flutter client"] --> B["FastAPI REST API"] --> C["Python calculations"] --> D["SQLite records"]
```

At a constant 20% loss, an 80 kg target requires 100 kg of input. The inverse calculation divides by 0.8. Stock checks must also account for how much is available in each batch. PDF exports provide a separate view of the records.

## Evidence and limits

The January 2027 project report records 33 passing Python tests and 7 passing Flutter tests. Scenarios include duplicate submissions, insufficient stock, cancellation and PDF permissions. Flutter analysis still reported 24 informational findings. Device checks, print review and field validation remain open.

[Back to profile](../../README.md)
