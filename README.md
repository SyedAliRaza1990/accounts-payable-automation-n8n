# AI-Powered Accounts Payable Automation using n8n

An end-to-end Accounts Payable automation workflow that reads multi-invoice PDF batches, extracts structured invoice data using AI, and logs everything into Google Sheets — with zero manual data entry.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-integration-0F9D58?style=for-the-badge&logo=googlesheets&logoColor=white)
![Google Drive](https://img.shields.io/badge/Google%20Drive-storage-FBBC05?style=for-the-badge&logo=googledrive&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-parsing-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PDF.co](https://img.shields.io/badge/PDF.co-API-D83B01?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)

![Status](https://img.shields.io/badge/status-active-success?style=flat-square)
![Maintenance](https://img.shields.io/badge/maintained-yes-brightgreen?style=flat-square)
![Automation](https://img.shields.io/badge/type-workflow%20automation-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

---

## Project Overview

Manually processing invoices — reading each PDF, keying in vendor details, amounts, and taxes — is slow and error-prone. This project automates the entire pipeline: from a single multi-page PDF containing dozens of invoices, to a clean, structured spreadsheet of extracted invoice data, without any manual entry.

## Extended Description

Accounts Payable teams in most organizations still rely heavily on manual invoice review — opening each PDF, reading vendor details, cross-checking amounts, and typing them into a ledger or accounting system. This process doesn't scale well when invoice volume grows, and it's a common source of data-entry errors, delayed payments, and missed due dates.

This project demonstrates how a no-code/low-code automation platform (n8n) combined with a generative AI model (Google Gemini) can fully automate that workflow. Instead of a human reading each invoice, the system:

- Accepts a single PDF file that may contain dozens or hundreds of individual invoices bundled together (a common real-world scenario for bulk vendor billing or scanned mail batches)
- Automatically breaks that file down into one PDF per invoice
- Feeds each invoice's text to an AI model with a structured prompt, asking it to identify and return key fields (vendor, invoice number, dates, amounts, tax, currency) as clean JSON
- Cleans and parses that AI response programmatically, removing any formatting inconsistencies
- Writes each invoice as a new row into a live Google Sheet, ready for the finance team to review, reconcile, or forward into an accounting system

The result is a pipeline that turns a completely unstructured, high-volume PDF batch into structured, spreadsheet-ready data — with no manual typing at any stage. The same architecture can be adapted to feed directly into accounting platforms like QuickBooks Online or Xero, add approval routing for high-value invoices, or flag duplicate submissions before they're logged.

This project was built as part of a broader portfolio exploring how automation and AI can be applied to real, everyday finance operations — not just as a technical exercise, but as a practical demonstration of how repetitive back-office work can be reduced from minutes per document to seconds.

## Business Problem

Finance and accounts payable teams routinely receive invoices in bulk (e.g. a single PDF containing 100+ invoices from different vendors). Manually opening, reading, and logging each one into a ledger or spreadsheet is time-consuming and prone to human error — especially for high-volume monthly billing cycles.

## Solution

This workflow automatically:
1. Downloads a multi-invoice PDF from Google Drive
2. Splits it into individual, single-invoice PDF files
3. Processes each invoice through a loop
4. Extracts text from each PDF
5. Uses Google Gemini AI to identify and extract key invoice fields
6. Parses the AI response into clean, structured JSON
7. Appends each invoice record into a Google Sheet

## Workflow Architecture

```
Manual Trigger
      ↓
Google Drive — Download multi-invoice PDF
      ↓
HTTP Request — Upload file to PDF.co
      ↓
HTTP Request — Split PDF into individual pages
      ↓
Split Out — Convert URL array into individual items
      ↓
Limit — Cap processing to N invoices (demo/testing control)
      ↓
Loop Over Items ⟲
      ↓
   HTTP Request — Download individual invoice PDF
      ↓
   Extract From File — Extract raw text from PDF
      ↓
   Google Gemini (Message a Model) — Extract structured invoice fields
      ↓
   Code (JavaScript) — Parse AI response into clean JSON
      ↓
   Google Sheets — Append row
      ↓
   (loop back to next invoice)
```

## Technologies Used

- **[n8n](https://n8n.io/)** — Workflow automation engine
- **[PDF.co API](https://pdf.co/)** — PDF upload and page-by-page splitting
- **Google Drive** — Source storage for incoming invoice batches
- **Google Gemini API** (`gemini-flash-latest`) — AI-based invoice field extraction
- **Google Sheets API** — Structured output storage
- **JavaScript (n8n Code node)** — Response parsing and cleanup




## Features

- Automatically splits large, multi-invoice PDF batches into individual invoices
- AI-powered extraction of vendor name, invoice number, invoice date, due date, currency, subtotal, tax, and total
- Structured JSON output, ready for downstream systems (accounting software, ERPs, dashboards)
- Loop-based processing with built-in retry handling for transient AI API errors
- Configurable processing limit for safe testing on free-tier API quotas
- Easily extendable to real accounting platforms (QuickBooks Online, Xero) in place of Google Sheets

## Sample Extracted Output

```json
{
  "vendor_name": "Mcintosh Medical Services Ltd",
  "invoice_number": "202305",
  "invoice_date": "16/10/2023",
  "due_date": "",
  "currency": "EUR",
  "subtotal": 4020,
  "tax": 924.6,
  "total": 4944.6,
  "payment_terms": "",
  "purchase_order": ""
}
```

## Future Improvements

- [ ] Duplicate invoice detection before appending to the sheet
- [ ] Manager approval step (email-based) for invoices above a set amount threshold
- [ ] Direct integration with QuickBooks Online / Xero instead of Google Sheets
- [ ] Automatic vendor matching against a master vendor list
- [ ] Slack/email notification summary after each batch run
- [ ] Support for scanned/image-based invoices via OCR fallback

## Related Projects

This is part of a broader Finance Automation portfolio, which also includes:
- Finance Approval Automation
- Gmail Invoice Processing
- Google Sheets Automation
- Bank Reconciliation Automation (in progress)

## Contact

**Syed Ali Raza**
Finance & Accounts Professional | MBA Finance | CMA USA Aspirant | 10+ Yrs | Finance Automation (AI & n8n) | US, UK & Pakistan Taxation | US GAAP & IFRS | FP&A | Financial Reporting | Business Analytics | Open to Remote Roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/syed-ali-raza1990/)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Alisherazi51215@Yahoo.Com)

## License

This project is licensed under the MIT License.
