# Odoo 19 Usage Guide: Apps and Tools

A practical guide to using Odoo 19 (online) and its built-in tools. It explains what each app does, how the apps connect, and the steps to run the main workflows. It is about Odoo itself, not about any company.

**ملحوظة:** ده دليل لاستعمال أودو 19 وأدواته (التطبيقات والـ tools اللي جواه) وازاي بيتربطوا ببعض. مفيش بيانات شركة هنا.

## 1. How Odoo is organised

- **Apps** are the modules you install from the Apps menu (Accounting, Inventory, Sales, and so on). Install only what you need.
- **Company:** one database can hold one or more companies. Settings, taxes and the chart of accounts belong to the company.
- **Contacts** are shared by every app. A customer, a vendor and an employee's partner record all live in Contacts.
- **Products** are shared too. A product's type (goods, service, combo) and its tracking decide how Inventory, Sales, Purchase and Manufacturing treat it.
- **Settings > Technical** (developer mode) exposes models, automated actions, scheduled actions and access rights. Turn on developer mode from Settings.
- **Analytic accounts** tag journal items with a cost center (branch, project, department) so you can see profit per tag.

## 2. The apps: what Odoo does in each and how to use it

### Accounting
**What Odoo does here:** Every sale, purchase, stock move, POS session and payslip lands here automatically, so books, assets and profit per cost center come from one place.

**How to use it:**
- Pick a **fiscal localization** package so you get a chart of accounts and taxes. Edit or add accounts under Configuration > Chart of Accounts.
- **Customer invoices:** Customers > Invoices > New. Add lines, taxes and a payment term, then Confirm. Register payment from the invoice.
- **Vendor bills:** Vendors > Bills. The same flow, in the other direction.
- **Journals:** one per cash box, bank, sales, purchases and miscellaneous entries. Create one per safe or bank account.
- **Bank reconciliation:** import or enter statement lines, then match them to invoices and bills.
- **Fixed assets:** create an asset model (account, method, duration), then put an asset account on a vendor bill line. The bill creates the asset and Odoo posts depreciation on schedule.
- **Reports:** Reporting > Balance Sheet, Profit and Loss, Trial Balance, General Ledger, Aged Receivable and Payable. Add an analytic filter for per-cost-center views.
- **Closing:** set a lock date so old periods cannot change.

### Inventory
**What Odoo does here:** Gives live stock per location, automatic replenishment between warehouses, and a loss entry for scrap, so quantities and stock value stay correct without manual journals.

**How to use it:**
- **Warehouses and locations:** each warehouse has a stock location tree. Add child locations for shelves, packaging or scrap.
- **Operation types:** receipts, deliveries, internal transfers. Each has a sequence and default locations.
- **Receipts:** usually created from a Purchase order. Validate to bring stock in.
- **Internal transfers:** move stock between locations or warehouses. Use **replenishment rules** (reordering rules) to create them automatically from a min and max.
- **Routes:** buy, manufacture, resupply from another warehouse, dropship.
- **Tracking:** by lots or serial numbers. Expiration dates come with lot tracking.
- **Scrap:** Inventory > Operations > Scrap for damaged or expired goods. It posts a stock loss.
- **Inventory adjustments:** count and apply to correct on-hand quantity.
- **Valuation:** automatic (real time) or periodic. It is set on the product category.
- **Landed costs:** add freight and duties to receipts so product cost includes them.

### Purchase
**What Odoo does here:** Turns buying into one tracked flow from quote to receipt to bill, with vendor prices and lead times remembered.

**How to use it:**
- Flow: Request for Quotation > Confirm > Receipt > Vendor Bill.
- **Vendor pricelists** on the product give price, minimum quantity and lead time per vendor.
- **Bill control:** bill on ordered or on received quantities.
- **Blanket orders** and **RFQ comparison** help when you buy repeatedly.

### Sales
**What Odoo does here:** Handles quotes, pricing, deliveries and invoices for wholesale and export, including foreign currency, with sales teams for reporting.

**How to use it:**
- Flow: Quotation > Confirm > Delivery > Invoice.
- **Pricelists** for price per customer group, currency or quantity.
- **Sales teams** and **salespeople** for targets and reporting.
- **Quotation templates** and e-signature for standard offers.
- **Invoicing policy** on the product: invoice on ordered or delivered quantities.
- **Multi-currency:** enable currencies, set rates, and invoices in foreign currency are converted automatically.

### Point of Sale (POS)
**What Odoo does here:** Runs the counters: fast selling with cash and card, per-shift sessions, automatic stock deduction and one closing entry per session instead of thousands of manual entries.

**How to use it:**
- **Configuration:** one POS config per shop. Choose payment methods (cash, card, customer account) and the journal behind each.
- **Sessions:** open a session, sell, close it. Closing posts the sales, the cash and the cash difference to accounting. Cash over/short goes to a configured account.
- **Extras and combos:** products can have attributes, or be kits whose components are deducted from stock.
- **Shifts:** open and close sessions per shift. Each session has its own cash count.
- **Stock:** each POS config uses an operation type, so sales deduct from that warehouse.
- **Reporting:** Reporting > Orders, and the session list for counts.

### Manufacturing (MRP)
**What Odoo does here:** Turns recipes (BoMs) into production orders that consume raw materials and packaging and produce finished goods, with the cost of each product calculated.

**How to use it:**
- **Bill of Materials (BoM):** the component list for a product, with quantities. A BoM can be a *manufacture* type or a *kit*.
- **Multi-level BoM:** a component can have its own BoM (semi-finished goods).
- **Work centers and routings:** define operations, time and capacity.
- **Manufacturing orders:** confirm, produce, mark done. Components are consumed and finished goods are received.
- **Work orders** track each operation on the shop floor.
- **Scrap** from an MO and **by-products** are supported.
- **Cost:** component cost plus work-center cost, shown on the product's cost analysis.

### CRM
**What Odoo does here:** Keeps leads and opportunities in one pipeline and turns a won deal into a quotation.

**How to use it:**
- Pipeline of **leads** and **opportunities** by stage. Drag cards across stages.
- Convert leads, set expected revenue and probability, schedule **activities**.
- Create a quotation straight from an opportunity.
- **Sales teams** and assignment rules route leads automatically.

### Employees, Attendances and Payroll
**What Odoo does here:** Keeps staff records, tracks hours, and computes payslips in batches that post to accounting.

**How to use it:**
- **Employees:** one record per person with job, department, manager, work schedule and private data.
- **Departments** build the org chart and the approval chain.
- **Attendances:** check in and check out by kiosk, badge or the app. Hours feed payroll and overtime.
- **Payroll:** contracts hold the wage and structure. Salary rules compute payslips. Generate payslips in batches per period, then post to accounting.

### Fleet
**What Odoo does here:** Tracks vehicles, drivers, services and running costs in one list.

**How to use it:**
Track vehicles, drivers, contracts, services, fuel and odometer logs. Costs are reported per vehicle.

### Quality
**What Odoo does here:** Adds pass or fail checks at receipts and production so bad goods are caught early.

**How to use it:**
Define quality control points on operation types (for example on receipts or manufacturing). Pass or fail checks block or flag the transfer.

### Barcode
**What Odoo does here:** Speeds up receiving, transfers and counting with scanning.

**How to use it:**
Scan products, lots and locations to run receipts, transfers and counts faster. Set barcodes on products and locations.

### Documents and Knowledge
**What Odoo does here:** Keeps files and written procedures in one searchable place.

**How to use it:**
- **Documents:** a shared file space with tags, folders and actions (for example "create a bill from this file").
- **Knowledge:** an internal wiki of articles with a page tree, templates and embedded views.

### Calendar and Contacts
**What Odoo does here:** One shared partner list and shared meetings across every app.

**How to use it:**
Calendar shares meetings with attendees and links to opportunities. Contacts holds partners, tags and addresses.

## 3. How the apps connect

| From | To | What flows |
|---|---|---|
| Sales | Inventory | Confirmed order creates a delivery |
| Sales | Accounting | Delivered or ordered quantities create the invoice |
| Purchase | Inventory | Confirmed order creates a receipt |
| Purchase | Accounting | Vendor bill, matched to the order |
| Inventory | Accounting | Automatic valuation entries and scrap loss |
| Manufacturing | Inventory | Consumes components, receives finished goods |
| POS | Inventory | Each sale deducts stock |
| POS | Accounting | Session closing posts sales, payments and cash difference |
| Payroll | Accounting | Payslip batches post salary entries |
| Attendances | Payroll | Worked hours and overtime |
| CRM | Sales | Opportunity becomes a quotation |

## 4. Useful tools across Odoo

- **Filters, group by and custom group by** on every list. Save them as **favorites**.
- **Pivot, graph and list views** on reports for quick analysis.
- **Import and export:** upload CSV or XLSX from the list's Actions menu. Use the template and the external ID column to update existing records.
- **Activities and the chatter** schedule to-dos and keep a log on every record.
- **Automated actions** (Settings > Technical) run on create, update or a time condition.
- **Scheduled actions (cron)** run jobs on a timer.
- **Studio** (paid) edits views and adds fields without code. Not required for any workflow above.
- **Access rights and groups:** give each user only the app roles they need. Use record rules for per-branch or per-company limits.
- **Reporting dashboards:** each app has a Reporting menu. Spreadsheet dashboards and the Dashboards app combine KPIs.
- **Email templates and aliases** for automatic mail and incoming-mail routing.
- **External API:** XML-RPC and JSON-RPC let scripts read and write any model. Use it for bulk loading, with an API key from your user preferences.

## 5. Typical setup order for a new database

1. Create the database and install **Accounting** with the right fiscal localization.
2. Set company data, currencies and taxes.
3. Install **Inventory, Purchase, Sales** and set warehouses and locations.
4. Create product categories, then products and vendor prices.
5. Add **Manufacturing** if you make things. Create BoMs and work centers.
6. Add **POS** if you sell at counters. Create journals for safes, then POS configs.
7. Create analytic accounts if you need profit per branch or project.
8. Add **Employees, Attendances, Payroll**.
9. Load opening balances, then test one full cycle per flow before real use.

## 6. Common mistakes to avoid

- Changing the valuation method after stock exists without checking the effect.
- Posting inventory by hand when automatic valuation is on. It double counts.
- Closing POS sessions late, which delays accounting.
- Giving users admin rights when a role would do.
- Deleting records instead of archiving them. Archive keeps history.
- Skipping a lock date, so old periods change after reports go out.

## 7. Where to learn more

Official documentation: https://www.odoo.com/documentation/19.0/
