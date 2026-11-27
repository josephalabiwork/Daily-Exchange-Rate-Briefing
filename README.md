<img width="928" height="351" alt="image" src="https://github.com/user-attachments/assets/fdd61d48-263f-499b-8ccb-f4322549436b" />


# Daily Exchange Rate Briefing – Nigeria

An automated n8n workflow that retrieves foreign exchange reference rates against the Nigerian Naira (NGN), processes the figures, and uses OpenAI to generate a formatted daily exchange-rate report delivered through Gmail.

## Project Overview

This project automates the process of retrieving and presenting daily exchange rates for Nigeria.

The workflow runs every morning, fetches exchange-rate data through an API, converts the rates into Nigerian Naira equivalents, and generates a professional HTML email briefing.

## What It Does

1. Runs automatically every day at 7:00 AM.
2. Retrieves exchange-rate data using The Rates API.
3. Tracks USD, GBP, EUR, CAD, AED and GHS against NGN.
4. Converts the returned rates into the format: 1 USD = NGN X.
5. Uses OpenAI to generate a structured HTML exchange-rate report.
6. Sends the completed report through Gmail.

## Workflow Architecture

`Schedule Trigger → HTTP Request → Code in JavaScript → OpenAI Message a Model → Gmail`

## Technologies Used

- n8n – Workflow automation
- The Rates API – Exchange-rate data
- HTTP Request – API integration
- JavaScript – Currency-rate conversion
- OpenAI GPT-5.4 – AI-generated report formatting
- Gmail – Automated email delivery

## Setup Instructions

1. Import `daily-exchange-rate-briefing-sanitized.json` into n8n.
2. Configure your own Gmail credentials.
3. Enter your preferred recipient email address.
4. Configure your OpenAI credentials.
5. Test the HTTP Request node.
6. Execute the complete workflow and verify the email.
7. Activate the workflow.

## Important Notes

- The workflow uses reference exchange rates, not guaranteed bank or parallel-market rates.
- API availability and publication dates determine the latest available rates.
- Users importing the workflow must configure their own credentials.
- The exported workflow has been sanitised for public sharing.

## Repository Contents

- `daily-exchange-rate-briefing-sanitized.json` – Exported n8n workflow.
- `README.md` – Project documentation.
- `screenshots/` – Sample workflow and email screenshots (to be added).
