# Skilly — AI-Powered Career Intelligence

**Version 1.2.0**

Skilly is an automated, personalized career development system that analyzes job market demand, identifies technical skill gaps, and generates actionable learning roadmaps based on the user's professional profile.

## Overview

Skilly bridges the gap between current professional skills and evolving industry requirements by combining AI-powered semantic analysis with deterministic data processing and historical market insights.

The system runs automatically on a weekly basis using n8n.

## Key Features

- Automated job collection from multiple companies through the Greenhouse API.
- Job filtering, normalization, and deduplication.
- Personalized AI-powered job classification.
- Technical skill extraction and frequency analysis.
- CV-based skill gap analysis.
- Historical market demand and trend analysis.
- Personalized learning roadmaps with resources and practical projects.
- Learning progress tracking.
- Automated weekly email reports.
- Dedicated error handling and failure notifications.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| Google Gemini | Semantic analysis and personalized recommendations |
| JavaScript | Data processing, validation, and deterministic calculations |
| Greenhouse API | Job market data collection |
| Google Sheets | Persistent data storage and learning progress tracking |
| QuickChart | Market trend visualization |
| Gmail | Automated reports and error notifications |

## System Architecture

The workflow consists of six main stages:

1. **Data Collection** — Retrieve job listings from multiple companies.
2. **Preprocessing** — Clean, normalize, filter, and deduplicate job data.
3. **AI Processing** — Classify relevant jobs, extract technical skills, and identify skill gaps.
4. **Data Analysis** — Calculate skill frequencies and historical market trends.
5. **Output Generation** — Update persistent storage, generate learning roadmaps, and deliver personalized reports.
6. **Execution Synchronization** — Record successfully analyzed jobs after the output branches complete.

## Engineering Design Decisions

### Separation of AI and Deterministic Logic

AI is used for tasks requiring semantic understanding, while numerical calculations, validation, filtering, and aggregation are implemented using deterministic JavaScript logic.

This separation improves consistency, reduces unnecessary AI usage, and prevents reliance on language models for numerical calculations.

### Modular AI Processing

The AI pipeline is divided into three independent tasks:

- Job Classification
- Technical Skill Extraction
- Skill Gap Analysis

Each task uses a dedicated prompt and a structured JSON response, with validation at key processing stages.

### Historical Market Intelligence

Historical skill demand is calculated using weighted aggregation across analyzed batches rather than a simple average of percentages.

Historical frequency is defined as:

`Total jobs requiring the skill / Total analyzed jobs × 100`

The system compares the three most requested skills in the current analysis with the three most requested skills across historical analyses.

### Resource Optimization

Previously analyzed jobs are identified using a unique company and job ID combination.

This reduces redundant processing, unnecessary AI requests, and operational costs.

### Persistent Learning Progress

The learning roadmap preserves existing learning statuses when recommendations are updated, allowing users to track their progress over time.

## Reliability and Error Handling

The system incorporates:

- Automatic retries for AI requests.
- Structured output validation.
- Conditional workflow termination.
- Synchronization between output branches.
- A dedicated error-handling workflow.
- Automated failure notifications containing execution and error details.

## Security and Privacy

API keys and authentication credentials are managed through n8n's credential management system.

The public workflow exports contain anonymized candidate information and do not include personal authentication credentials or private spreadsheet identifiers.

## Example Outputs

Skilly generates:

- Weekly career intelligence reports.
- Historical market trend charts.
- Technical skill frequency tables.
- Personalized learning roadmaps.
- Weekly practical challenges.
- Job processing history.
- Automated error notifications.

The screenshots included in this repository use illustrative sample data and are provided for demonstration purposes.

## Installation and Configuration

1. Import the main workflow and error-handling workflow JSON files into n8n.
2. Configure Google Gemini, Google Sheets, and Gmail credentials.
3. Create a Google Sheets spreadsheet with three worksheets:
   - Market Analysis
   - Learning Plan
   - Job History
4. Configure the spreadsheet and worksheet references in the relevant nodes using the exported column mappings.
5. Update the candidate profile, CV, professional interests, and target roles in the Edit Fields node.
6. Configure the recipient email address in both workflows.
7. Assign the Error Handler workflow in the main workflow settings.
8. Run the workflow manually to validate the configuration.
9. Activate the weekly schedule.

The public exports require environment-specific configuration before execution.

## Current Limitations

- AI processing depends on external API availability and rate limits.
- Reports are generated when new relevant jobs are available.
- Google Sheets does not provide transactional guarantees across workflow branches.
- Skill verification reflects available CV evidence rather than definitive proof of proficiency.

## Future Development

### PostgreSQL Integration

Replace Google Sheets as the primary storage layer to improve scalability, data integrity, transaction management, and recovery from partial failures.

### GitHub Integration

Analyze the user's repositories and source code to:

- Identify technical skills demonstrated through practical projects.
- Verify skills described in the user's CV.
- Discover skills missing from the CV.
- Recommend relevant portfolio projects for specific job opportunities.

## Author

**Moriya Bitton**

Built as part of the PLACE-IL Quest.

Skilly — Understand the market. Identify your gaps. Build your skills.
