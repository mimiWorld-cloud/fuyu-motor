# Fu Yu Motor — Senarai Harga & Kalkulator Ansuran

Internal mobile web page for motorcycle prices, stock and instalment calculation.

- Front end: `index.html` (GitHub Pages)
- Back end / data: Google Sheet + Google Apps Script (Web app)

## Setup
1. Apps Script → Deploy → Manage deployments → copy the **Web app URL** (`https://script.google.com/macros/s/…/exec`).
   The deployment must use **Execute as: Me** and **Who has access: Anyone**.
2. Open `index.html`, find `const API_URL = '…'` and paste the Web app URL.
3. Repo → Settings → Pages → Source: *Deploy from a branch* → Branch: `main` / `(root)` → Save.
4. Open `https://<username>.github.io/<repo-name>/`.

Data (motorcycles, colours, stock, prices, rates, password) lives in the Google Sheet, not in this repo.
