# AI-Powered Sales Reporting Automation

An automated sales reporting workflow built using **n8n**, **JavaScript**, and **Google's Gemini AI**. The system processes incoming sales CSV files, calculates business KPIs, generates AI-assisted business insights, and delivers a formatted HTML performance report through email.

## Overview

Preparing sales performance reports manually involves importing data, calculating KPIs, identifying performance patterns, writing business insights, and formatting reports.

This project automates that process through an end-to-end workflow, reducing repetitive reporting work and turning raw sales data into a structured business report.

## Workflow Architecture

1. **Email Trigger:** Monitors Gmail for incoming emails containing sales CSV attachments.
2. **Data Extraction:** Extracts the CSV attachment for processing.
3. **KPI Calculation:** Uses JavaScript to calculate key performance indicators and aggregate performance across categories, seasons, products, states, and customer segments.
4. **AI Analysis:** Sends the calculated metrics and aggregated data to Google Gemini for business interpretation, key findings, potential concerns, and actionable recommendations.
5. **Report Generation:** Converts the AI-generated analysis into a professionally formatted HTML email.
6. **Email Delivery:** Automatically sends the completed sales performance report through Gmail.

## Technology Stack

- **Workflow Automation:** n8n
- **Programming:** JavaScript
- **AI Analysis:** Google Gemini
- **Email Integration:** Gmail API / OAuth 2.0
- **Reporting:** HTML, CSS

## Key Features

- Automated CSV ingestion through email.
- Programmatic calculation of sales and customer KPIs.
- Performance breakdowns across product categories, seasons, geographical regions, and purchasing behavior.
- AI-generated executive summaries and business recommendations.
- Automated HTML report generation.
- End-to-end email delivery without manually preparing the report.

## Data Limitations

The current implementation analyzes snapshot data without transaction dates. Consequently, it does not calculate time-based trends or growth rates. Profitability and margin analysis are also outside the scope of the available dataset.

> **Note:** AI-generated findings are based on pre-calculated metrics and should be reviewed before being used for important business decisions.

## Setup

1. Import the exported workflow JSON into n8n.
2. Configure Gmail credentials and OAuth access.
3. Configure the Google Gemini model credentials.
4. Update the workflow to use your own sales CSV input.
5. Activate the workflow and send an email containing a CSV attachment.

> **Security Note:** Credentials and API keys are not included in this repository.
