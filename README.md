# MSME Financial Health Platform

A browser-based financial health dashboard for micro, small, and medium enterprises (MSMEs). It helps business owners track income and expenses, understand cash flow, monitor financial risks, and make better decisions from one place.

## Features

- Demo sign-in and sign-up flows
- Dashboard with money in, money out, net profit, receivables, burn rate, and borrowing health
- Income and expense tracker
- Edit and delete transaction records
- Monthly revenue, expense, profit, and cash-flow charts
- Risk alerts for cash balance, GST reminders, and overdue invoices
- AI-style finance assistant for cash-flow and expense guidance
- Financial Health Score with supporting factors
- Reports export to PDF through the browser print dialog
- Transaction export as CSV for Excel
- Savings goal and budget planner
- Light and dark theme support
- Responsive layout for desktop and mobile screens

## Run Locally

This is a static frontend application. No build step or backend is required.

1. Open a terminal in this project folder.
2. Start a local HTTP server:

   ```powershell
   python -m http.server 8000
   ```

3. Open [http://127.0.0.1:8000/index.html](http://127.0.0.1:8000/index.html) in a browser.

`index2.html` is also available as an alternate page version.

## Demo Login

- Email: `asha@coastalcrafts.in`
- Password: `demo123`

## Project Files

- `index.html` - main application page
- `script.js` - application state, authentication, charts, and interactions
- `style.css` - custom responsive styles


## Data and Authentication

The application stores transactions, settings, goals, plans, and demo account data in the browser's `localStorage`. Authentication is for demonstration only and is not connected to a secure backend or database. Do not use real passwords or sensitive financial data.

To clear the demo data, open the browser developer tools and run:

```javascript
localStorage.removeItem('msmeFinanceState');
location.reload();
```

## External Dependencies

The pages load Tailwind CSS and Chart.js from CDNs, so an internet connection is needed for the full styling and chart experience when running locally.

