# AlmiamiGO

Logistics platform for air cargo forwarding, built and run end to end by Jorge Sanchez for a Miami freight forwarder.

## Features

### Home

Tiles open each module from one dashboard.

![Home dashboard](docs/screenshots/07-home-tiles.png)

*Home dashboard*

### Local Pickups

- Track a pickup from request through delivery.
- Assign an in-house driver from a dropdown.
- Send WhatsApp notifications to drivers and customers.

![Local Pickups](docs/screenshots/08-local-pickups.png)

*Local Pickups*

### Reimbursements

- Customs-release (CR) and SED reimbursements.
- Per-item agent profit rules.
- Each reimbursement is tracked through to invoicing.

![Reimbursements](docs/screenshots/09-reimbursements.png)

*Reimbursements*

### Invoicing

- **Master Invoices** bundle tasks. Each task can produce a Total Invoice PDF.
- **Dangerous-goods (DG) invoices** apply UN charges.
- For specific destinations, a customs-release document package PDF is generated and emailed automatically.
- **Regenerate PDFs** is limited to admins. It rebuilds documents with the current layout, accepts the rebuild only when the recomputed total matches, and logs who ran it.

![All invoices](docs/screenshots/10-invoices-all.png)

*All invoices*

![Master invoices](docs/screenshots/11-invoices-master.png)

*Master invoices*

### AI document reader

Reads uploaded customs and airline documents: CR import fees, air waybills, DG declarations, and SED filings.

- Azure OpenAI, with Azure Document Intelligence as fallback.
- Calculated amounts stay as computed.
- Values the user typed stay as entered.
- Skips a model call when it would not change the result.

![AI document reader](docs/screenshots/12-ai-scanner.png)

*AI document reader*

### Reports

- Profitability reports.
- A Report Builder for custom views.
- Exports.

No Reports screenshot in this set.

### Air cargo

- **Air waybills** with derived charges (rate × weight, plus other charges) and flight status.
- **Pre Alerts** with Ready, In Progress, and Completed statuses. The app generates an Excel Pre Alert and an AWB PDF, and emails both shipment documents in one click, with attachments and remembered recipients.
- **Cargo tracking** for American Airlines Cargo and LATAM Cargo via scheduled jobs, with status history.

### MCP server

A Model Context Protocol server lets AI agents query shipment data. It is read-mostly: writes go through a small set of scoped tools.

### Platform

- Microsoft Entra ID sign-in with silent session renewal.
- Role-based access and an activity log.
- Email through Microsoft Graph.
- Documents stored compressed.

## Tech stack

- **Frontend:** React 19, TypeScript, Vite, MUI, on Azure Static Web Apps
- **Backend:** Python, FastAPI, SQLAlchemy, on Railway (Docker)
- **Database:** MariaDB
- **Auth:** Microsoft Entra ID
- **AI:** Azure OpenAI and Azure Document Intelligence
- **Agents:** MCP server, a separate Railway service
- **CI:** GitHub Actions (frontend build, backend tests, MCP tests)

## Architecture

```mermaid
flowchart LR
  Entra["Microsoft Entra ID"]

  subgraph SWA["Azure Static Web Apps"]
    SPA["React SPA"]
  end

  subgraph RW["Railway"]
    API["FastAPI backend"]
    Jobs["Scheduled tracking jobs"]
    MCP["MCP server"]
  end

  DB[("MariaDB")]
  Docs["Excel / PDF"]
  Mail["Microsoft Graph email"]
  WA["WhatsApp notifications"]
  Reader["AI document reader"]
  AOAI["Azure OpenAI"]
  DI["Azure Document Intelligence"]
  AA["American Airlines Cargo"]
  LATAM["LATAM Cargo"]
  Agents["AI agents"]

  Entra --> SPA
  Entra --> API
  SPA --> API
  API --> DB
  API --> Docs
  Docs --> Mail
  API --> WA
  API --> Reader
  Reader --> AOAI
  Reader --> DI
  Jobs --> AA
  Jobs --> LATAM
  Jobs --> API
  Agents --> MCP
  MCP --> API
  MCP --> DB
```

The React app runs on Azure Static Web Apps and calls a FastAPI backend on Railway. The backend stores data in MariaDB, builds Excel and PDF documents, and sends them with Microsoft Graph. It notifies drivers and customers on WhatsApp. The document reader calls Azure OpenAI, and falls back to Azure Document Intelligence. Scheduled jobs track American Airlines Cargo and LATAM Cargo. A separate MCP service on Railway lets AI agents read shipment data and call scoped write tools. Microsoft Entra ID handles sign-in.

## Screenshots

All screenshots use demo/test data. Air cargo is shown below; the other modules are shown in their sections above.

![Pre Alert grid](docs/screenshots/01-prealert-grid-documents-column.png)

*Pre Alert grid*

![Pre Alert dialog with Ready status](docs/screenshots/02-prealert-dialog-ready-status.png)

*Pre Alert dialog with Ready status*

![AWB details and charges](docs/screenshots/03-awb-details-charges-summary.png)

*AWB details and charges*

![Generated AWB PDF](docs/screenshots/04-awb-pdf-preview.png)

*Generated AWB PDF (contact details blurred)*

![Email shipment documents dialog](docs/screenshots/05-email-dialog-attachments.png)

*Email shipment documents dialog*

![Cargo tracking drawer](docs/screenshots/06-cargo-status-drawer.png)

*Cargo tracking drawer*

## My role

I designed, built, and operate AlmiamiGO end to end: backend, frontend, database, CI/CD, cloud deploy, and the AI/MCP integration.

The source is private and available on request.

## Links

- [GitHub](https://github.com/jsanc223)
- [LinkedIn](https://linkedin.com/in/jorge-sanchez-126a58441)
