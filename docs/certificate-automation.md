# Certificate Automation — Google Sheets to Slides PDF via Gmail

## Purpose

This scenario is designed to automate certificate creation and delivery. It reads spreadsheet rows, creates a presentation from a Google Slides template, retrieves the generated file from Google Drive, sends it through Gmail, and then updates the originating spreadsheet row.

## Scenario flow

```mermaid
flowchart LR
    A[Google Sheets\nSearch Rows] --> B[Google Slides\nCreate from Template]
    B --> C[Google Drive\nDownload a File]
    C --> D[Gmail\nSend an Email]
    D --> E[Google Sheets\nUpdate a Row]
```

## Module-by-module explanation

| Order | App and module | Role |
|---|---|---|
| 1 | Google Sheets — Search Rows | Searches the source sheet for rows matching the scenario's configured criteria. |
| 2 | Google Slides — Create a Presentation From a Template | Creates a new presentation using a pre-designed template and mapped data. |
| 3 | Google Drive — Download a File | Downloads the generated file so it can be attached or used in the email step. |
| 4 | Gmail — Send an Email | Sends an email, presumably with the generated certificate file attached. Confirm recipient mapping and attachment settings in Make.com. |
| 5 | Google Sheets — Update a Row | Updates the processed row. Confirm which columns and values are written by inspecting the module configuration. |

## Schedule and status

- **Configured schedule visible in screenshot:** Every 15 minutes.
- **Scenario status visible in screenshot:** Inactive.
- The screenshot shows successful operation indicators on the modules, but it does not establish the exact data values or prove that the current configuration is enabled for ongoing scheduled runs.

## Configuration checklist

Before enabling the scenario, verify the following inside Make.com:

- [ ] Correct Google Sheets file, sheet/tab, search conditions, and row range.
- [ ] Correct Google Slides template and placeholder-to-column mappings.
- [ ] Output file format and PDF conversion behavior.
- [ ] Google Drive file reference and download settings.
- [ ] Gmail recipient, subject, message body, and attachment mapping.
- [ ] Google Sheets row identifier and the exact status/timestamp fields updated.
- [ ] Duplicate prevention so the same row is not emailed repeatedly.
- [ ] Error handling for missing email addresses, failed file creation, and failed email delivery.

## Information still to document

The screenshot does not show the detailed module settings. Add these details after reviewing the scenario configuration or a sanitized blueprint:

- Spreadsheet column names and sample (non-personal) row.
- Search filter and criteria for selecting pending certificates.
- Slides template placeholders and their mapped fields.
- Exact PDF generation/download method.
- Email subject/body and recipient field mapping.
- Spreadsheet columns updated after successful delivery.
- Error-handling and retry behavior.

## Sharing and security

Never publish a raw blueprint until credentials, OAuth tokens, webhook URLs, private email addresses, and personal spreadsheet data have been removed. Prefer placeholder values such as `YOUR_SPREADSHEET_ID` and `RECIPIENT_EMAIL`.
