# Make.com Automation Projects

A collection of practical no-code automation workflows built with **Make.com** and connected apps.

## Projects

### 1. Certificate Automation — Google Sheets to Slides PDF via Gmail

Automates certificate generation and email delivery using Google Workspace apps.

**Workflow overview**

1. **Google Sheets — Search Rows:** Finds rows to process in the source spreadsheet.
2. **Google Slides — Create a Presentation From a Template:** Creates a presentation from a certificate template using the row data.
3. **Google Drive — Download a File:** Retrieves the generated file for the next step.
4. **Gmail — Send an Email:** Emails the generated certificate/file to its recipient.
5. **Google Sheets — Update a Row:** Updates the source row after the email step.

**Schedule shown in Make.com:** Every 15 minutes.  
**Scenario status in the supplied screenshot:** Inactive.

> Note: Exact column names, mapping rules, template placeholders, PDF conversion settings, and the row status values are not visible in the screenshot. They should be documented after checking the scenario module settings or exporting its blueprint.

## Repository structure

```text
Make-Automation-Projects/
├── README.md
└── docs/
    └── certificate-automation.md
```

## Security

- Do not commit Make.com blueprint exports containing API keys, access tokens, webhook URLs, passwords, or private recipient data.
- Remove or replace sensitive values before sharing a blueprint.
- Use example data in screenshots and documentation.

## Tools

- Make.com
- Google Sheets
- Google Slides
- Google Drive
- Gmail

## About

This repository documents automation workflows, their purpose, connected services, and setup considerations. Each project can include a sanitized blueprint, workflow diagram, screenshots, and testing notes.
