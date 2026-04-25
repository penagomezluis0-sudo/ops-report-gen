# ops-report-gen

Automated weekly delivery report generator for software delivery teams.

## Overview

`ops-report-gen` pulls sprint and ticket data from Jira, formats key delivery KPIs, and exports a polished report in PDF or HTML format — ready to send to clients or stakeholders without manual formatting work.

What used to take 45 minutes every Friday now runs in under 30 seconds.

## Features

- 📥 Pulls data directly from Jira REST API or CSV export
- 📊 KPIs included: tickets resolved, SLA compliance %, average resolution time, open P1/P2 count
- 🖨 Export to PDF or HTML
- 🎨 Branded report template (logo, colors configurable)
- 📅 Supports weekly and monthly cadences

## Tech Stack

- **Language:** Python 3.10+
- **PDF generation:** WeasyPrint
- **Templating:** Jinja2
- **Data:** Jira REST API v3 or CSV

## Getting Started

```bash
git clone https://github.com/penagomezluis0-sudo/ops-report-gen.git
cd ops-report-gen
pip install -r requirements.txt
```

Configure your Jira connection in `config.yaml`:

```yaml
jira:
  base_url: https://yourcompany.atlassian.net
  email: your@email.com
  api_token: your_token_here
  project_key: EMS

report:
  cadence: weekly
  output_format: pdf
  client_name: Acme Corp
```

Run:

```bash
python generate.py
```

Output file will be saved to `/reports/`.

## Report Sections

1. Executive Summary
2. SLA Compliance Overview
3. Ticket Volume & Resolution Trends
4. Open Critical Issues
5. Team Performance Snapshot
6. Next Sprint Priorities

## Roadmap

- [ ] Auto email delivery via SMTP
- [ ] Multi-project aggregated report
- [ ] Google Slides export

## License

MIT
