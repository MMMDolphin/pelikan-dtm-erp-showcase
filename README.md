# Pelikan DTM ERP and online store (warehouse, checkout, documents and a web shop on one database)
Система за склад, каса, документи и онлайн магазин за дистрибутор на офис техника от Габрово.

Pelikan DTM is an office equipment distributor from Gabrovo, Bulgaria, selling CITIZEN, SHARP, HP and REBELL calculators, thermal printers, blood pressure monitors and banknote detectors wholesale, in a shop and in a bookshop. We built one custom system that runs the whole journey of the goods: supplier delivery, two warehouse locations, a browser checkout that prints on a fiscal device, invoices, stocktakes and, since October 2026, the online store pelikan-dtm.com, which sells from the same stock.

**Live:** https://pelikan-dtm.com · **Case study (ERP):** https://saitami.bg/en/pelikan-dtm-erp-warehouse-pos · **Case study (store):** https://saitami.bg/en/pelikan-dtm-office-equipment-online-store

![Checkout in the browser with barcode search and live stock per line](screenshots/erp-checkout.webp)

## What it does for the client

Before the system, the warehouse, the bookshop, invoices and the online store lived in separate spreadsheets and programs. The same product showed different stock in three places, website orders were copied by hand, and the annual stocktake of 2 500 items took days and could not be verified.

Now every stock movement goes through a document and stays in the log. A delivery starts as a supplier order, is received line by line at the real purchase price and updates the warehouse by itself. The checkout sells with a barcode scanner and prints the receipt straight on the Datecs fiscal device from the browser, with no software in between.

The web shop has no separate admin panel: the office decides in the ERP which items go online, with what name, photos, description and category, and runs promotions, banners and pages from there. Website orders land in the ERP with the Speedy delivery address, and the waybill, label and courier take one click. Business customers register on the site, the office approves them, and they see their own wholesale prices and category discounts.

The system is the foundation of project BG16RFPR001-1.012-1066-C01 under the Competitiveness and Innovation in Enterprises Programme 2021-2027, co-financed by the European Union through the European Regional Development Fund.

## Key features

- Browser checkout with a barcode scanner, personal PIN login and auto-lock; receipts print on a Datecs DP-150 over Web Serial, with X and Z reports
- Two locations (main warehouse and bookshop), 2 818 items with four prices and VAT by category
- Supplier orders and line-by-line receiving that stock the warehouse automatically
- Invoices, pro forma invoices, credit notes and stock receipts in PDF, with gap-free numbering and an email prompt after issuing
- Payment in cash, by card, bank transfer, voucher or a combination
- Stocktakes of 2 500 products saved as drafts; a counted zero is never confused with an uncounted item
- The online store managed from the ERP: products, categories, banners, pages and dated promotions
- Website orders with a Speedy waybill, label and courier pickup in one click; Speedy prices delivery live at checkout
- Business accounts with wholesale prices and category discounts, invoice details (UIC, VAT number, MOL) checked at order time
- Six roles, an audit log with the data before and after every change, and 170 automated checks before every release

## Architecture

```mermaid
flowchart LR
  staff["Office and shop staff"] --> erp["ERP web app - Next.js"]
  erp -->|"Web Serial"| fiscal["Datecs fiscal device"]
  erp --> db[("PostgreSQL")]
  erp --> pdf["PDF documents and email"]
  erp --> excel["Excel import and export"]
  buyers["Shoppers and business customers"] --> cdn["Cloudflare and Caddy"]
  cdn --> shop["Online store - Next.js"]
  shop -->|"read-only catalogue"| db
  shop -->|"orders and registrations"| erp
  shop --> speedy["Speedy API"]
  erp --> speedy
  shop --> seo["schema.org, llms.txt, IndexNow"]
```

The store reads the catalogue, prices and stock straight from the ERP database with read-only access, and writes orders and registrations back through the ERP, so there is no synchronisation to fall behind.

## Stack

- **Apps:** Next.js 16, React 19, TypeScript, Tailwind CSS, React PDF
- **Data:** PostgreSQL 17, Drizzle ORM, Excel import and export
- **Integrations:** Web Serial (Datecs fiscal device), Speedy API
- **Web and search:** Caddy, Cloudflare, schema.org structured data, llms.txt, IndexNow

## Screenshots

![Fiscal device settings](screenshots/erp-fiscal-device.webp)
The fiscal device page: model, port and speed, test receipt, X and Z reports, cash in and out.

![Products and stock](screenshots/erp-stock.webp)
Stock by location, critical items and one-click transfers between the warehouse and the bookshop.

![A product in the Website section of the ERP](screenshots/erp-website-product.webp)
The "Website" section: show the item online, set its web price and promotion, and preview the product card before saving.

![Online store home page](screenshots/shop-home.webp)
The pelikan-dtm.com home page with brand banners, Speedy delivery and promotions with a countdown.

![Calculators category in the online store](screenshots/shop-category.webp)
A category page with filters by manufacturer and type, prices from the warehouse and a "Buy" button on every card.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
