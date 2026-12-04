# Nadhafa | Detergent Shop Management System

A local-first, Arabic RTL point-of-sale and store operations application for a detergent retailer. It brings sales, purchasing, inventory, customers, returns, shifts and cash/card reconciliation into one responsive web interface.

> **Project status:** academic MVP / working prototype. It is suitable for demonstration and supervised evaluation, not yet for unsupervised production accounting or regulated invoicing.

## At a glance

- **Frontend:** React 19, Vite 6, JavaScript, CSS, Lucide icons
- **Backend:** Node.js HTTP API
- **Storage:** local JSON file (`server/data.json`, generated on first run)
- **Languages:** Arabic RTL interface; English project guide with Arabic handoff and technology documents
- **AI-enabled assistant:** local, read-only rule-based helper; it does not send store data to an external AI provider

## Features

### Sales and customer service

- Product search by name, SKU or barcode
- Multi-item point-of-sale invoices and separate, discardable invoice tabs
- Cash or card/Visa payment; stock is checked and updated when a sale is completed
- Customer profiles, purchase totals and loyalty points
- Returns linked to the original sale, with quantity limits and stock restoration
- Receipt view/print and CSV exports

### Products and inventory

- Product catalogue with price, cost, barcode, unit, location and reorder threshold
- Stock movement history
- Physical stocktake with reason for the adjustment
- Damaged/expired stock write-off
- Low-stock alerts

### Purchasing and suppliers

- Multi-item purchase invoices with supplier, per-item quantity and unit cost
- Invoice total calculated before saving; all lines are validated before any stock is changed
- Inventory and weighted average product cost updated for each received line
- Supplier directory and purchase history

### Cash, Visa and shifts

- Shift close compares expected drawer cash with the amount counted by the cashier
- Cash can be transferred from the drawer to the cash vault; only the remainder carries into the next shift
- Card/Visa sales are kept out of drawer cash and recorded in a separate Visa balance at shift close
- Cash vault and Visa balances have separate movement histories
- Closed shifts are available in shift history and reports

### Administration and usability

- Per-user, granular permissions enforced by the API
- Login/logout, dashboard and operational reports
- Light and dark themes
- Responsive Arabic RTL layout with a scrollable navigation menu
- Local read-only assistant for selected questions about products, stock and today's sales

## Architecture

```mermaid
flowchart LR
  User[Browser / Arabic RTL UI] -->|HTTP + JSON| API[Node.js API]
  UI[React + Vite] -->|/api proxy in development| API
  API --> Auth[Login and permission checks]
  API --> Logic[Sales, purchases, inventory, shifts]
  Auth --> Data[(server/data.json)]
  Logic --> Data
```

The application is intended to run on one computer. The Node server binds to `127.0.0.1` by default. Vite proxies `/api` requests to port `4180` during development.

## Requirements

- Node.js 22 LTS or newer
- pnpm 11.25.0 (the exact package-manager version is recorded in `package.json`)
- Windows, macOS or Linux

### Windows setup

Open PowerShell in the project folder, then run:

```powershell
corepack enable
corepack prepare pnpm@11.25.0 --activate
pnpm install --frozen-lockfile
```

Start the backend in **Terminal 1**:

```powershell
pnpm server
```

Start the frontend in **Terminal 2**:

```powershell
pnpm dev
```

Open <http://127.0.0.1:5173/>. Keep both terminals running while using the app.

### macOS / Linux setup

```sh
corepack enable
corepack prepare pnpm@11.25.0 --activate
pnpm install --frozen-lockfile
```

Then run `pnpm server` in one terminal and `pnpm dev` in another. Open <http://127.0.0.1:5173/>.

### Demo accounts

| User | Username | Password |
| --- | --- | --- |
| Store manager | `admin` | `admin123` |
| Cashier | `cashier` | `cashier123` |

These are public demonstration credentials. Do not reuse them for real staff accounts or expose this prototype to the internet.

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Start the Vite development server on `127.0.0.1:5173` |
| `pnpm server` | Start the local API on `127.0.0.1:4180` |
| `pnpm build` | Create a production frontend build in `dist/` |
| `pnpm check:server` | Check backend JavaScript syntax |
| `pnpm check` | Run backend syntax check and frontend production build |
| `pnpm preview` | Preview the built frontend locally |

## Data and backups

On first backend start, sample products and demo users are written to `server/data.json`. That file is intentionally ignored by Git so local store data is not uploaded. Back it up regularly, and stop the server before copying it. **Never commit a real store database, customer details, credentials or backups.**

For a different API port, set `PORT` before `pnpm server` and update the `/api` target in `vite.config.js` to the same port.

## Project structure

```text
src/                         React application and styles
server/index.js              Local API, authorization and business rules
server/data.json             Runtime data; generated locally and Git-ignored
docs/                        Requirements, Arabic team handoff and technology guide
.github/workflows/ci.yml     Build and backend syntax validation on GitHub
index.html                   Arabic RTL application shell
vite.config.js                Development server and API proxy
```

## Documentation

- [Requirements and implementation specification](docs/Requirements-and-Implementation.docx)
- [Arabic team handoff and feature summary](docs/Team-Handoff-Arabic.md)
- [Arabic technology guide](docs/Technology-Guide-Arabic.md)

## AI-enabled scope

The in-app helper is a small, local, read-only assistant that answers a limited set of product, inventory and sales questions from the data already loaded in the application. It is not a generative AI integration and cannot change records. This distinction is intentional and should be preserved in demonstrations and academic documentation.

## Known limitations and security

This is an academic prototype. Before real store use, the team should review and implement, at minimum:

- Password hashing, secure session expiration/revocation, and stronger account lifecycle controls
- Production hosting, HTTPS, rate limiting, request validation and security review
- Database transactions and a supported database with tested backup/restore
- Tax, e-invoice and receipt requirements for the relevant jurisdiction
- Bank terminal integration and documented settlement/reconciliation rules for Visa
- Supplier payment tracking, purchase returns, configurable expense payment source and multi-branch stock
- Automated business-logic tests and real hardware/browser compatibility testing

The current JSON demo stores passwords as plain text and includes the demo credentials above. Use only fictional/sample data. The project has no license file yet; reuse and redistribution terms have not been specified.

## Development and contributions

1. Create a feature branch and keep changes focused.
2. Run `pnpm install --frozen-lockfile` and `pnpm check` before opening a pull request.
3. Include steps to reproduce and screenshots for user-interface changes.
4. Never include runtime databases, real personal data, secrets or local QA files.

## ملخص بالعربي

نَظافة نظام ويب عربي لإدارة محل منظفات. يشمل نقطة بيع وفواتير متعددة الأصناف، مخزون وجرد وهالك، مشتريات متعددة الأصناف، موردين وعملاء، مرتجعات، مصروفات، صلاحيات مخصصة، تقارير، إقفال ورديات، وخزنة نقدية ورصيد فيزا منفصلين. المساعد داخل الموقع محلي ومحدود للقراءة فقط. راجع ملفات `docs/` للتوثيق العربي الأكاديمي والتقني.

لتشغيله: ثبّت Node.js 22 أو أحدث وpnpm 11.25.0، ثم نفّذ `pnpm install --frozen-lockfile`. شغّل `pnpm server` في نافذة و`pnpm dev` في نافذة أخرى، وافتح <http://127.0.0.1:5173/>.
