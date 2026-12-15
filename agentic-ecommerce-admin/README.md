# Agentic E-Commerce Admin & Inventory Management System

A prompt-ready, agent-ready administration and inventory scaffold for a direct-to-consumer (D2C) brand. The planned system brings product and stock management, natural-language CRUD and dashboards, agent-friendly JSON endpoints, role-based access control (RBAC), and an MCP-connected inventory tool surface together. The current frontend includes a static sign-in screen and admin dashboard; authentication, live data, backend APIs, and MCP tools are not implemented.

## Project structure

```text
agentic-ecommerce-admin/
├── index.html                     # Landing page linking to Login and Admin pages
├── frontend/
│   ├── index.html                 # Static landing page
│   ├── login.html                 # Static sign-in screen
│   ├── dashboard.html             # Static admin dashboard
│   ├── styles.css                 # Admin and sign-in styles
│   └── app.js                     # Browser application placeholder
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

- **Base Admin:** static D2C admin dashboard with sample sales and inventory display.
- **Prompt CRUD and dashboards:** a natural-language-ready foundation for product operations and dashboard queries.
- **Agent JSON serving:** dedicated routes intended to return structured inventory and dashboard data to agents.
- **MCP Server:** an MCP-connected inventory tool surface for compatible clients.
- **RBAC:** middleware placeholder for role-based authorization of admin and inventory operations.

Prompt CRUD, live data, agent endpoints, MCP tools, and RBAC are planned capabilities and are not implemented. The landing-page links open static Login and Admin pages; the sign-in screen does not authenticate.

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

2. Open the root `index.html` in a browser, or serve the project folder with a static-file server.
3. Select **Login** or **Admin** on the landing page to open the corresponding static page. The sign-in screen does not authenticate.

The frontend demo is static. There is no package manifest or implemented backend server yet, so Node.js/Express APIs and persistent authentication are unavailable.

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