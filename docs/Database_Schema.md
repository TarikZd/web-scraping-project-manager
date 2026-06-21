# 🗄️ Database Schema: Web Scraping Project Manager
---
## Primary Database: Crawlers & Tasks
| Property Name | Type | Purpose |
| --- | --- | --- |
| **Target Website** | `Title` | Target URL/source name. |
| **Frequency** | `Select` | `Hourly`, `Daily`, `Weekly`, `On-Demand`. |
| **Platform** | `Select` | `Apify`, `Playwright`, `Puppeteer`, `Scrapy`. |
| **Status** | `Select` | `🟢 Active`, `🟡 Maintenance Required`, `🔴 Broken`, `📦 Archived`. |
| **Client** | `Text` | Client name. |
