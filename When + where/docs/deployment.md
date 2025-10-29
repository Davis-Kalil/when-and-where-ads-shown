\# Deployment -- When and Where Ads Shown Automation

\*\*Author:\*\* Davis Kalil

\*\*Last Updated:\*\* October 16, 2025

\-\--

\## 1. Overview

This document provides step-by-step instructions for deploying the
\*\*When and Where Ads Shown\*\* automation in an n8n environment.

It includes prerequisites, credential setup, import procedures, and
sheet configuration details to ensure a smooth installation and
consistent operation.

\-\--

\## 2. Prerequisites

Before deployment, confirm that the following requirements are met:

\### Platform and Environment

\- \*\*n8n version:\*\* 1.113 or later

\- \*\*Hosting environment:\*\* n8n Cloud or self-hosted instance with
internet access

\- \*\*Execution schedule:\*\* Daily (recommended at 8:00 AM local time)

\### API Access

\- \*\*Google Ads API\*\* credentials with access to campaign and
location resources

\- \*\*Google Maps / Places API\*\* key enabled for geocoding and place
lookups

\- \*\*Google Sheets API\*\* credentials with edit permissions on the
reporting spreadsheet

\### Spreadsheet Setup

The target Google Sheet must include the following tabs:

\| Tab Name \| Purpose \|

\|\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\--\|

\| \`Campaign id\` \| List of campaign IDs to audit daily \|

\| \`All\` \| Raw campaign targeting data (GAQL export) \|

\| \`Post back\` \| Filtered targeting data used for comparisons \|

\| \`To Be Removed\` \| Final report showing out-of-area cities \|

Each tab should contain at least one header row, even if initially
empty.

\-\--

\## 3. Files Required

\| File \| Description \|

\|\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \`/n8n/When_And_Where_Ads_Shown.json\` \| Full n8n workflow export \|

\| \`/assets/flow-diagram.svg\` \| Visual reference of workflow
architecture \|

\| \`/docs/architecture.md\` \| Technical structure and data flow \|

\| \`/docs/reliability.md\` \| Fault-tolerance and recovery
documentation \|

\| \`/case-study/v1-case-study.md\` \| Business-facing summary and
visuals \|

\-\--

\## 4. Importing the Workflow

1\. Log into your n8n instance as an administrator or authorized user.

2\. Navigate to \*\*Workflows → Import from File\*\*.

3\. Upload \`When_And_Where_Ads_Shown.json\`.

4\. Once imported, open the workflow and review node credentials:

\- Google Ads API connection

\- Google Sheets API connection

\- Google Maps API key (HTTP node or environment variable)

5\. Verify all connections display a green checkmark.

6\. Save the workflow.

\-\--

\## 5. Credential Configuration

\### Google Ads API

\- Use an OAuth2 credential with read access to all sub-accounts under
your MCC.

\- The workflow queries campaigns, criteria, and location resources
using GAQL.

\- Ensure API scope: \`https://www.googleapis.com/auth/adwords\`.

\### Google Maps / Places API

\- Create a single API key via Google Cloud Console.

\- Enable \*\*Geocoding API\*\* and \*\*Places API\*\* services.

\- Store the key securely in n8n's credential manager or as an
environment variable (\`GOOGLE_MAPS_API_KEY\`).

\### Google Sheets API

\- Use OAuth2 credentials tied to a Google account that owns or can edit
the reporting spreadsheet.

\- Ensure the spreadsheet ID and tab names are correct within node
configurations.

\-\--

\## 6. Sheet Configuration

\### Recommended Column Structure

\*\*Campaign id\*\*

Campaign ID

1234567890

9876543210

\*\*All\*\*

Campaign ID \| City \| Conversions \| Currency \| Cost

\*\*Post back\*\*

Campaign ID \| City (User Location) \| Cost \| Conversions \| Currency

\*\*To Be Removed\*\*

Campaign ID \| Outside Cities \| Date Flagged

The workflow automatically writes and overwrites content in \`Post
back\` and \`To Be Removed\` tabs on each run.

\-\--

\## 7. Scheduling the Workflow

1\. Open the imported workflow in n8n.

2\. Locate the \*\*Daily Run Trigger\*\* node.

3\. Configure the schedule to run daily at \*\*08:00 AM local time\*\*.

4\. Save and activate the workflow.

The workflow will now run automatically every day, process the latest
campaign data, and update the reporting sheet.

\-\--

\## 8. Expected Runtime

\| Campaign Volume \| Estimated Duration \| Notes \|

\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\--\|

\| Up to 50 campaigns \| 3--4 minutes \| Minimal API latency \|

\| 100--200 campaigns \| 6--8 minutes \| Moderate batch processing \|

\| 500+ campaigns \| 10--15 minutes \| Enable batching for improved
efficiency \|

Performance depends on API response speed and concurrent HTTP node
execution limits.

\-\--

\## 9. Common Deployment Issues

\| Issue \| Cause \| Resolution \|

\|\-\-\-\-\-\--\|\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\--\|

\| Empty output in "Post back" tab \| Missing campaign IDs or incorrect
tab name \| Verify Sheet names and credentials \|

\| Google Ads API quota exceeded \| Multiple concurrent runs or too many
API calls \| Enable caching or reduce schedule frequency \|

\| Radius data missing \| Maps API key misconfigured or quota exhausted
\| Reconnect or increase Google Cloud quota \|

\| Workflow fails on import \| n8n version mismatch \| Update to version
1.113+ \|

\| Sheet write errors \| Incorrect permission scope \| Ensure Sheets
credential has edit access \|

\-\--

\## 10. Maintenance and Updates

\- Review output daily for anomalies in "To Be Removed" tab.

\- Refresh Google Ads and Sheets credentials every 90 days (OAuth2).

\- Review \`CHANGELOG.md\` for version updates and workflow
modifications.

\- Keep Google API quota dashboards monitored for overuse warnings.

\-\--

\## 11. Version Control and Change Tracking

Use \`CHANGELOG.md\` to document modifications such as:

\- Updated GAQL queries

\- Added caching or batching logic

\- Adjusted error handling

\- Integrated Slack notifications or BigQuery exports

Follow semantic versioning (e.g., 1.0.0 → 1.1.0 for feature updates).

\-\--

\## 12. Decommissioning

If the workflow must be disabled or replaced:

1\. Deactivate the n8n workflow.

2\. Export the current version to \`/archive/\` for backup.

3\. Remove API credentials or revoke tokens in Google Cloud Console.

4\. Confirm no scheduled triggers remain active.

\-\--

\## 13. Summary

The deployment process for the \*When and Where Ads Shown\* automation
emphasizes clarity, safety, and maintainability.

Once installed, the system requires minimal supervision---automatically
collecting, comparing, and reporting geographic ad data each day.

Proper credential management and consistent scheduling ensure
uninterrupted operation and dependable reporting accuracy.

\-\--
