# Skilly — AI-Powered Career Intelligence

**Understand the market. Identify your gaps. Build your skills.**

Skilly is an automated career development system that transforms real-world job market data into personalized learning recommendations.

## System Architecture

![System Architecture](screenshots/01_Architecture.png)

## How It Works

- **Data Collection:** Collects, filters, and deduplicates job listings.
- **AI Processing:** Classifies relevant jobs, extracts technical skills, and identifies CV-based skill gaps.
- **Market Intelligence:** Calculates skill frequencies and weighted historical market trends.
- **Personalized Learning:** Generates learning roadmaps, recommended resources, mini-projects, and weekly challenges.

## Weekly Report

A personalized email combining market insights, historical trends, and learning recommendations.

![Weekly Report](screenshots/02_Weekly_Report.png)

## Learning & Market Analysis

Persistent learning progress and historical market data, managed through Google Sheets.

![Market Analysis](screenshots/03_Market_Analysis.png)

![Learning Plan](screenshots/04_Learning_Plan.png)

## Engineering Highlights

- Separation of semantic AI tasks from deterministic computations.
- Three dedicated AI components with structured JSON responses and validation.
- Historical weighted aggregation rather than averaging percentages.
- Deduplication to reduce redundant AI requests and operational costs.
- Automatic retries, execution synchronization, and dedicated error handling.
- Secure credential management.

![Error Notification](screenshots/06_Error_Notification.png)

## Tech Stack

`n8n` · `Google Gemini` · `JavaScript` · `Greenhouse API` · `Google Sheets` · `QuickChart` · `Gmail`

**Data sources:** Forter, Taboola, Similarweb, AppsFlyer.

## Getting Started

1. Import both workflow JSON files into n8n.
2. Configure credentials, spreadsheet references, and the Error Handler.
3. Customize your CV, career preferences, and email address.
4. Test manually and activate the weekly schedule.

## What's Next?

- **PostgreSQL:** Scalability, data integrity, and transaction management.
- **GitHub Integration:** Skill verification through practical projects and source code analysis.

---

**Developed by Moriya Bitton | PLACE-IL Quest | V1.2.0**

*Screenshots contain illustrative sample data. Public workflows require environment-specific configuration.*
