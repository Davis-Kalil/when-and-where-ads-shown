\# Data Flow -- When and Where Ads Shown Automation

\*\*Author:\*\* Davis Kalil

\*\*Last Updated:\*\* October 16, 2025

\-\--

\## 1. Overview

The \*\*When and Where Ads Shown\*\* automation performs a daily,
end-to-end data pipeline that extracts campaign targeting information
from Google Ads, expands it into geographic data, compares it against
real-world delivery results, and outputs a structured summary to Google
Sheets.

This document outlines the full data flow across systems, APIs, and
workflow phases, ensuring transparency into how data is collected,
processed, and reported.

\-\--

\## 2. Summary of Data Flow

\*\*Data Path Overview\*\*

Google Ads API (Campaign Targeting)

│

▼

n8n Workflow (Fetch Phase)

│

▼

Google Maps / Places API (Geo Expansion)

│

▼

n8n Workflow (Comparison Phase)

│

▼

Google Sheets API (Report Output)

Data moves through five stages:

1\. Input from Ads

2\. Targeting expansion

3\. Normalization

4\. Comparison

5\. Reporting

Each stage outputs structured JSON objects that feed into the next
processing step.

\-\--

\## 3. Input Layer -- Google Ads API

\*\*Source:\*\*

Google Ads campaign and location criterion data accessed via the Ads API
(v20).

\*\*Key Query (GAQL Example):\*\*

\`\`\`sql

SELECT

campaign.id,

campaign.name,

campaign_criterion.location.geo_target_constant,

campaign_criterion.proximity.geo_point.latitude_in_micro_degrees,

campaign_criterion.proximity.geo_point.longitude_in_micro_degrees,

campaign_criterion.proximity.radius

FROM campaign_criterion

WHERE campaign.status = \'ENABLED\'

**Purpose:**

-   Retrieve each campaign's active geographic targeting configuration.

-   Distinguish between LOCATION and PROXIMITY targeting types.

-   Prepare for downstream geographic expansion.

**Output Example:**

{

\"campaignId\": \"123456789\",

\"customerId\": \"987654321\",

\"targetType\": \"County\",

\"geoId\": \"1234567\",

\"radius\": null

}

## **4. Transformation Layer -- Geo Expansion**

**Purpose:\
** Convert Ads-provided location identifiers and coordinates into
canonical city names.

**Data Sources:**

-   **Google Ads GeoTarget Constants API** -- Resolves counties and DMAs
    > to standardized names.

-   **Google Maps Geocode API** -- Converts latitude/longitude pairs
    > into readable addresses.

-   **Google Places API** -- Identifies nearby cities within each
    > radius-based targeting area.

**Transformation Steps:**

1.  **Counties and DMAs\
    > **

    -   Query geoTargetConstants:suggest endpoint for each region.

    -   Return all associated cities and canonical names.

2.  **Radius Targets\
    > **

    -   Convert coordinates to latitude/longitude pairs via Geocode API.

    -   Query Places API to find nearby cities within the specified
        > radius distance.

**Output Example:**

{

\"campaignId\": \"123456789\",

\"sourceType\": \"Radius\",

\"canonicalName\": \"Atlanta, Georgia, United States\",

\"city\": \"Atlanta\"

}

## **5. Normalization Layer**

**Purpose:\
** Unify all extracted city data into a consistent format for reliable
comparison.

**Key Operations:**

-   Lowercase normalization for city names (e.g., \"Marietta\" →
    > \"marietta\")

-   Trim whitespace and remove punctuation anomalies.

-   Deduplicate using composite key campaignId + \'\|\' +
    > city.toLowerCase().

-   Group results by campaign to prepare for comparison logic.

**Example Normalized Output:**

{

\"campaignId\": \"123456789\",

\"cities\": \[\"marietta\", \"kennesaw\", \"atlanta\"\]

}

## **6. Comparison Layer -- Targeted vs. Served**

**Purpose:\
** Cross-reference targeted locations against real ad delivery data to
identify geographic mismatches.

**Data Inputs:**

-   **Targeted Cities** -- Output from normalization layer.

-   **Served Cities** -- Pulled from the "Where Ads Showed" dataset
    > (Google Sheets tab All or Post back).

**Comparison Logic:**

-   Join datasets by campaignId.

-   Match city names by first token (before comma) to allow flexible
    > matching.

-   Flag all cities that appear in Served data but not in the Targeted
    > dataset.

**Example Output:**

{

\"campaignId\": \"123456789\",

\"outsideCities\": \[\"dallas\", \"houston\"\],

\"insideCities\": \[\"marietta\", \"kennesaw\"\]

}

## **7. Output Layer -- Reporting to Google Sheets**

**Purpose:\
** Write the final results into Google Sheets for review and archival.

**Tabs Used:**

  -----------------------------------------------------------------------
  **Tab**                 **Purpose**             **Behavior**
  ----------------------- ----------------------- -----------------------
  Post back               Intermediate cleaned    Fully overwritten each
                          dataset                 run

  To Be Removed           Final comparison output Lists all out-of-area
                                                  cities per campaign

  All                     Optional source tab for Serves as raw input for
                          "Where Ads Showed"      comparison
                          imports                 

  Campaign id             Static reference list   Read-only lookup
                          of included campaigns   
  -----------------------------------------------------------------------

Output Schema:

  -----------------------------------------------------------------------
  Column                              Description
  ----------------------------------- -----------------------------------
  Campaign ID                         Google Ads campaign identifier

  Outside Cities                      List of mismatched or out-of-area
                                      cities

  Date Flagged                        Date of workflow execution
  -----------------------------------------------------------------------

## **8. Data Integrity Measures**

-   Each dataset is fully rebuilt per run (no incremental state).

-   Comparison logic ensures 1:1 joins between targeted and served
    > campaigns.

-   City names normalized to prevent false mismatches due to
    > capitalization or punctuation.

-   Duplicates automatically removed through composite key
    > deduplication.

-   Google Sheet cleared and rewritten each execution to maintain report
    > freshness.

## **9. Data Flow Reliability Features**

-   **Retry Logic:** n8n's built-in retry system reattempts API calls
    > after transient failures.

-   **Graceful Failures:** Empty responses trigger null-safe
    > continuation, not crashes.

-   **Idempotency:** Each run clears previous data, ensuring no
    > duplicate rows.

-   **Structured Schema:** All outputs follow a predictable JSON
    > structure for debugging or downstream use.

## **10. Summary**

The *When and Where Ads Shown* data flow transforms raw, distributed
campaign data into actionable geographic insights.\
Through sequential API calls, normalization logic, and comparison
routines, it provides a transparent view of where ads are truly
appearing compared to their original targeting configuration.\
The design prioritizes data integrity, automation reliability, and human
readability in the final output.
