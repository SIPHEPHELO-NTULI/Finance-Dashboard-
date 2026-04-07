# Zorvyn Fintech Dashboard
### Finance Dashboard UI — Frontend Assignment

---

## Overview

A clean, interactive finance dashboard built with plain HTML, CSS, and JavaScript.
The goal was to design a frontend interface that allows users to track and understand
their financial activity — without any backend or framework dependency.

---

## Project Structure

```
project/
├── index.html              Main dashboard page
├── style.css               All styles and responsive layout
├── chart.umd.min.js        Chart.js library (local, no internet needed)
├── chart.umd.min.js.map    Chart.js source map
├── photo.JPEG              Profile photo
└── README.txt              This file
```

---

## How to Run

1. Make sure all files are in the same folder
2. Open index.html using one of the following:
   - VS Code with the Live Server extension (recommended)
   - Firefox browser by double-clicking index.html
   - Chrome via Live Server (Chrome blocks local JS files when opened directly)

No installations, no dependencies, no internet required.

---

## Features Implemented

### 1. Dashboard Overview
- Three summary cards: Total Balance, Income, and Expenses
- Each card shows the current value and a monthly trend indicator

### 2. Yearly Financial Overview (Time-based Chart)
- Line chart built with Chart.js showing Balance vs Expenses across 12 months
- Two datasets with fill, smooth curves, and hover tooltips

### 3. Spending Breakdown (Categorical Chart)
- Doughnut chart showing spending split by category
- Categories: Groceries, Transport, Housing, Other
- Custom legend below the chart

### 4. Insights Section
- Four insight cards highlighting:
  - Highest spending category
  - Monthly income comparison
  - Savings rate percentage
  - General financial observation

### 5. Transactions Section
- Table displaying recent transactions with date, description, status, and amount
- Filter buttons: All / Income / Expenses — filters rows dynamically using JS
- Admin role can add new transactions via a form that appends rows to the table

### 6. Account Summary
- Four accounts displayed: Main Account, Savings, Investments, Credit
- Each shows account type and current balance

### 7. Role-Based UI (RBAC simulation)
- Dropdown in the top right to switch between Admin and Viewer roles
- Admin: can see and use the Add Transaction button and form
- Viewer: Add Transaction button and form are hidden
- Role label in sidebar updates and changes colour to reflect current role

---

## My Approach

I chose plain HTML, CSS, and JavaScript without a framework to demonstrate
a solid understanding of core frontend fundamentals. State is managed using
simple JS variables and DOM manipulation — the role switcher, transaction
filter, and add transaction form all update the UI without any page reloads.

Chart.js was used locally (downloaded) to avoid any internet dependency.
The layout uses CSS Grid and Flexbox throughout, with CSS custom properties
(variables) making the dark theme easy to maintain and extend.

The design follows a dark navy theme with clear visual hierarchy — summary
cards at the top, insights below, then charts and data panels, with
transactions at the bottom for a natural top-to-bottom reading flow.

---

## Technologies Used

- HTML5 (semantic elements: aside, main, section, table)
- CSS3 (Grid, Flexbox, Custom Properties, transitions, media queries)
- Vanilla JavaScript (DOM manipulation, event handling, dynamic rendering)
- Chart.js v4 (local) — line chart and doughnut chart
- Google Fonts: Syne (headings) + DM Sans (body)

---

## Responsive Design

- Layout switches from sidebar + content to stacked column on screens under 900px
- Summary cards and insights grid collapse to single column on small screens
- Sidebar becomes a horizontal top bar on mobile

---

## Optional Enhancements Included

- Animations: card hover lift effect and smooth transitions throughout
- Role-based UI: Admin vs Viewer mode with dynamic show/hide behaviour
- Add Transaction: Admin can add new rows to the transactions table live

---

## Author

Siphephelo Ntuli
April 2026
