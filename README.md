# n8n-agile-workflows
A collection of AI-powered n8n automation workflows designed to streamline Agile ceremonies, enhance product management, and optimize sprint health.

# 🚀 Agile & Product Management n8n Workflows

Welcome to my repository of AI-powered automation pipelines built with [n8n](https://n8n.io/). 

This collection is designed to help Agile teams, Scrum Masters, and Product Owners automate routine administrative tasks, generate actionable insights, and keep cross-functional teams aligned. By integrating AI (OpenAI/Gemini) with standard project management tools (Jira, Google Workspace, Slack), these workflows act as a "virtual team member" to streamline product delivery.

## 🗂️ Workflows Included

Here is a breakdown of the JSON workflows available in this repository:

*   **AI Backlog Refinement Workflow:** Automatically fetches top-priority "TO DO" Jira issues, uses AI to break them down into smaller user stories (with Acceptance Criteria), estimates story points, and emails the digest to the team ahead of refinement sessions.
*   **Priority Backlog Digest:** A manual trigger workflow that aggregates the top priority items from a Google Sheets Product Backlog into a clean HTML email digest for stakeholders.
*   **Sprint Velocity & Bottleneck Summarizer:** An active sprint monitor that acts as a "bottleneck engine." It analyzes in-progress Jira tickets and sends a Slack briefing on stalled items and workload imbalances just in time for the Daily Standup.
*   **Retrospective-to-Action Workflow:** Ingests raw retrospective notes (via PDF), uses AI to categorize feedback (What Went Well, Needs Improvement, Root Cause), and generates an actionable matrix with owners and due dates.
*   **Competitive Intelligence Pipeline:** A daily web-scraping workflow that pulls RSS feeds of competitor news and uses AI to generate an executive-level strategic brief (Feature Releases, Threat Levels) sent directly to Slack.
*   **Multi-Stakeholder Release & Enablement Pipeline:** Branches completed sprint data into two tailored AI communications: an engaging "Release Notes" update for customers, and a strategic "Battle-Card Brief" for Sales and Customer Success teams.

## ⚙️ Prerequisites

To use these workflows, you will need:
*   An active [n8n](https://n8n.io/) instance (Cloud or Self-Hosted).
*   Configured credentials within n8n for your respective tools:
    *   Atlassian Jira Software Cloud
    *   Google Workspace (Gmail, Drive, Sheets)
    *   Slack API
    *   OpenAI and/or Google Gemini API keys

## 📥 How to Import a Workflow

1. Click on the `.json` file you want to use in this repository.
2. Click the **Raw** button in the top right corner of the file view.
3. Copy the URL of the raw text page.
4. Open your n8n workspace, click **Add Workflow**, and select **Import from URL** in the top right menu.
5. Paste the URL, and the workflow will instantly populate on your canvas!
6. Update the credential nodes with your own connected accounts and tweak the Slack/Email destinations.

---
*Built to make Agile ceremonies more impactful and Product Strategy more data-driven.*
