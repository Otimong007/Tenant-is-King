# Unicorn Concepts Ltd — Property Management System

A lightweight, deployable property management web application built for **Unicorn Concepts Ltd** to manage a multi-site residential portfolio in Kampala, Uganda. It consolidates tenant rosters, rent collections, water billing, maintenance tracking, and reporting into a single dashboard—with zero frontend framework or build step required.

**Live Demo:** [https://effulgent-dieffenbachia-b14868.netlify.app/](https://effulgent-dieffenbachia-b14868.netlify.app/)

---

## Key Features

- **Portfolio Dashboard:** Real-time summary metrics across managed properties (total units, occupied units, occupancy percentage, vacant units, and active complaints).
- **Property & Unit Management:** Register new properties, add individual units, bulk-import units, and manage property details.
- **Tenant & Payment Tracking:** Maintain active and past tenant records, log monthly rent payments, and monitor collections by month.
- **Water Billing & Maintenance:** Track monthly water billing and log/resolve tenant maintenance complaints per property.
- **Reporting & Exports:**
  - Generate formatted PDF reports and statements in the browser using `jsPDF` and `jsPDF-AutoTable`.
  - Export payment records to **CSV** for offline accounting.
  - Full **JSON Backup & Restore** workflow for safe data portability.
- **Responsive UI & Print Support:** Mobile-friendly layout with dedicated print styles and built-in `<head>` error diagnostics (`#jsErr`) for catching early runtime issues.

---

## Tech Stack

- **Core:** Vanilla JavaScript (ES6+), HTML5, CSS3 (no framework, no bundler/build step)
- **Backend / Database & Auth:** [`@supabase/supabase-js`](https://github.com/supabase/supabase-js) (via CDN)
- **PDF Generation:** `jsPDF` + `jsPDF-AutoTable` (via CDN)
- **Hosting:** Netlify

---

## Project Structure

```text
.
├── index.html   # Page structure, CDN imports, #jsErr diagnostics, and links to CSS/JS
├── styles.css   # Layout, theme, transitions, mobile responsiveness, and print styles
└── app.js       # Application logic, Supabase queries, calculations, exports, and logo URI 

```

---

## Running Locally

Because the app uses plain HTML, CSS, and JavaScript with CDN dependencies, there is no `npm install` or build step required.

1. Clone or download this repository.
2. Serve the folder over HTTP (for example, using VS Code's **Live Server** extension, or Python):
   ```bash
   python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.
