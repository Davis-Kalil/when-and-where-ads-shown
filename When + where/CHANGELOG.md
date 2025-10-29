\# Changelog -- When and Where Ads Shown Automation

\*\*Author:\*\* Davis Kalil

\*\*Created:\*\* October 16, 2025

\*\*Repository:\*\* when-and-where-ads-shown/

\-\--

\## Version 1.0.0 -- Initial Release

\*\*Date:\*\* October 16, 2025

\### Summary

The initial release of the \*\*When and Where Ads Shown -- Campaign Geo
Transparency Automation\*\*.

This version introduces the full end-to-end workflow to compare Google
Ads campaign targeting data against actual ad serving data using n8n,
Google Ads API, and Google Maps/Places APIs.

\### Core Features

\- Automated daily execution via n8n schedule trigger

\- Integration with Google Ads, Maps, Places, and Sheets APIs

\- County, DMA, and Radius-based location targeting expansion

\- Canonical city name extraction and normalization

\- Automated comparison of targeted vs. served locations

\- Report generation in Google Sheets (\`Post back\` and \`To Be
Removed\` tabs)

\- Basic reliability framework (error handling, null guards, idempotent
writes)

\- Modular architecture for future extensions

\### Documentation Delivered

\- \`README.md\` -- Business overview and key visuals

\- \`case-study/v1-case-study.md\` -- Portfolio-ready business summary

\- \`docs/architecture.md\` -- Workflow phase and structure details

\- \`docs/data-flow.md\` -- Detailed data movement and schema
documentation

\- \`docs/reliability.md\` -- Fault tolerance and error handling design

\- \`docs/deployment.md\` -- Setup and import guide for n8n and Google
APIs

\- \`CHANGELOG.md\` -- Version history and updates

\### Estimated Performance

\- Average runtime: 5-7 minutes per 100 campaigns

\- Accuracy: \~95% match rate between targeted and served data in test
runs

\- Resource use: Moderate (200--400 API calls per daily cycle)

\-\--

\## Version 1.1.0 -- Planned Enhancements \*(Upcoming)\*

\*\*Estimated Release:\*\* Q1 2026

\### Planned Features

\- API call batching for faster execution and lower quota usage

\- Caching layer to avoid redundant geo lookups

\- Slack alert integration for daily report summaries

\- Configurable runtime scheduling per account group

\- Google BigQuery export for long-term geo performance analysis

\-\--

\## Version 1.0.1 -- Minor Maintenance \*(Planned)\*

\*\*Estimated Release:\*\* Q4 2025

\### Maintenance Notes

\- Add standardized \`\_status\` and \`\_errorType\` fields to output
for debugging

\- Improve city normalization (handle alternate punctuation and
suffixes)

\- Optimize sheet write logic to reduce runtime on large datasets

\- Update documentation to reflect environment variable credential
support

\-\--

\## Versioning Scheme

This project follows \*\*Semantic Versioning (SemVer)\*\*:
