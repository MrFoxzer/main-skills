---
name: lead-scraper
description: Build or run lead scraping workflows for Style Marking. Use when scraping business leads, building lead sheets, or running outreach campaigns.
---

# Lead Scraping Workflow

## Overview

Style Marking uses Python-based lead scraping to build targeted business lead databases across multiple industries. Leads are stored as .xlsx files organized by category.

## Lead Categories

Auto repair, chiropractic, cleaning, dental, electrician, fitness, HVAC, landscaping, legal, medical, pest control, plumbing, real estate, restaurant, roofing, salon — and more as needed.

## Scraping Process

1. **Define target**: Industry, location (city/state/nationwide), number of leads
2. **Run scraper**: Use the tools in `stylemarking-website/tools/`
   - `scrape_us_leads.py` — Nationwide parallel scraping
   - `lead_scraper.py` — Core scraping logic
   - `build_leads_sheet.py` — Excel sheet generation
3. **Validate data**: Check for duplicates, missing fields, invalid emails/phones
4. **Output**: Generate .xlsx with columns: Business Name, Phone, Email, Website, Address, City, State, Category

## Data Quality Rules

- Deduplicate by business name + city
- Validate email format
- Validate phone format (10 digits)
- Remove entries missing both email AND phone
- Flag entries with generic emails (info@, contact@, admin@)

## Outreach Tools

- `email_sequences.py` — Automated email campaigns
- `smart_campaign.py` — Intelligent campaign management
- `campaign_dashboard.py` — Track campaign metrics
- `smtp_monitor.py` — Monitor email delivery

## Gotchas

- Respect rate limits and robots.txt
- Use delays between requests to avoid IP bans
- Google Maps scraping requires careful throttling
- Always save progress incrementally (don't lose data on crash)
- Check Resend API limits for email campaigns
