# Fu Yu Motor — Senarai Harga & Kalkulator Ansuran

🌐 **Website:** https://mimiworld-cloud.github.io/fuyu-motor/

Internal web page for motorcycle prices, stock and instalment calculation.
Works on phone (mobile layout) and computer (desktop layout).

## How it works
- **Front end:** `index.html` in this repo (GitHub Pages)
- **Back end:** Google Apps Script Web app (reads/writes the Google Sheet)
- **Data:** Google Sheet — tabs `摩托` (motorcycles), `颜色` (colours, stock, photos), `设定` (rates, shop name, password, brands)

Data and the admin password live in the Google Sheet, **not** in this repo.

## Update the website (look / layout)
1. Click `index.html` → ✏️ Edit
2. Cmd+A → paste the new code
3. **Commit changes** → wait 1–2 minutes → refresh the website (Cmd+Shift+R)

## Update the back end (Code.gs)
1. Google Sheet → Extensions → Apps Script → replace `Code.gs` → Cmd+S
2. Deploy → Manage deployments → ✏️ → Version: **New version** → Deploy
   (Execute as: **Me**, Who has access: **Anyone**)

## Back end URL
Set in `index.html`:
`const API_URL = 'https://script.google.com/macros/s/…/exec';`
