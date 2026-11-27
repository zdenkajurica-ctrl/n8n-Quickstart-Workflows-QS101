# n8n-Quickstart-Workflows-QS101
A collection of production-ready workflow automations and AI agents built with **n8n**. This repository demonstrates end-to-end API integration, structured data transformation, scheduled ETL pipelines, conversational AI tool-calling, and automated error monitoring.

## Repository Structure

```text
├── README.md
├── images/
│   ├── generating-regional-sales-reports.png
│   ├── customer-service-agent.png
│   ├── monitor-report-errors.png
│   └── warehouse-order-sync.png
└── workflows/
    ├── generating-regional-sales-reports.json
    ├── customer-service-agent.json
    ├── monitor-report-errors.json
    └── warehouse-order-sync.json


# Workflows Overview
1. Generating Regional Sales Reports
File: workflows/generating-regional-sales-reports.json
Trigger: Manual Trigger
Key Nodes: HTTP Request, Data Table, Merge, Set, Sort, Filter, Summarize, Convert to File (CSV), Discord
What It Does:
  Fetches live order records via a REST API (GET) and merges them with an internal customers Data Table on customerID.
  Calculates orderTotal (orderPrice * quantity) and sorts all orders in descending order.
    Branch A (Regional Export): Filters orders for Europe, converts the dataset into a CSV binary file, and uploads it via a POST multipart endpoint.
    Branch B (Executive Summary): Aggregates total order counts and revenue grouped by region, exports a summary CSV, and posts formatted regional breakdowns to a Discord channel via webhook.

2. Customer Service AI Agent
File: workflows/customer-service-agent.json
Trigger: Chat Trigger (When chat message received)
Key Nodes: AI Agent, Google Gemini Chat Model, Window Buffer Memory, Data Table Tool, HTTP Request Tool
What It Does:
  Provides a conversational support interface powered by Google Gemini with sliding-window memory (Simple Memory) to retain multi-turn context.
  Equips the agent with two autonomous tools:
    GetCustomers: Queries the internal customers Data Table to look up customer profile records.
    GetOrderData: Calls an external REST API endpoint to retrieve order prices, quantities, product categories, assigned employees, and statuses.

3. Monitor Report Errors (Automated Alerting)
File: workflows/monitor-report-errors.json
Trigger: Error Trigger
Key Nodes: Error Trigger, Set, Discord
What It Does:
  Listens for execution failures across linked workflows (configured as the errorWorkflow for the reporting pipeline).
  Extracts runtime error metadata—including the failing workflow name, error message, last executed node, and direct execution URL.
  Formats a structured incident alert and dispatches it immediately to a Discord monitoring channel via webhook.

4. Warehouse Order Sync & Weekly Summary
File: workflows/warehouse-order-sync.json
Trigger: Schedule Trigger (Every Monday at 9:00 AM) & Manual Trigger
Key Nodes: Schedule Trigger, HTTP Request, If, Set, Data Table (Upsert), Code (JavaScript), Discord
What It Does:
  Polls a warehouse REST API on a weekly schedule to retrieve current order statuses.
  Routes orders conditionally based on orderStatus:
    processingOrders: Maps orderID and employeeName and performs an upsert into the processingOrders Data Table to keep active fulfillment records synchronized without duplicates.
    Booked Orders: Executes a custom JavaScript Code node to compute total order volume and sum revenue, then sends a formatted weekly summary to Discord.

# How to Import & Run
Import JSON: In your n8n instance (Cloud or self-hosted), create a new workflow, click the top-right menu (...), and select Import from File to load any .json file from the /workflows directory.
Configure Credentials: Open any highlighted nodes and attach your own credentials:
HTTP Header Auth: Used for authenticating REST API requests.
Discord Webhook: Used for posting notifications and error alerts.
Google Gemini (PaLM) API: Used for the Customer Service AI Agent's language model.
Replace Placeholders: Search for YOUR_ASSESSMENT_ID in the HTTP headers or message templates and replace it with your own identifier if testing against the course sandbox endpoints.
Create Data Tables: Ensure local n8n Data Tables named customers and processingOrders exist if running the reporting, agent, or warehouse sync workflows end-to-end.
