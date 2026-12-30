# Jewel Ledger

A simple, single-page jewellery shop manager. It handles daily gold and silver rates, stock, GST invoices, customers and repair or custom-order jobs, all in one `index.html` file with no server or build step.

## Features

- **Overview dashboard:** total stock value, recent invoices, sales for the last 7 days, stock value by category, and open repairs and orders.
- **Rates and shop settings:** set today's rate per gram for Gold 24K, 22K, 18K, Silver 925 and Platinum 950. Every price in the app updates automatically. You can also set your shop name (printed on invoices) and the GST percentage.
- **Stock:** add, edit, delete and search pieces by name, SKU, metal or category. Each piece records gross weight, net metal weight, making charge and quantity. Low and out-of-stock pieces are flagged.
- **Billing:** create invoices with a customer (or walk-in), payment mode (Cash, UPI, Card, Bank transfer), multiple pieces, a discount and GST. Invoices get numbers like `INV-1001`, can be viewed later and can be cancelled.
- **Customers:** phone, city, birthday, anniversary and notes (ring size, preferences). It shows each customer's purchase history and lists birthdays and anniversaries coming up in the next 30 days.
- **Repairs and orders:** a job board with the stages Received, In workshop, Ready and Delivered. Each job has a promised date and an advance amount.
- **CSV export:** download your stock and sales data.
- **Sample data:** load demo data to try the app.

## Price formula

```
Piece price = net weight (g) × rate per gram × (1 + making charge % / 100)
```

The default rates in the app are placeholders. Replace them with your own daily rates before real use.

## How to run

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

No installation is needed. The Google Fonts stylesheet (Cormorant Garamond and Hanken Grotesk) loads online, and the app falls back to default fonts if you are offline.

```bash
git clone https://github.com/nayanpaple-ops/jewellery-.git
cd jewellery-
# then open index.html in your browser
```

## Where your data is stored

Data is saved in your **browser's localStorage** (key `jewel-ledger-v1`). This means:

- Data stays on the device and browser you use. It is not shared between devices.
- Clearing browser data erases it, so use **Export stock (CSV)** and **Export sales (CSV)** on the Rates and shop page to keep backups.

The app can also use a shared database when it runs inside a host that provides one, in which case it supports read-only viewers. Opened as a normal file, it uses localStorage.

## Tech stack

- HTML, CSS and vanilla JavaScript, with no frameworks or dependencies
- Inline SVG for the sales chart
- Amounts shown in Indian rupees (INR) with Indian number formatting

## Project structure

```
jewellery-/
├── index.html   # the whole app: markup, styles and scripts
└── README.md
```

## Limitations and ideas for the future

- No login or user roles when run as a plain file
- No printing or PDF layout for invoices yet
- No old-gold exchange, hallmarking or HUID fields
- Possible next steps: backup and restore from a file, per-piece photos, a barcode or QR label for each SKU, and monthly sales reports

## Author

Nayan Paple
