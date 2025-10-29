**Case Study: When and Where Ads Shown --- Campaign Geo Transparency
Automation**

*Developed by Davis Kalil, Google Ads Automation at Voolt Technologies*

### **Context**

In local service advertising, precise location targeting is critical.
Many Google Ads campaigns---especially those using County, DMA, or
Radius targeting---were found to serve impressions outside their
intended service areas. This misalignment increased costs and reduced
lead quality, yet Google Ads provided no native, automated way to detect
these geographic mismatches.

The *When and Where Ads Shown* automation was created to solve this gap.
It continuously compares where ads were intended to run versus where
they actually appeared, allowing advertisers to correct mis-targeted
campaigns quickly and protect their budget.

### **Problem**

Manual reviews of "Where Ads Showed" reports were time-consuming and
prone to error.\
Account managers often relied on sampling or assumptions to assess geo
accuracy.\
As a result:

-   Ads occasionally reached cities outside a company's service area.

-   Wasted impressions inflated acquisition costs.

-   Geographic insights were fragmented across multiple reports and
    > dashboards.

A fully automated verification and reporting process was needed to
ensure geographic alignment across all active campaigns.

### **Solution Overview**

The *When and Where Ads Shown* workflow automates end-to-end geographic
verification using n8n, the Google Ads API, the Google Maps API, and
Google Sheets.

**Process Summary**

1.  Campaign Data Retrieval -- Pulls campaign criteria (County, DMA,
    > Radius) using GAQL queries from the Google Ads API.

2.  Geo Expansion -- Resolves each targeting type to canonical location
    > names using GeoTarget Constants and Maps data.

3.  City Extraction -- Converts radius coordinates into nearby city
    > names through the Google Maps Places API.

4.  Comparison -- Compares the list of targeted cities to the cities
    > where ads were actually shown (from a daily "Where Ads Showed"
    > export).

5.  Reporting -- Logs any out-of-area cities to Google Sheets for quick
    > review and tracking.

The result is a daily, automated "geo sanity check" that runs
independently of manual campaign audits.

### **Visuals**

**Workflow Diagram\
** File: /assets/flow-diagram.svg\
This diagram illustrates the five core phases of the automation:

1.  Campaign Fetch

2.  Geo Expansion

3.  City Extraction

4.  Comparison

5.  Output

**Sample Google Sheets Tabs (Mock Data)**

-   **Campaign id** -- List of campaign IDs included in the daily audit
    > (e.g., Campaign ID column).

-   **All** -- Raw campaign targeting data retrieved from GAQL queries
    > (e.g., Campaign ID, City, Cost, Conversions, Currency).

-   **Post back** -- Clean filtered data used for comparison (e.g.,
    > Campaign ID, City (User Location), Cost, Conversions, Currency).

-   **To Be Removed** -- Final mismatch log showing ads served outside
    > target zones (e.g., Campaign ID, Outside Cities, Date Flagged).

All sample data has been anonymized and structured for demonstration
purposes.

### **Estimated Results**

Although the workflow was not deployed to live client accounts, internal
testing and dry runs using anonymized data indicated:

-   Approximately 20--30% of impressions were served outside the
    > intended service radius.

-   Automated reporting reduced manual auditing time from several hours
    > per account to less than 10 minutes per run.

-   Accuracy of location-based reporting increased due to consistent
    > cross-checking between campaign and impression data.

These numbers are estimates based on controlled test data and early
trial runs.\
A full production rollout is expected to confirm these findings under
live campaign conditions.

### **Impact**

This automation provides:

-   A clear, daily view of where ads were actually shown.

-   Actionable insights for adjusting and tightening location targeting.

-   Consistency and transparency across multiple campaigns.

-   A scalable foundation for future geographic performance diagnostics.

Operationally, it transforms geo-validation from a manual process into
an automated, auditable workflow that runs quietly in the background.

**Technical Summary**

  -----------------------------------------------------------------------
  **Component**                       **Purpose**
  ----------------------------------- -----------------------------------
  Google ads API                      Retrieves campaign location

  Google Maps Geocode API             Converts coordinates to readable
                                      locations

  Google PLaces API                   Identifies nearby cities within
                                      radius targets

  Google Sheets API                   Stores and logs daily reports

  n8n                                 Handles orchestration and
                                      automation logic

  JavaScript (Code nodes)             Performs normalization, filtering,
                                      and data joins
  -----------------------------------------------------------------------

Each node in the workflow is modular, allowing easy replacement or
extension---for example, adding Slack alerts or BigQuery integration.

### **Outcome and Status**

The system was successfully tested end-to-end using controlled input
data.\
All logic branches (County, DMA, Radius) returned valid results, and the
final comparison reports matched manual audit checks.\
With real production accounts integrated, the workflow is considered
deployment-ready.

**Next Steps**

Integrate Slack notifications for flagged campaigns.

Implement caching and batching to reduce API calls.

Expand coverage to include regional performance metrics.

Connect to BigQuery for historical geographic analysis.

**Version Information**

Version: 1.0.0\
Last Updated: October 16, 2025\
Author: Davis Kalil\
Built with: n8n 1.113+, Google Ads API v20, Google Maps API v1

**Notes**

This version of the workflow was developed as part of professional work
at Voolt Technologies.\
All proprietary or client-specific data has been removed.\
The documentation and mock data are presented here for portfolio and
demonstration purposes only.
