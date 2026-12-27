
# HavenStone Real Estate Automation Suite

An AI-powered real estate automation solution built with **n8n** to streamline lead generation, prospect follow-ups, and sales performance reporting.

## Project Overview

HavenStone Real Estate Automation Suite consists of three interconnected automation workflows designed to improve how a real estate business captures, qualifies, manages, and monitors prospective clients.

The system reduces repetitive administrative tasks, improves lead management, and provides better visibility into sales-related activities.

Rather than relying on a single large workflow, the solution uses three independent workflows, each responsible for a specific business operation.

## Business Problem

Real estate businesses frequently deal with challenges such as:

- Manually collecting and organizing prospective buyer information.
- Spending time evaluating and prioritizing incoming leads.
- Forgetting to follow up with interested prospects.
- Difficulty tracking lead engagement and sales-related activities.
- Manually preparing performance reports for management.

These inefficiencies can result in delayed responses, missed opportunities, and poor operational visibility.

## The Solution

HavenStone automates three important stages of the real estate client management process:

### 1. AI Lead Generation & Qualification

**Purpose:** Automate the collection, analysis, and organization of prospective buyer information.

Key capabilities:

- Captures incoming property inquiries.
- Processes submitted prospect information.
- Uses AI to evaluate and classify leads.
- Assigns lead categories: HOT, WARM, and COLD.
- Generates lead scores, qualification reasons, and recommended actions.
- Stores and organizes lead information.
- Sends relevant notifications.

**Business value:** Helps real estate teams identify promising prospects and prioritize their engagement.

### 2. Automated Lead Follow-up & Reminder System

**Purpose:** Ensure prospective clients receive timely follow-ups.

Key capabilities:

- Runs automatically using a scheduled trigger.
- Retrieves existing lead records.
- Identifies prospects due for follow-up.
- Evaluates follow-up eligibility.
- Prepares and sends configured follow-up communications.
- Maintains relevant follow-up records.

**Business value:** Reduces missed follow-ups and helps maintain consistent communication with prospective buyers.

### 3. Automated Sales Performance Reporting

**Purpose:** Generate scheduled reports from available business records.

Key capabilities:

- Initiates reporting through a scheduled trigger.
- Retrieves records from Google Sheets.
- Processes and organizes collected information.
- Calculates configured performance metrics.
- Generates a structured HTML email report.
- Delivers the report through Gmail.

**Business value:** Reduces manual reporting efforts and gives management a more organized view of business performance.

## System Architecture

The solution follows a modular automation architecture:

**Lead Generation → Lead Follow-up → Sales Performance Reporting**

Each workflow operates independently while supporting the broader real estate business process through shared lead information.

## Technology Stack

| Technology | Application |
|---|---|
| n8n | Workflow orchestration and automation |
| Google Forms | Lead information collection |
| Google Sheets | Lead records and business data management |
| AI / LLM Integration | Lead qualification and classification |
| Gmail | Notifications, follow-ups and report delivery |
| JavaScript | Data transformation and report formatting |
| Webhooks and Scheduled Triggers | Workflow initiation |

## Workflow Architecture & Screenshots

Architecture screenshots and annotated workflow diagrams are provided in the project assets.

- Lead Generation & Qualification
- Automated Lead Follow-up & Reminders
- Sales Performance Reporting

## Workflow Files

The individual n8n workflow exports are included in this repository:

- `lead-generation.json`
- `lead-follow-up-reminders.json`
- `sales-performance-reports.json`

These files provide an overview of the workflow structures and automation logic.

**Note:** Credentials, access tokens, and private configuration values have been excluded from the published exports. Additional configuration may be required when importing the workflows into another n8n environment.

## Technical Engineering Highlights

This project demonstrates practical implementation of:

- Modular workflow architecture.
- AI-powered classification and structured data processing.
- Conditional routing and business logic.
- Scheduled automation.
- Google Workspace integrations.
- JavaScript-based data transformation.
- Automated HTML email generation.
- Multi-stage business process automation.

## Project Scope & Limitations

This portfolio project uses a fictional real estate business, HavenStone, to demonstrate practical business automation.

The workflows are designed around their respective business processes. Actual deployment in a real estate organization would require environment-specific credentials, configuration, testing, and integration adjustments.

## Future Improvements

Potential enhancements include:

- Centralized CRM integration.
- Advanced lead conversion analytics.
- Follow-up performance tracking.
- Duplicate lead detection.
- More comprehensive execution monitoring.
- Management dashboards and real-time reporting.

## Project Information

**Project:** HavenStone Real Estate Automation Suite

**Category:** AI Automation & Business Process Automation

**Platform:** n8n

**Architecture:** Three independent, complementary workflows

**Status:** Portfolio project

---

*Designed and developed as part of an AI automation engineering portfolio.*
