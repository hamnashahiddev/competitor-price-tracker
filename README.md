# 📊 Competitor Price Tracker Automation (Make.com)

![Make.com](https://img.shields.io/badge/Built%20With-Make.com-6D5DF6?style=for-the-badge)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-34A853?style=for-the-badge&logo=googlesheets)
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail)
![HTTP API](https://img.shields.io/badge/API-HTTP-blue?style=for-the-badge)

An automated competitor price monitoring system built using **Make.com**.

The workflow retrieves product data from an API, stores product prices in Google Sheets, compares current prices with previously recorded prices, and automatically sends email notifications whenever a competitor's product price increases, decreases, or remains unchanged.

---

# Features

- Fetches product data from an external API
- Parses JSON responses automatically
- Processes multiple products using an Iterator
- Stores product data in Google Sheets
- Compares current and previous prices
- Automatically detects:
  - Price Increase
  - Price Decrease
  - No Price Change
- Sends customized Gmail notifications
- Fully automated Make.com scenario
- No coding required

---

# Workflow Diagram

![Workflow Diagram](workflow-diagram.png)

---

# Make.com Scenario

![Scenario](scenario-diagram.png)

---

# Workflow Overview

```text
HTTP GET
      │
      ▼
Parse JSON
      │
      ▼
Iterator
      │
      ▼
Google Sheets
(Add Product)
      │
      ▼
Search Existing Product
      │
      ▼
Compare Prices
      │
      ▼
Router
 ┌────────────┬────────────┬────────────┐
 ▼            ▼            ▼
Price Drop  Price Rise  No Change
     │           │           │
     ▼           ▼           ▼
 Gmail      Gmail      Gmail
```

---

# Technologies Used

| Service | Purpose |
|----------|---------|
| Make.com | Workflow Automation |
| HTTP Module | Retrieve product data |
| Parse JSON | Extract API response |
| Iterator | Process each product |
| Google Sheets | Store historical prices |
| Router | Price comparison logic |
| Gmail | Email notifications |

---

# Repository Structure

```
competitor-price-tracker/
│
├── filters/
│   ├── no-change.png
│   ├── price-dropped.png
│   └── price-increased.png
│
├── screenshots/
│   ├── google-sheets.png
│   ├── http-module.png
│   └── parse-json.png
│
├── templates/
│   ├── no-change.txt
│   ├── price-dropped.txt
│   └── price-increased.txt
│
├── competitor-price-tracker.blueprint.json
├── workflow-diagram.png
├── scenario-diagram.png
├── README.md
├── LICENSE
└── .gitignore
```

---

# Project Screenshots

## HTTP Module

![HTTP](screenshots/http-module.png)

---

## Parse JSON

![Parse JSON](screenshots/parse-json.png)

---

## Google Sheets

![Google Sheets](screenshots/google-sheet.png)

---

## Filters

### Price Dropped

![Price Dropped](filters/price-dropped.png)

### Price Increased

![Price Increased](filters/price-increased.png)

### No Change

![No Change](filters/no-change.png)

---

# Email Templates

The workflow automatically sends three different email notifications.

- 📉 Price Dropped
- 📈 Price Increased
- ➖ No Price Change

Templates are available inside:

```
templates/
```

---

# Google Sheet

The workflow stores all monitored products in Google Sheets.

**View Sample Sheet**

https://docs.google.com/spreadsheets/d/1CxyTUzIjy8lWuTDERQ8g1Hd5zPMEOpG91I0f0JnrOFU/edit?gid=0#gid=0

---



# Import into Make.com

1. Download

```
competitor-price-tracker.blueprint.json
```

2. Open Make.com

3. Create a new Scenario

4. Import Blueprint

5. Connect your:

- HTTP Module
- Google Sheets
- Gmail

6. Run the scenario.

---

# Automation Flow

```
HTTP GET
      │
      ▼
Parse JSON
      │
      ▼
Iterator
      │
      ▼
Google Sheets
      │
      ▼
Search Product
      │
      ▼
Compare Prices
      │
      ▼
Router
 ├── Price Dropped
 │      │
 │      ▼
 │   Gmail
 │
 ├── Price Increased
 │      │
 │      ▼
 │   Gmail
 │
 └── No Change
        │
        ▼
      Gmail
```

---

# Future Improvements

- Slack notifications
- Microsoft Teams integration
- Discord alerts
- Telegram notifications
- AI-generated pricing insights
- Dashboard using Looker Studio
- Scheduled daily reports
- Historical price charts

---

# Author

**Hamna Shahid**

AI Automation Engineer

GitHub
https://github.com/hamnashahiddev

LinkedIn

https://www.linkedin.com/in/hamna-shahid-a3738a339 
---

# License

This project is licensed under the MIT License.

---

⭐ If you found this project useful, consider giving it a star.