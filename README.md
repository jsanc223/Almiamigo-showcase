# AlmiamiGO

Logistics platform for air cargo forwarding, built and run end to end by Jorge Sanchez for a Miami freight forwarder.

## Features

- **Air waybill (AWB) management** with derived charges (rate × weight, plus other charges).
- **Pre Alert workflow** with Ready, In Progress, and Completed statuses. The app generates an Excel Pre Alert and an AWB PDF, and can email both shipment documents in one click, with attachments and remembered recipients.
- **Automatic cargo tracking** for American Airlines Cargo and LATAM Cargo, run by scheduled jobs.
- **MCP server** (Model Context Protocol) so AI agents can query and update shipment data.
- **Role-based access** with Microsoft Entra ID sign-in.
- **Activity log** of work done in the app.

## Tech stack

- **Backend:** Python, FastAPI
- **Frontend:** React, TypeScript, Vite
- **Database:** MariaDB / MySQL
- **Auth:** Microsoft Entra ID
- **Hosting:** Railway
- **CI:** GitHub Actions (frontend build, backend tests, MCP tests)
- **AI:** Azure AI Foundry

## Architecture

```mermaid
flowchart LR
  Entra["Microsoft Entra ID"]

  subgraph Railway["Railway"]
    SPA["React SPA"]
    API["FastAPI backend"]
    Jobs["Scheduled tracking jobs"]
    MCP["MCP server"]
  end

  DB[("MariaDB")]
  Docs["Document generation<br/>Excel / PDF"]
  Mail["Email"]
  AA["American Airlines Cargo"]
  LATAM["LATAM Cargo"]
  Agents["AI agents"]

  Entra --> SPA
  Entra --> API
  SPA --> API
  API --> DB
  API --> Docs
  Docs --> Mail
  Jobs --> AA
  Jobs --> LATAM
  Jobs --> API
  MCP --> API
  MCP --> DB
  Agents --> MCP
```

The browser runs the React SPA. The FastAPI backend stores shipment data in MariaDB, builds Excel and PDF documents, and sends them by email. Scheduled jobs pull tracking from American Airlines Cargo and LATAM Cargo. An MCP server lets AI agents query and update that data. Microsoft Entra ID handles sign-in. Railway hosts the web app and the backend.

## Screenshots

All screenshots use demo/test data.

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
