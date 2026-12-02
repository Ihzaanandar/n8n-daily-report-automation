# n8n Daily Report Automation: Google Drive to Google Sheets, Telegram & Gmail

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![Google Drive](https://img.shields.io/badge/Google%20Drive-Trigger-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Logging-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](https://sheets.google.com/)
[![Telegram](https://img.shields.io/badge/Telegram-Instant%20Alerts-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://core.telegram.org/bots)
[![Gmail](https://img.shields.io/badge/Gmail-Auto%20Confirmation-D14836?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/)

A ready-to-import **n8n workflow template** for automated **daily report intake, Google Sheets logging, and multi-channel notifications**. Whenever a new report file is uploaded to a monitored Google Drive folder, this workflow automatically logs its metadata into Google Sheets and dispatches instant alerts via **Telegram** and **Gmail**.

> Ideal for operations teams, admins, project managers, and anyone building **automated document tracking**, **file intake pipelines**, or **no-code/low-code reporting workflows** with n8n.

---

## Why This Workflow?

Manual report collection often leads to missed submissions, repetitive copy-pasting into spreadsheets, and delayed follow-ups. This automation eliminates manual overhead:

- **Zero Manual Checking** — Monitors your target Google Drive folder every minute for newly created files.
- **Structured Audit Trail** — Automatically appends timestamps, file names, Drive links, and status into a centralized Google Sheet.
- **Multi-Channel Real-Time Alerts** — Notifies admins immediately on Telegram and sends a formal confirmation email via Gmail.
- **Plug-and-Play Template** — Sanitized JSON workflow ready to import into self-hosted n8n or n8n Cloud in under 5 minutes.

---

## Workflow Architecture

```mermaid
flowchart LR
    A["1. Google Drive Trigger<br/>Watch folder: LAPORAN_HARIAN<br/>Event: fileCreated (1 min poll)"] --> B["2. Google Sheets<br/>Append row to 'Log Laporan'<br/>Status: DITERIMA"]
    B --> C["3. Telegram Bot<br/>Send instant alert<br/>with file name & link"]
    C --> D["4. Gmail<br/>Send confirmation email<br/>to admin"]
```

---

## Key Features & Integrations

| Step | Node Type | Purpose |
| :--- | :--- | :--- |
| **1. Trigger** | `n8n-nodes-base.googleDriveTrigger` | Polls a specific Google Drive folder (`LAPORAN_HARIAN`) every minute for newly uploaded files. |
| **2. Logging** | `n8n-nodes-base.googleSheets` (v4.7) | Appends a new record with timestamp, file metadata, and status (`DITERIMA`) into the `Log Laporan` sheet. |
| **3. Chat Alert** | `n8n-nodes-base.telegram` (v1.2) | Sends a formatted Telegram notification containing the file name, receipt time, and direct Drive link. |
| **4. Email Alert** | `n8n-nodes-base.gmail` (v2.2) | Sends an automated confirmation email summarizing the received report to the designated admin address. |

---

## Google Sheets Schema

Create a Google Spreadsheet (e.g., `REKAP_LAPORAN_HARIAN`) with a tab named **`Log Laporan`** and the following header columns (matching the workflow's column mapping):

| Column Name | Description | Expression / Value |
| :--- | :--- | :--- |
| `No` | Unique timestamp-based entry ID | `{{ $now.toFormat('yyyyMMddHHmmss') }}` |
| `Nama File` | Uploaded file name | `{{ $json.name }}` |
| `Waktu Upload` | File creation timestamp | `{{ $json.createdTime \|\| $now.toISO() }}` |
| `Link File` | Direct Google Drive view URL | `{{ $json.webViewLink \|\| 'https://drive.google.com/file/d/' + $json.id + '/view' }}` |
| `File ID` | Unique Google Drive file ID | `{{ $json.id }}` |
| `Status` | Processing status | `DITERIMA` |

> *Tip: If you prefer English column headers (e.g., `File Name`, `Upload Time`), update the column names in both your Google Sheet and the **Append row in sheet** node.*

---

## Quick Start Guide

### Prerequisites
- An active **n8n** instance (Self-hosted Docker/npm or n8n Cloud)
- **Google Cloud OAuth2 credentials** with Google Drive, Google Sheets, and Gmail APIs enabled
- A **Telegram Bot Token** (created via [@BotFather](https://t.me/BotFather)) and your target **Chat ID**

### Setup Steps

1. **Clone or Download This Repository**
   ```bash
   git clone https://github.com/Ihzaanandar/n8n-daily-report-automation.git
   ```

2. **Import the Workflow into n8n**
   - Open your n8n editor and create a new workflow.
   - Click the top-right menu (**⋮**) → **Import from File**.
   - Select [`workflow/otomasi-penerimaan-laporan-harian.json`](workflow/otomasi-penerimaan-laporan-harian.json).

3. **Configure Credentials & Parameters**
   - **Google Drive Trigger**: Connect your Google Drive OAuth2 credential and select your target folder.
   - **Append row in sheet**: Connect your Google Sheets OAuth2 credential, select your spreadsheet, and choose the `Log Laporan` sheet.
   - **Send a text message**: Connect your Telegram Bot credential and replace `YOUR_TELEGRAM_CHAT_ID` with your actual Chat ID or Group ID.
   - **Send a message**: Connect your Gmail OAuth2 credential and change `admin@example.com` to the recipient email address.

4. **Test & Activate**
   - Click **Execute Workflow** and upload a sample file into your watched Google Drive folder.
   - Verify the row appears in Google Sheets and notifications arrive on Telegram and Gmail.
   - Toggle the workflow to **Active** for continuous background automation.

---

## Notification Previews

<details>
<summary>Click to preview sample Telegram & Gmail messages</summary>

### Telegram Notification
```text
🔔 LAPORAN BARU DITERIMA

Sistem berhasil mendeteksi laporan baru.

📄 Nama File: Daily_Report_2026-12-02.pdf
🕒 Waktu Penerimaan: 02/12/2026 13:00:00
🔗 Link Laporan: https://drive.google.com/file/d/.../view

Status: BERHASIL DICATAT
```

### Gmail Confirmation
- **Subject**: `Konfirmasi Penerimaan Laporan`
- **Body**: Automated summary containing the uploaded file name, timestamp, `BERHASIL DICATAT` status, and direct Google Drive link.

</details>

---

## Customization Ideas

Want to extend this workflow for your own use case?
- **File Type Filtering**: Add an `IF` node after the trigger to accept only `.pdf`, `.xlsx`, or `.docx` files.
- **Slack / Discord / WhatsApp**: Swap or duplicate the Telegram node to notify other team messaging platforms.
- **AI Summarization**: Connect an OpenAI/Gemini node to extract key metrics from uploaded PDFs before logging to Google Sheets.
- **Error Handling**: Attach an **Error Trigger** workflow to alert you if an API call fails.

---

## Repository Structure

```text
.
├── assets/
│   └── workflow-overview.png                    # n8n workflow canvas preview
├── workflow/
│   └── otomasi-penerimaan-laporan-harian.json   # Sanitized n8n workflow template
├── .gitignore
└── README.md
```

---

## Visual Preview

<p align="center">
  <img src="assets/workflow-overview.png" alt="n8n Daily Report Automation Workflow" width="100%" />
</p>

<p align="center">
  <em>End-to-end n8n workflow: Google Drive Trigger → Google Sheets Logging → Telegram Alert → Gmail Confirmation</em>
</p>

---

## License

This project is open-source and available for personal and portfolio use. Feel free to fork, customize, and adapt it to your automation needs.
