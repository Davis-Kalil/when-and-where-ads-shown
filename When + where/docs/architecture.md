\# Architecture -- When and Where Ads Shown Automation

\*\*Author:\*\* Davis Kalil

\*\*Last Updated:\*\* October 16, 2025

\-\--

\## 1. Overview

The \*\*When and Where Ads Shown\*\* automation is built in n8n and
designed to cross-reference Google Ads campaign targeting data with
actual ad serving data.

Its primary purpose is to identify campaigns that serve impressions
outside their intended service areas.

The workflow runs automatically each day at \*\*8:00 AM\*\* and performs
a full data pull, transformation, and comparison cycle before exporting
the results to Google Sheets.

\-\--

\## 2. System Components

\### Core Platforms and APIs

\- \*\*n8n\*\* -- Workflow automation and orchestration environment

\- \*\*Google Ads API (v20)\*\* -- Source of campaign targeting and
location criterion data

\- \*\*Google Maps Geocode API\*\* -- Converts coordinates into
structured location data

\- \*\*Google Places API\*\* -- Identifies nearby cities from radius
targeting points

\- \*\*Google Sheets API\*\* -- Receives the final output and serves as
a historical record

\### Execution Environment

\- n8n instance running version \*\*1.113+\*\*

\- Authorized credentials for Google Ads, Google Sheets, and Maps APIs

\- Scheduled daily trigger to ensure consistent execution

\-\--

\## 3. High-Level Workflow Phases

The automation consists of \*\*five main phases\*\*.

Each phase contains multiple n8n nodes grouped by purpose.

\-\--

\### Phase 1: Campaign and ID Retrieval

\*\*Purpose\*\*

Fetch the list of active campaign IDs and prepare them for query
processing.

\*\*Key Actions\*\*

\- Reads campaign IDs from the \`Campaign id\` tab in Google Sheets.

\- Stores these IDs as the working dataset for the day's run.

\- Removes duplicates and empty rows before beginning API queries.

\*\*Primary Nodes\*\*

\- \`Daily Run Trigger\` -- Initiates the workflow at the scheduled
time.

\- \`Fetch Campaign ID List (Sheet)\` -- Pulls campaign IDs from Google
Sheets.

\-\--

\### Phase 2: Campaign Targeting Data Collection

\*\*Purpose\*\*

Retrieve targeting information for each campaign from the Google Ads
API.

\*\*Key Actions\*\*

\- Queries the Google Ads API using \*\*GAQL\*\* (Google Ads Query
Language).

\- Collects targeting criteria such as \*\*County\*\*, \*\*DMA\*\*, and
\*\*Proximity (Radius)\*\*.

\- Groups the raw results by campaign for structured processing.

\*\*Primary Nodes\*\*

\- \`Fetch Campaign Targeting Criteria (GAQL)\` -- Executes main API
query.

\- \`Group Targeting Criteria by Campaign\` -- Organizes results by
campaign ID.

\- \`Extract Geo IDs (Location + Radius)\` -- Distinguishes between
LOCATION and PROXIMITY targeting types.

\-\--

\### Phase 3: Geo Expansion and City Extraction

\*\*Purpose\*\*

Expand all geographic targeting types into human-readable city names for
comparison.

\*\*Key Actions\*\*

1\. \*\*Counties and DMAs:\*\*

\- Uses the Google Ads API's \*GeoTarget Constants\* to resolve each
county or DMA region to canonical names.

\- Calls \`geoTargetConstants:suggest\` to retrieve associated city
names.

2\. \*\*Radius Targets:\*\*

\- Converts latitude and longitude from proximity targeting into
physical coordinates using the \*\*Google Maps Geocode API\*\*.

\- Calls the \*\*Google Places API\*\* to find nearby city names within
each radius target.

3\. \*\*Normalization:\*\*

\- Cleans and deduplicates results across counties, DMAs, and radius
branches.

\- Outputs all city-level targeting results in a consistent format.

\*\*Primary Nodes\*\*

\- \`Fetch GeoTarget Details (Ads API)\`

\- \`Fetch City Suggestions for Counties\`

\- \`Fetch City Suggestions for DMAs\`

\- \`Extract Cities from Radius Lookups\`

\- \`Format Unified Targeting Summary\`

\-\--

\### Phase 4: Comparison Logic

\*\*Purpose\*\*

Compare the expanded targeting dataset with actual cities where ads were
served, and flag mismatches.

\*\*Key Actions\*\*

\- Retrieves "Where Ads Showed" data from the \`All\` or \`Post back\`
tab in Google Sheets.

\- Normalizes both datasets by campaign ID and city name.

\- Compares city tokens (first word before comma) to detect partial
matches.

\- Flags cities where impressions occurred but no corresponding target
location existed.

\*\*Outputs\*\*

\- Campaign ID

\- List of out-of-area (unintended) cities

\- Date flagged

\*\*Primary Nodes\*\*

\- \`Aggregate Actual Served Locations\` -- Consolidates "Where Ads
Showed" data.

\- \`Aggregate All Targeted Cities by Campaign\` -- Builds canonical
targeted city list.

\- \`Compare Targeted vs Actual Cities\` -- Performs mismatch detection.

\-\--

\### Phase 5: Reporting and Output

\*\*Purpose\*\*

Generate a daily report summarizing results and export findings to
Google Sheets.

\*\*Key Actions\*\*

\- Compiles all flagged results into a structured table.

\- Writes to the \`To Be Removed\` tab in Google Sheets, replacing the
previous day's data.

\- Ensures clean column alignment for human review.

\*\*Output Columns\*\*

\- Campaign ID

\- Outside Cities

\- Date Flagged

\*\*Primary Nodes\*\*

\- \`Prepare Columns for Sheet Output\`

\- \`Write Mismatched Results to Sheet\`

\-\--

\## 4. Data Contracts

Each phase follows a consistent input--output contract to maintain data
integrity.

\| Stage \| Input \| Output \|

\|\-\-\-\-\-\-\--\|\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\--\|

\| Campaign Fetch \| Campaign IDs from Sheet \| List of campaign IDs \|

\| Targeting Retrieval \| Campaign IDs \| Targeting data (County, DMA,
Radius) \|

\| Geo Expansion \| Targeting data \| Canonical city names per campaign
\|

\| Comparison \| Targeted + Served city data \| List of out-of-area
cities \|

\| Reporting \| Comparison results \| Google Sheets output summary \|

\-\--

\## 5. Key Logic Components

\### Merging Rules

\- Data merged by \`campaignId\` and \`customerId\`.

\- City strings normalized (lowercase, trimmed) to ensure consistent
matching.

\### Deduplication

\- Unique key format: \`campaignId + \'\|\' + city.toLowerCase()\`.

\- Prevents duplicate city entries in comparison and output.

\### Error Handling

\- Each API node uses null-safe checks to prevent runtime failure.

\- Maps API calls skip "ZERO_RESULTS" entries instead of halting the
workflow.

\- Fallback logic outputs empty arrays when missing data is encountered.

\### Status Flags

\- Internal \`\_status\` and \`\_errorType\` fields used for debugging
and quality tracking.

\-\--

\## 6. Reliability and Maintainability

\- \*\*Idempotent Execution:\*\* Clears and rewrites target sheets each
run for consistency.

\- \*\*Resilience:\*\* Partial API failures do not interrupt the full
execution.

\- \*\*Extensibility:\*\* Each phase is modular and reusable in future
workflows.

\- \*\*Scalability:\*\* Designed for batch API requests and caching to
support larger campaign sets.

\-\--

\## 7. Deployment Summary

\*\*Environment Requirements\*\*

\- n8n version \*\*1.113+\*\*

\- Active credentials for Google Ads, Google Sheets, and Maps

\- Valid API keys and permissions

\*\*Execution Frequency\*\*

\- Once daily at \*\*8:00 AM\*\* via \`Daily Run Trigger\`

\*\*Expected Runtime\*\*

\- 5--7 minutes per 100 campaigns (dependent on API latency)

\-\--

\## 8. Future Enhancements

\- Implement API request batching and response caching.

\- Add Slack notifications for daily summary reports.

\- Include BigQuery export for historical trend analysis.

\- Extend data model to include region-level performance metrics.

\-\--

\## 9. Summary

The \*\*When and Where Ads Shown\*\* architecture emphasizes accuracy,
modularity, and maintainability.

Each workflow phase directly supports the verification pipeline:
fetching, expanding, normalizing, comparing, and reporting.

Together, they create a robust, automated system for ensuring that
Google Ads campaigns deliver impressions only within their intended
geographic targets.

\-\--
