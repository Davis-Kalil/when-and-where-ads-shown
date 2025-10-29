\# Reliability -- When and Where Ads Shown Automation

\*\*Author:\*\* Davis Kalil

\*\*Last Updated:\*\* October 16, 2025

\-\--

\## 1. Overview

The \*\*When and Where Ads Shown\*\* automation was designed to operate
reliably in a live advertising data environment where API responses may
be delayed, incomplete, or inconsistent.

The system includes multiple safeguards to ensure that partial failures,
malformed data, or network interruptions do not disrupt the overall
workflow.

This document outlines the reliability design, error taxonomy, recovery
strategies, and idempotency model used in the automation.

\-\--

\## 2. Design Principles

\- \*\*Fail-Safe Operation:\*\* A single API or parsing error should
never halt the full workflow.

\- \*\*Transparency:\*\* Every data exception is logged and visible in
the output layer.

\- \*\*Recoverability:\*\* The workflow can restart from a clean state
on the next run without data duplication.

\- \*\*Resilience Over Speed:\*\* Accuracy and consistency take
precedence over execution time.

\- \*\*Self-Diagnosis:\*\* The workflow provides internal logs for
debugging malformed or missing data.

\-\--

\## 3. Error Taxonomy

\| \*\*Error Type\*\* \| \*\*Trigger Condition\*\* \| \*\*Handling
Behavior\*\* \| \*\*Output Action\*\* \|

\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \`NO_OUTPUT\` \| Upstream API returns no items or empty array \|
Workflow continues with empty dataset \| Logs null block and moves to
next phase \|

\| \`ZERO_RESULTS\` \| Google Maps Geocode returns valid call but no
location found \| Result is ignored \| Workflow continues \|

\| \`NO_JSON_BLOCK\` \| API returns data but not in expected JSON format
\| Skipped and logged as \`\_errorType: PARSE_ERROR\` \| Moves on with
default empty array \|

\| \`PARSE_ERROR\` \| Malformed response or unexpected key \| Node emits
debug message but workflow proceeds \| Affected row omitted from output
\|

\| \`BAD_CONTENT\` \| Data exists but contains missing or invalid fields
\| Replaced with placeholder values (e.g., "Unknown") \| Recorded in
debug logs \|

Each error type is captured in a hidden diagnostic field (\`\_status\`,
\`\_errorType\`, \`\_errorMessage\`) during execution for later review.

\-\--

\## 4. Error Handling Logic

1\. \*\*API Layer (Google Ads, Maps, and Places)\*\*

\- All HTTP requests include null checks before accessing nested keys.

\- When an empty or partial response is received, the node emits an
empty array rather than failing.

\- Rate-limit errors (HTTP 429) or transient network issues trigger
automatic retries via n8n's built-in retry mechanism.

2\. \*\*Data Parsing Layer\*\*

\- Code nodes use \`try/catch\` blocks to parse JSON safely.

\- If parsing fails, a default object is created to preserve workflow
continuity.

\- Invalid or undefined values are replaced with standardized
placeholders.

3\. \*\*Comparison Layer\*\*

\- When either the targeted or served city dataset is empty, the
workflow marks the comparison as "skipped" instead of throwing an error.

\- Missing city data results in a zero-length comparison output,
preventing mismatched indexing.

4\. \*\*Output Layer\*\*

\- The "Post back" and "To Be Removed" sheets are always cleared before
writing new data.

\- This ensures that any previous corrupted or partial outputs do not
carry over to the next execution.

\-\--

\## 5. Debug Logging

\*\*Debug Fields:\*\*

\- \`\_status\` -- Indicates whether a data item was processed
successfully ("ok") or failed ("error").

\- \`\_errorType\` -- Categorizes the failure (e.g., \`ZERO_RESULTS\`,
\`PARSE_ERROR\`).

\- \`\_errorMessage\` -- Captures raw API or parsing error messages.

\*\*Debug Sheets (Optional):\*\*

\- A "Debug Logs" tab can be added to the Google Sheet to collect all
records where \`\_status = error\`.

\- This provides transparency during testing and validation phases.

\-\--

\## 6. Idempotent Execution Model

To ensure safe repeated execution, the automation follows an
\*\*idempotent\*\* design pattern.

\| \*\*Aspect\*\* \| \*\*Implementation\*\* \|

\|\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|

\| \*\*State Management\*\* \| The workflow does not rely on persistent
state; each run begins from a clean dataset. \|

\| \*\*Output Consistency\*\* \| Target sheets (\`Post back\` and \`To
Be Removed\`) are cleared before writing new results. \|

\| \*\*Duplication Prevention\*\* \| A unique composite key
\`campaignId + \'\|\' + city.toLowerCase()\` prevents duplicate entries.
\|

\| \*\*Safe Restarts\*\* \| In case of network or API failure, the next
scheduled run resumes normally with no manual resets required. \|

\-\--

\## 7. Recovery Strategy

\| \*\*Failure Type\*\* \| \*\*Recovery Behavior\*\* \|

\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\--\|

\| Google Ads API Unavailable \| Workflow retries request after delay;
if repeated failures, skips campaign but logs event. \|

\| Maps/Places Timeout \| Skips affected radius campaign and continues
processing other records. \|

\| Google Sheets Write Failure \| Workflow retries once; if
unsuccessful, appends data to a local n8n execution log. \|

\| Data Parsing Error \| Default empty object returned to prevent crash;
error message stored for review. \|

If any critical node repeatedly fails across multiple executions, an
alert can be configured (via Slack or email) to notify the operator.

\-\--

\## 8. Testing and Validation

The workflow underwent multiple dry runs using anonymized data to
validate reliability across scenarios:

\- \*\*Empty API Response:\*\* Verified graceful continuation without
null-pointer errors.

\- \*\*Malformed JSON:\*\* Confirmed fallback to default object
creation.

\- \*\*Partial Campaign Failures:\*\* Ensured unaffected campaigns
completed successfully.

\- \*\*Repeated Executions:\*\* Confirmed idempotency by comparing
identical runs with no duplicate outputs.

\-\--

\## 9. Reliability Summary

\- Designed for continuous daily operation under varying data quality
conditions.

\- Automatically skips or isolates errors without disrupting valid data
processing.

\- Maintains output integrity through consistent overwrites and
deduplication.

\- Fully recoverable with zero manual intervention required between
runs.

\-\--

\## 10. Future Reliability Enhancements

\- Integrate Slack alerting for critical node failures.

\- Implement caching for recurring API lookups to reduce rate-limit
errors.

\- Add centralized error dashboard in Google Sheets or BigQuery.

\- Introduce multi-threaded batching for parallel API requests.

\-\--

\## 11. Conclusion

The reliability model ensures that the \*When and Where Ads Shown\*
workflow operates safely and consistently in a production environment.

Even when APIs return partial or malformed responses, the system
maintains data accuracy, prevents crashes, and provides full
transparency for debugging and review.
