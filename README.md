# Telegram VAPT Assessment — AI & PDF

An automated, non-invasive **n8n** workflow that performs preliminary web configuration and security reviews via a Telegram bot, uses **Google Gemini** to generate an evidence-based Markdown report, converts the output to PDF, and sends both a quick summary and the full PDF report back to Telegram.

---

## Features

- **Telegram Bot Trigger:** Accepts `/scan <url>` commands or raw HTTP/HTTPS URLs (including Markdown-formatted links) with unicode sanitization.
- **Strict Access & Scope Control:**
  - Restricts bot usage to an allowlisted Telegram chat ID (`6583088384`).
  - Restricts targets to an allowlisted set of authorized lab domains (`scanme.nmap.org`, `testphp.vulnweb.com`).
  - Blocks embedded URL credentials (`user:pass@host`) and non-default ports (only ports `80` and `443` allowed).
- **Non-Invasive Reconnaissance Checks:**
  - Homepage HTTP response & redirect-safe probing (`maxRedirects: 0`).
  - Security headers review: `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, and `Referrer-Policy`.
  - Cookie flag inspection (`Secure`, `HttpOnly`, `SameSite`).
  - Standard discovery checks for `/robots.txt` and `/sitemap.xml`.
  - HTTPS reachability probe and Google DNS-over-HTTPS (`A` record) resolution.
- **AI Report Generation:** Feeds the structured JSON findings into **Google Gemini** (`@n8n/n8n-nodes-langchain.lmChatGoogleGemini`) to draft a professional, evidence-based preliminary VAPT report with severity ratings (`Critical`, `High`, `Medium`, `Low`, `Info`).
- **Automated Delivery:**
  - Sends a concise text summary directly to Telegram.
  - Builds a styled HTML report, converts it to PDF via **APITemplate.io**, sends the PDF back to Telegram, and optionally writes it to `/files/VAPT_<domain>_<date>.pdf`.

---

## Workflow Architecture

```text
Telegram Trigger
      │
      ▼
URL Validation (allowlist chat ID & target domains)
      │
      ▼
Valid Target? ──(False)──► Send Validation Error (Telegram)
      │ (True)
      ▼
HTTP - Homepage
      │
      ▼
HTTP - robots.txt
      │
      ▼
HTTP - sitemap.xml
      │
      ▼
HTTP - HTTPS TLS Probe
      │
      ▼
DNS - Google DoH A Record
      │
      ▼
Build Assessment JSON
      ├──► Send Assessment Summary to Telegram
      └──► AI - Write Professional VAPT Report (Google Gemini)
                 │
                 ▼
           Build HTML Report
                 │
                 ▼
           Convert HTML to File (index.html)
                 │
                 ▼
           Create a pdf (APITemplate.io)
                 │
                 ▼
           Send PDF Report to Telegram
