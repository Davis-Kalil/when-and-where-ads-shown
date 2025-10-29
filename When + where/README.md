\# When and Where Ads Shown --- Campaign Geo Transparency Automation

\*Built by \*\*Davis Kalil\*\*, Google Ads Automation Engineer at Voolt
Technologies\*

\-\--

\## Overview

This n8n automation tracks where Google Ads campaigns were actually
shown versus where they were targeted.

It identifies ad impressions served outside the intended service areas,
helping to eliminate wasted spend and improve geographic targeting
accuracy.

The system combines data from the Google Ads API, Maps API, and Google
Sheets to produce a clear daily report showing city-level delivery
versus campaign targeting.

\-\--

\## Problem

Google Ads accounts with complex location targeting (Counties, DMAs, and
custom radius pins) often end up serving impressions outside their true
service area.

There was no built-in, automated way to detect these mismatches, leading
to:

\- Ads serving in irrelevant or low-value regions

\- Budget wasted on unqualified leads

\- Manual, time-consuming geographic audits

This workflow automates verification by comparing Google's "Where Ads
Showed" data with each campaign's intended targeting zones.

\-\--

\## Solution

The \*\*When and Where Ads Shown\*\* system automatically:

1\. Fetches all active campaigns and their targeting data from the
Google Ads API

2\. Expands targeting details into Counties, DMAs, and Radius-based
areas

3\. Uses the Maps Geocode and Places APIs to translate radius
coordinates into nearby cities

4\. Builds a full list of Targeted Cities

5\. Compares that list against the "Where Ads Showed" data from Google
Sheets

6\. Flags any outside cities --- places where ads appeared but were not
intentionally targeted

7\. Logs results back to Google Sheets for review by account managers

\-\--

\## Results (Pilot Findings)

This system has not yet been deployed at full production scale.

However, initial internal testing produced the following indicative
results:

\- Approximately 25% of impressions were served in out-of-area cities
during early tests

\- Average manual audit time reduced from several hours to minutes

\- Provided clear visibility into campaigns with geographic drift

\*Note: Results are based on preliminary estimates. Full validation will
occur during production rollout.\*

\-\--

\## System Architecture

\*\*APIs Used\*\*

\- Google Ads API v20 -- campaign criteria and geo constants

\- Google Maps Geocode API -- latitude/longitude translation

\- Google Places API -- nearby city detection

\- Google Sheets API -- report logging

\*\*Core Workflow Phases\*\*

1\. \*\*Fetch Campaign Data\*\* -- GAQL queries for campaign location
criteria

2\. \*\*Expand Geo Targets\*\* -- resolve counties, DMAs, and
radius-based areas

3\. \*\*Extract Cities\*\* -- identify canonical city names

4\. \*\*Compare Targeted vs Served\*\* -- detect mismatches

5\. \*\*Write Results to Sheets\*\* -- output a daily report for review

\-\--

\## Visuals

\| Visual \| Description \|

\|\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\--\|

\| !\[Flow Diagram\](./assets/flow-diagram.svg) \| Full n8n architecture
with labeled phases \|

\| !\[Google Sheet Report\](./assets/sheet-sample.png) \| Example report
output showing outside cities and campaign IDs \|

\*All sensitive or client-identifying data has been redacted.\*

\-\--

\## Reliability

\- Supports all major Google Ads location types (County, DMA, Radius)

\- Recovers gracefully from partial API failures

\- Filters invalid or empty API responses

\- Ensures idempotent writes (no duplicate entries)

\- Runs on a daily scheduled trigger at 8 AM

\-\--

\## Key Benefits

\- Automated detection of geographic targeting drift

\- Reduced manual review and audit time

\- Actionable insights for optimizing campaign locations

\- Transparent reporting for client and internal review

\-\--

\## Technical Summary

\- \*\*Automation Platform:\*\* n8n (v1.113+)

\- \*\*APIs:\*\* Google Ads, Google Maps, Google Places, Google Sheets

\- \*\*Data Output:\*\* Google Sheets tabs ("Post back" and "To Be
Removed")

\- \*\*Primary Language:\*\* JavaScript (within n8n Code nodes)

\-\--

\## Version Information

Version: 1.0.0

Last Updated: 2025-10-16

Compatible with: n8n 1.113+, Google Ads API v20, Google Maps API v1

Author: Davis Kalil

\-\--

\## Next Steps

\- Batch and cache API calls for faster runtime

\- Add BigQuery export for long-term geo analytics

\-\--

\## License

Internal Voolt Technologies project.

Not for public use or redistribution without permission.
