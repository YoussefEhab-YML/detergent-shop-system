# Nadhafa | Detergent Shop Management System

A local-first, Arabic RTL point-of-sale and store operations application for a detergent retailer. It brings sales, purchasing, inventory, customers, returns, shifts and cash/card reconciliation into one responsive web interface.

> **Project status:** academic MVP / working prototype. It is suitable for demonstration and supervised evaluation, not yet for unsupervised production accounting or regulated invoicing.

## At a glance

- **Frontend:** React 19, Vite 6, JavaScript, CSS, Lucide icons
- **Backend:** Node.js HTTP API
- **Storage:** local JSON file (`server/data.json`, generated on first run)
- **Languages:** Arabic RTL interface; English project guide with Arabic handoff and technology documents
- **AI-enabled assistant:** local, read-only rule-based helper; it does not send store data to an external AI provider

## Screenshots

The following screenshots show the application in **Light Mode** using the included demonstration data. They provide a quick visual guide to the main work areas; no live store data is shown.

### Dashboard

![Dashboard showing daily sales, invoice activity, low-stock alerts and shortcuts in Light Mode](docs/screenshots/01-dashboard-light.png)

The dashboard summarizes today's activity, inventory alerts and common actions in one place.

### Point of sale

![Point of sale with a multi-item draft invoice in Light Mode](docs/screenshots/02-sales-light.png)

Search or browse products, add several items to the current invoice and choose the customer and payment method before completing a sale.

### Inventory and stocktake

![Inventory balances, reorder thresholds and stock valuation in Light Mode](docs/screenshots/03-inventory-light.png)

The inventory view shows on-hand quantities, storage locations, reorder levels, low-stock status and stock value.

### Shifts

![Current shift and previous shift history in Light Mode](docs/screenshots/04-shifts-light.png)

Review the current drawer balance, close a shift, and inspect prior shift summaries including cash, Visa, returns, expenses and vault transfers.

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

## Run the app on your computer

The project has two parts that must run together: the **Node.js API** (backend) and the **Vite development website** (frontend). You need Node.js 22 or newer, an internet connection for the first dependency download, and Windows, macOS or Linux. No database server or `.env` file is required for the default local setup.

### 1. Get the project files

**Option A — Git (recommended):** install Git, open PowerShell / Terminal in the folder where you want the project, and run:

```sh
git clone https://github.com/YoussefEhab-YML/detergent-shop-system.git
cd detergent-shop-system
```

**Option B — download without Git:** on the GitHub repository page choose **Code → Download ZIP**, extract the ZIP, then open a terminal in the extracted `detergent-shop-system` folder. In VS Code, open that folder and choose **Terminal → New Terminal**. Make sure the terminal is in the folder containing `package.json` before continuing.

### 2. Install pnpm and the project packages (once per computer)

Install [Node.js 22 LTS or newer](https://nodejs.org/) first. Then in the project folder run:

**Windows (PowerShell):**

```powershell
corepack enable
corepack prepare pnpm@11.25.0 --activate
pnpm --version
pnpm install --frozen-lockfile
```

**macOS / Linux:**

```sh
corepack enable
corepack prepare pnpm@11.25.0 --activate
pnpm --version
pnpm install --frozen-lockfile
```

`pnpm --version` should print `11.25.0`. The install command downloads libraries listed in `package.json` and creates `node_modules/`. If `corepack` is not recognized, install pnpm directly with `npm install --global pnpm@11.25.0`, then run `pnpm install --frozen-lockfile` again. Do not edit `pnpm-lock.yaml` just to start the app.

### 3. Start both parts

Keep **two terminal windows** open in the project folder. Start the backend first in Terminal 1:

```sh
pnpm server
```

Wait until it says it is listening on `127.0.0.1:4180`. Leave this terminal running. Open a second terminal in the same project folder (do not close the first one) and start the frontend:

```sh
pnpm dev
```

Open the local address printed by Vite, usually <http://127.0.0.1:5173/>. Sign in with one of the demo accounts below. Keep both terminals open while using the website. To stop each part, focus its terminal and press **Ctrl+C**.

> **Important:** the backend runs on port `4180`, and the website runs on `5173`. Opening `5173` without starting `pnpm server` may show the page but its login and data requests will fail.

### 4. Sign in and try the sample data

| User | Username | Password |
| --- | --- | --- |
| Store manager | `admin` | `admin123` |
| Cashier | `cashier` | `cashier123` |

These credentials and the sample data are for demonstrations only. Do not use them for real staff or expose this prototype to the internet.

### If it does not start

- **`pnpm` or `corepack` is not recognized:** install Node.js 22+, close and reopen the terminal, then retry the install commands above. If needed, use `npm install --global pnpm@11.25.0`.
- **Package install error:** check the internet connection and confirm the terminal is inside the folder containing `package.json`; run `pnpm install --frozen-lockfile` again.
- **Login or API error in the browser:** make sure Terminal 1 is still running `pnpm server`; inspect it for an error, then refresh the page.
- **Port is already in use:** stop another copy of this project with Ctrl+C in its terminals, then retry. Avoid changing ports unless you also update the proxy in `vite.config.js`.
- **You changed the code:** Vite refreshes the browser automatically for most frontend edits. Restart a terminal with Ctrl+C and rerun its start command if a server-side change is not picked up.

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

## Where to make changes

- **Pages, forms and user interactions:** `src/` (React components and app logic).
- **Colors, layout, dark mode and responsive design:** CSS files under `src/`.
- **Backend API, login, permissions and business rules:** `server/index.js`.
- **Development website address and API forwarding:** `vite.config.js`.
- **Names and versions of libraries and runnable commands:** `package.json`.
- **Exact dependency versions:** `pnpm-lock.yaml`; normally update it through pnpm, not by hand.
- **Local products, users, sales and other saved demo data:** `server/data.json`; generated on first run and excluded from Git. Do not commit real customer or store data.
- **Academic requirements and Arabic explanations:** `docs/`.
- **Automatic GitHub build check:** `.github/workflows/ci.yml`.

When adding a library, use `pnpm add package-name` for application dependencies or `pnpm add --save-dev package-name` for development-only tools. This updates `package.json` and `pnpm-lock.yaml` together.

## Project structure

```text
src/                         React application, pages, interactions and styles
server/index.js              Local API, authorization and business rules
server/data.json             Runtime data; generated locally and Git-ignored
docs/                        Requirements, Arabic team handoff and technology guide
.github/workflows/ci.yml     Build and backend syntax validation on GitHub
index.html                   Arabic RTL application shell
vite.config.js               Development server and API proxy
```

## Documentation

- [SAD analysis and implementation documentation (PDF)](docs/Requirements-and-Implementation.pdf)
- [Editable Word version of the documentation](docs/Requirements-and-Implementation.docx)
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

لتشغيله: نزّل المشروع من GitHub أو استنسخه بـGit، وافتح Terminal داخل المجلد الذي يحتوي على `package.json`. ثبّت Node.js 22 أو أحدث وpnpm 11.25.0، ثم نفّذ `pnpm install --frozen-lockfile` مرة واحدة. افتح نافذتين Terminal في مجلد المشروع: شغّل `pnpm server` في الأولى واتركها مفتوحة، ثم `pnpm dev` في الثانية. افتح <http://127.0.0.1:5173/> وسجّل الدخول بالحسابات التجريبية أعلاه. ستُنشأ بيانات التجربة داخل `server/data.json` عند أول تشغيل. راجع قسم **Where to make changes** لمعرفة وظيفة الملفات وأين تعدّل كل جزء.
