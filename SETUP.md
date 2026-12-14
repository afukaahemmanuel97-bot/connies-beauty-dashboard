# Connie's Beauty_Gh – Dashboard setup

## Files (keep them all in ONE folder)
index.html, style.css, script.js, config.js, submissions.js, dashboard.html, dashboard.css, dashboard.js, intro.js

- Applicants use **index.html**.
- The CEO opens **dashboard.html** (bookmark it) and enters the PIN.
- Change the PIN in **config.js** (`DASHBOARD_PIN`, default 1234).

## Two ways it can run

### A) Without setup – one device only
Applications are saved in the browser of the device where the form is filled, and the
dashboard shows them **only on that same device and browser**. Good for one reception
computer or tablet used by every applicant.

### B) With Google Sheets – every phone and computer (recommended, free)
Every submission from any device lands in one Google Sheet, shows on the dashboard,
and the CEO gets an email automatically.

1. Go to https://sheets.google.com and create a new blank sheet named "Connie's Admissions".
2. Menu **Extensions > Apps Script**.
3. Delete the sample code, paste in the full contents of **apps-script.gs**.
4. At the top of that code, set `PIN` to the same PIN as in config.js (and check `CEO_EMAIL`).
5. Click **Deploy > New deployment**, gear icon > **Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**
   Click **Deploy**, then **Authorize access** (Google will ask permission to use the sheet and send email).
6. Copy the **Web app URL** (ends with /exec).
7. Open **config.js** and paste it: `CLOUD_URL: "https://script.google.com/macros/s/.../exec"`
8. If you change apps-script.gs later: **Deploy > Manage deployments > edit > New version**.

## Hosting
Put the folder on a free host (Netlify Drop, GitHub Pages, Cloudflare Pages) so applicants can
open the link on their phones. Opening the files straight from a computer folder only works on that computer.

## Good to know
- The PIN stops casual visitors. With Google Sheets connected, the list is only sent to someone
  who enters the correct PIN. Without it (option A), the PIN is only a screen lock.
- The applicant photo is kept on the device where the form was filled, not in the Google Sheet.
  The dashboard shows it only on that device.
- A form is counted as submitted when the applicant presses **Submit application**, **Save as PDF**,
  or one of the Send buttons. Pressing again with the same form number updates the same record.
