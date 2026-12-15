# Agentic E-Commerce Admin & Inventory Management System

A prompt-ready, agent-ready administration and inventory scaffold for a direct-to-consumer (D2C) brand. The planned system brings product and stock management, natural-language CRUD and dashboards, agent-friendly JSON endpoints, role-based access control (RBAC), and an MCP-connected inventory tool surface together. This repository currently contains the project structure and documentation entry points only; application source files are empty placeholders.

## Project structure

```text
agentic-ecommerce-admin/
├── frontend/
│   ├── index.html                 # Admin UI entry point (placeholder)
│   ├── styles.css                 # Admin UI styles (placeholder)
│   └── app.js                     # Browser application (placeholder)
├── backend/
│   ├── server.js                  # Node.js / Express entry point (placeholder)
│   ├── routes/
│   │   ├── authRoutes.js          # Authentication routes (placeholder)
│   │   ├── crudRoutes.js          # Inventory CRUD routes (placeholder)
│   │   ├── dashboardRoutes.js     # Dashboard routes (placeholder)
│   │   └── agentRoutes.js         # Agent JSON routes (placeholder)
│   ├── controllers/
│   │   ├── authController.js      # Authentication controller (placeholder)
│   │   ├── inventoryController.js # Inventory controller (placeholder)
│   │   └── agentController.js     # Agent controller (placeholder)
│   ├── models/
│   │   └── productModel.js        # Product model (placeholder)
│   └── middleware/
│       └── rbacMiddleware.js      # Role checks (placeholder)
├── mcp-server/
│   ├── index.js                   # MCP server entry point (placeholder)
│   ├── tools/
│   │   └── inventoryTools.js      # Inventory MCP tools (placeholder)
│   └── mcp.json                   # MCP configuration placeholder
├── sample-data/
│   └── sample_inventory.csv       # Sample inventory placeholder
├── docs/
│   ├── architecture.png           # Architecture diagram placeholder
│   ├── auth-rbac.md               # Authentication and RBAC notes
│   └── setup-prompt.md            # Setup prompt notes
├── .env.example                   # Environment-variable placeholder
└── README.md
```

## Key features planned

- **Base Admin:** D2C catalog and inventory administration scaffold.
- **Prompt CRUD and dashboards:** a natural-language-ready foundation for product operations and dashboard queries.
- **Agent JSON serving:** dedicated routes intended to return structured inventory and dashboard data to agents.
- **MCP Server:** an MCP-connected inventory tool surface for compatible clients.
- **RBAC:** middleware placeholder for role-based authorization of admin and inventory operations.

These are planned capabilities, not implemented behavior in the current placeholder-only scaffold.

## Tech stack

- **Frontend:** plain HTML, CSS, and JavaScript.
- **Backend:** Node.js with Express (planned).
- **Agent integration:** JSON endpoints (planned).
- **Tool integration:** Model Context Protocol (MCP) server (planned).

## Setup and local installation

1. Clone or download this repository and open the project directory:

   ```sh
   cd agentic-ecommerce-admin
   ```

2. Ensure Node.js and npm are installed. When backend implementation and its package manifest are added, install the declared dependencies with `npm install`.
3. Copy `.env.example` to `.env` and fill in the required local values once the application defines them. Do not commit credentials.
4. Start the backend using the project's documented start command after the Express server is implemented.
5. Open `frontend/index.html` in a browser after the UI is implemented.

There is currently no package manifest, runtime implementation, or test suite, so the scaffold is not runnable yet.

## Test credentials

No test accounts are configured in this scaffold. Replace the placeholders below only when a local authentication implementation and seeded test users are added.

| Role | Username / email | Password |
|---|---|---|
| Admin | `<admin-email>` | `<admin-password>` |
| Inventory manager | `<manager-email>` | `<manager-password>` |
| Read-only user | `<viewer-email>` | `<viewer-password>` |

## Example text prompts

The following are example product requirements for a future prompt-enabled admin; they are not executable in the current scaffold.

- “Show products that have fewer than 10 units in stock.”
- “Add 25 units to the stock of SKU `SUMMER-TEE-BLK-M`.”
- “Summarize low-stock items by product category.”
- “Which products had the largest inventory change this week?”

## Example agent endpoint requests

These sample requests illustrate an intended API shape only. The routes are placeholders and will not respond until implemented. Replace the URL, token, and SKU with values from your local setup.

```sh
# Fetch a structured inventory snapshot
curl -H "Authorization: Bearer <ACCESS_TOKEN>" \
  http://localhost:3000/api/agent/inventory

# Request a low-stock summary
curl -G -H "Authorization: Bearer <ACCESS_TOKEN>" \
  --data-urlencode "query=low stock products" \
  http://localhost:3000/api/agent/dashboard

# Look up a product by SKU
curl -H "Authorization: Bearer <ACCESS_TOKEN>" \
  http://localhost:3000/api/agent/inventory/SUMMER-TEE-BLK-M
```

## Documentation

- [Architecture overview](docs/architecture.png)
- [Authentication and RBAC](docs/auth-rbac.md)
- [Setup prompt notes](docs/setup-prompt.md)
