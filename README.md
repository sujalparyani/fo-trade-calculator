# F&O Trade Calculator

A simple, mobile-friendly F&O trade profit and loss calculator built as an independent personal project by **Sujal**.

**Use it here:** https://sujalparyani.github.io/fo-trade-calculator/

## Features

- Instant net profit/loss calculation
- Editable total charges (defaults to ₹60)
- Buy value, sell value and gross P&L breakdown
- Break-even sell price and net return percentage
- Mobile-friendly layout with the net P&L kept visible while entering values
- Share button for sending the calculator link
- Installable on Android from Chrome and cached for offline use after first load

## Calculation

`Net P&L = (Sell Price × Quantity) − (Buy Price × Quantity) − Total Charges`

The calculator is designed for a **buy-first, sell-later** trade. The default ₹60 charge is an estimate that users can edit; it is not a guaranteed broker fee.

## Use

1. Open the live link above in a browser.
2. Enter buy price, sell price, quantity and total estimated charges.
3. Read the net P&L at the top of the page.
4. On Android, open the site in Chrome and choose **Install app** or **Add to Home screen**, when available.

## Disclaimer

This is an independent educational and estimation tool. It is not affiliated with Groww, NSE or BSE and does not provide investment advice, trading recommendations or brokerage services. Actual charges vary by broker, product, exchange, executed orders and applicable taxes. Verify all amounts against your broker's contract note. F&O trading involves substantial risk.

## Technology

Built with HTML, CSS and JavaScript as a Progressive Web App (PWA), using a web app manifest and service worker for installation and offline caching.
