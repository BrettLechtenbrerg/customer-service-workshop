# Customer Service That Never Closes

**Interactive Workshop Workbook** by [Total Success AI](https://TotalSuccessAI.com)

A responsive web app where workshop participants complete 5 hands-on activities to build their 24/7 AI-powered customer service system.

## Workshop Overview

| # | Activity | What Participants Build | Time |
|---|----------|------------------------|------|
| 1 | **Response Time Audit** | Audit response channels + calculate after-hours lead loss | 8-10 min |
| 2 | **The FAQ Goldmine** | List top 10 FAQs and flag which to automate first | 7-8 min |
| 3 | **Conversation Flow** | Design a 4-step chatbot conversation (Greet > Qualify > Respond > Convert) | 8-10 min |
| 4 | **Escalation Protocol** | Define when the bot should hand off to a human | 6-8 min |
| 5 | **Success Scorecard** | Set baseline KPIs, 30-day goals, and a 90-day vision | 6-8 min |

## Features

- **Fully responsive** — works on laptop, tablet, and phone
- **Auto-save** — progress saves to localStorage automatically
- **Progress tracking** — visual progress bar across all activities
- **PDF export** — download completed workbook as a PDF
- **Email results** — send responses via email to yourself or facilitator
- **No login required** — just open the link and go
- **Zero dependencies** — single HTML file, no build step needed

## Tech Stack

- HTML5 + Tailwind CSS (via CDN)
- Vanilla JavaScript
- html2pdf.js for PDF generation
- localStorage for persistence

## Deployment

This is a static site. The `public/` folder contains everything needed.

### Vercel (recommended)

```bash
vercel --prod
```

### Any Static Host

Just serve the `public/` directory. Works on Netlify, GitHub Pages, Cloudflare Pages, or any web server.

## Local Development

```bash
# Just open the file directly
open public/index.html

# Or use any local server
npx serve public
```

## Project Structure

```
.
├── public/
│   └── index.html      # The complete workshop app (single file)
├── assets/             # Marketing materials, screenshots
├── vercel.json         # Vercel deployment config
├── package.json        # Project metadata
├── LICENSE             # MIT License
└── README.md           # This file
```

## Event Details

- **Workshop:** Customer Service That Never Closes
- **Presented by:** Brett Lechtenberg & Manny Torres
- **Company:** Total Success AI
- **Website:** [TotalSuccessAI.com](https://TotalSuccessAI.com)
- **Phone:** 801-718-3851

## License

MIT License — see [LICENSE](LICENSE) for details.
