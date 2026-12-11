# Measure a page with CrUX and Lighthouse

Open **Pages → selected page → selected language → Page Performance** to measure a published page's speed, accessibility and other quality signals. The view keeps separate mobile and desktop results and shows how measurements change over time.

## Check a published URL

1. Select the language you want to measure and verify the public URL in the report.
2. Choose **Check now** to queue eligible checks. If the language does not yet have a published public URL, publish it first.
3. Choose **Mobile** or **Desktop** to view that device's results. A check can succeed for one provider while the other is still pending or lacks available data.
4. Read the source, measurement date and URL before comparing results. A saved measurement for a previous address describes that earlier address.

Your role needs **Pages → Page Performance** and access to the page. Collection requires the performance service to be configured and is subject to available service and provider quotas.

## Read the field and lab results

| Source | What it measures |
| --- | --- |
| **CrUX** | Real-world Chrome user experience where the URL has sufficient public data. Use its collection period and available Core Web Vitals, such as LCP, INP and CLS. |
| **Lighthouse** | A controlled test of the public URL for the selected device. Review the test's performance, accessibility, best practices and SEO scores. A single lab run can vary with network and server conditions. |

A missing CrUX result can mean that Google has not collected enough eligible visits for the page. You can still review Lighthouse results when a lab measurement is available. These checks are separate from Search Console indexing and GA4 traffic reports.

## Compare saved measurements and open audit details

In **Measurement history**, select one or more metric series. Select a date on the chart to read the available results from that measurement. With the chart focused, the arrow keys move between dates and Enter selects a result. Select **Latest result** to return to the newest available measurement.

Open a Lighthouse category to see the saved audit findings for the selected measurement. Expand a finding to review its status, explanation and available estimates. Older measurements may not include saved audit details. Run **Check now** to collect a fresh result.

[Compare Google reporting views](analytics-compare-google-reports.md) · [Read Google's indexing status](tools-page-search-engines.md)
