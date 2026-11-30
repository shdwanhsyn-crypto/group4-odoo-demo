# How Odoo 19 Ran a Sweets & Halawa Manufacturer

A fictional company, built in Odoo 19 (online) for study and discussion, and a tour of every Odoo tool we used and what it did for the business. Everything here is fictional. No real company data, no credentials.

**ملحوظة:** دي شركة تجريبية لصناعة الحلويات والحلاوة والطحينة، اشتغلت بالكامل على أودو 19. الملف ده بيشرح كل أداة في أودو استخدمناها وإزاي ساعدت الشركة. كل الأسماء والأرقام وهمية.

## The company in one minute

A maker of Eastern, Western and Italian sweets and halawa/tahini, selling through its own branches and exporting halawa.

| Part | Count |
|---|---|
| Factories | 3 |
| Central warehouses | 4 |
| Retail branches (each with its own POS) | 11 |
| Head office | 1 |
| Period simulated | Jan 1 to Nov 26, 2026 |

Branches: Nasr City, Maadi, Haram, Heliopolis, Zamalek, Smouha, Sidi Gaber, Tanta, Mansoura, Zagazig, Assiut.

The challenge: 11 shops selling all day, 3 factories turning raw materials into products, 4 warehouses moving stock, hundreds of fixed assets, staff in every site, and one set of books that must add up. Doing that with separate spreadsheets means re-typing the same numbers many times. Odoo's answer is one database where each app feeds the others.

Only free Odoo apps were used: Accounting, Inventory, Manufacturing, Purchase, Sales, Point of Sale, CRM, Employees, Payroll, Attendances, Fleet, Quality, Barcode, Documents, Contacts, Calendar, Knowledge.

## How the apps fed each other

| Event | Where it starts | What Odoo does automatically |
|---|---|---|
| Customer buys at a branch | Point of Sale | Deducts stock, books the sale and VAT, tags it to the branch |
| Raw materials arrive | Purchase, Inventory | Receipt raises stock, vendor bill hits Accounting |
| Factory makes a product | Manufacturing | Consumes ingredients and packaging, adds finished goods |
| Equipment is bought | Purchase, Accounting | The vendor bill creates the asset and monthly depreciation |
| Month ends | Payroll, Accounting | Payslips and depreciation post to the books |

## Accounting: one set of books, profit per branch

**What Odoo did.** Every other app posts here, so the books were never typed twice. Analytic accounts (one per branch B01 to B11, head office, warehouses C01 to C04, factories F01 to F03) tag each line with where it happened.

**The result.** One report gave the whole company, and the same report split by branch. Over Jan 1 to Nov 26, 2026:

| Item | EGP |
|---|---|
| Income (all channels) | about 50.5 million |
| Expenses | about 34.8 million (of which depreciation 14.8 million) |
| Profit | about 15.7 million |
| Bank balance | about 36.8 million |

Each branch earned about 2.8 million revenue (before tax) and 1.3 to 1.4 million profit (45 to 49% margin), so management could compare branches on one screen instead of collecting 11 reports.

![Branch profit](images/1-branch-profit.png)

**Fixed assets.** Every asset was entered through a vendor bill, which created the asset automatically. 453 assets depreciate monthly (about 1.37 million EGP per month) without anyone posting a depreciation entry by hand. Asset classes follow their lives: buildings 30 years, decor 10, shelves and displays 8, AC 7, refrigeration 5.

![Assets list](images/2-assets-list.png)

## Point of Sale: eleven counters, one ledger

**What Odoo did.** Each branch has its own POS with cash (tied to the branch safe) and card payments, morning and night shifts, and one cash customer per branch.

**The result.** About 145,000 orders and 3,630 closed sessions flowed in with an average order of about 216 EGP including 14% VAT. A closed session creates one accounting entry instead of hundreds, and stock leaves the branch as it sells. Cash differences per session stayed within 100 EGP, so a cashier's shortage shows up the same day.

**Extras as products.** Honey (regular or extra), nuts and cream are kit products with a bill of materials, so a cashier taps them like any item and Odoo deducts the real honey, almonds or cream from branch stock. Each branch also has a reheating oven and a hot display cabinet in its asset list.

## Inventory: stock that stays true across 18 sites

**What Odoo did.** Each branch has a warehouse with a display-shelves location, plus 4 central warehouses and 3 factory warehouses. Branches are replenished from the regional warehouses, with transfer documents between them.

**The result.** Live quantities per location, a scrap flow that books damaged or expired sweets to a stock-loss account (so losses are visible, not hidden), and closing inventory of about 16 million EGP at Nov 30 (raw 5.9, packaging 1.7, work in progress 0.4, finished goods 8.2).

## Manufacturing: recipes that cost themselves

**What Odoo did.** Bills of materials turn raw materials and packaging into semi-finished items (fillings, syrups, doughs) and finished goods (halawa and tahini, Italian, Eastern and Western sweets). Work centers per factory and work orders track the steps.

**The result.** Production orders consume ingredients and packaging automatically and give each product a computed cost. Landed costs on imported raw materials are added to that cost, so margins reflect what the product really cost.

## Purchase: from vendor quote to bill

**What Odoo did.** Raw materials, packaging and equipment are bought from fictional suppliers in one flow: order, receipt, bill.

**The result.** Receipts raise stock and bills reach Accounting from the same document, so purchasing, the warehouse and finance see one version of every order. Equipment purchases feed the asset register directly.

## Sales and CRM: four teams, clear roles

**What Odoo did.** Four sales teams split the work: Foreign trade and contracts (import and export), Wholesale, Branches (POS only), and Invoicing and collection. CRM keeps leads for outside sales in one pipeline.

**The result.** Export invoices go out in SAR, EUR and USD from the same system, wholesale and export invoices come from head office, and branch sales come only from POS. Each team's numbers are reported separately.

![Sales teams](images/3-sales-teams.png)

الفرق الأربعة: التجارة الخارجية والعقود، الجملة، الفروع (نقاط البيع فقط)، الفواتير والتحصيل.

## Employees, Attendances and Payroll

**What Odoo did.** Staff records, attendance and payroll sit in one place, with managers per department, branch and region.

**The result.** About 250 payslips were computed in batches and posted to Accounting, so salary cost lands on the right branch or factory without re-keying.

## Fleet

**What Odoo did.** 15 vehicles, including 6 refrigerated trucks, are tracked with drivers and costs, and linked to their assets.

**The result.** Delivery vehicles that move stock between warehouses and branches are costed like any other asset instead of living in a separate list.

## Quality, Barcode, Documents, Knowledge, Calendar and Contacts

- **Quality:** pass or fail checks at receipts and production, so bad batches are caught before they reach a shelf.
- **Barcode:** fast receiving and transfers by scan instead of typing.
- **Documents and Knowledge:** contracts, invoices and procedures stored next to the records they belong to.
- **Calendar and Contacts:** one contact list shared by customers, suppliers and staff, and shared meetings.

## What the demo teaches

1. Enter data once, at the place it happens. The rest follows.
2. Analytic accounts turn one ledger into a profit report per branch or factory.
3. POS sessions, asset depreciation and payroll are bulk work that Odoo does by itself.
4. Keep apps you do not need uninstalled. Rental, Planning, Surveys, Repairs and Approvals were removed to keep the system simple.

## Assumptions and caveats

- **Cost of sales at branches is 25% of sales.** It is a modelling choice, not a measurement. Stock is valued periodically, so POS sales do not book cost of goods by themselves. One monthly entry per branch (25% of its sales) was added, and the same amount was taken out of head-office raw purchases so costs are not counted twice.
- Opening inventory is zero because the company starts on Jan 1 with only capital (a 60 million EGP capital increase on Jan 2 funds the assets).
- Stock was topped up by inventory adjustments, not by factory transfers, so there is no transfer trail for what branches sold.
- Card payments from POS sit as pending bank receipts. No bank settlement entry was booked.
- Branch profit figures were computed from the journal data by analytic account. The image is a table of those figures, not an Odoo screen.
- The "how Odoo helped" wording describes what each tool does with this data. It is not a measured before-and-after study.

## Official documentation

https://www.odoo.com/documentation/19.0/
