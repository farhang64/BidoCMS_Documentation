# BidoCMS Privacy Policy

**Effective December 11, 2026**

Bidotech Group Inc. operates bidocms.com and provides BidoCMS and its hosted Google integrations. This policy explains how we handle personal information on the BidoCMS website, in the services we operate, and when an installation uses our Google integration service. If another organization operates your BidoCMS installation, that organization is responsible for the website, accounts, content, integrations and backups it controls. Contact that organization about data in its installation. Bidotech remains responsible for processing it performs through its own services.

## Website visits and communications

When your browser connects to the website, the hosting and network services receive information needed to respond and protect the site, such as IP address, requested URL, request time and browser information. BidoCMS may use a country signal and browser language to suggest a language. Your browser stores the language you choose. You can clear this preference in your browser's site data settings.

If you contact Bidotech or use the demo booking link, we use the information you supply, such as your name, email address, organization, message and meeting preferences, to respond and arrange the meeting. The booking page is on [Bidotech's website](https://bidotech.com/free-consultation). See [Bidotech's website privacy policy](https://bidotech.com/privacy-policy) for that website's practices.

## CMS accounts and content

An installation can store account details, roles and permissions, sign-in and security records, page and media content, form submissions, and operational records needed to run that installation. The operator configures which features it uses and what its website collects. CMS session cookies keep signed-in sessions working. Administrators can control what authorized users see or manage. Published content is available to the public.

If an operator enables email delivery, a connected provider can receive the sender, recipient, subject, message and any attachments needed to deliver mail. If an operator enables an AI or other third-party integration, the provider can receive the content and settings needed to carry out the action selected in that installation. Such providers have their own data practices. The Google reporting integrations described below are distinct from any analytics tags an operator adds to its public website.

## Google Search Console

BidoCMS requests the read-only Search Console scope, `https://www.googleapis.com/auth/webmasters.readonly`. Google returns the Search Console property URL or domain and access level so BidoCMS can identify access for the installation's site.

BidoCMS uses Search Console data to show page and site search reports, including dates, search queries, page URLs, country, device, search appearance, clicks, impressions, click-through rate and average position. Discover reports show the metrics Google makes available for the site. Page URLs can include query strings. The Search Engines workspace can also show URL Inspection results, including Google’s saved crawl, indexing, canonical, robots and eligibility information, where available. Google decides which results and search queries its API returns.

To connect, open **Settings → Search Console → Connect Search Console** in BidoCMS and choose the Google account that has access to the site's property. Review the Google consent screen and grant access. Check the property and access shown in BidoCMS. Use **Check access** if you need to confirm the connection again. BidoCMS receives the authorization through Google OAuth, and you enter your Google credentials on Google's own sign-in screen.

The installation retains collected Search Console reports and URL Inspection history to provide historical charts, archive coverage and prior results. These records can remain after the original dates fall outside Google's reporting window. Access to an archive depends on a verified connection with a matching property and access scope.

## Google Analytics 4

BidoCMS requests the read-only Google Analytics scope, `https://www.googleapis.com/auth/analytics.readonly`. The Analytics Admin and Data APIs provide the property and web stream identifiers and labels used to connect the site, along with reports for the authorized property and stream.

The panel can display aggregated traffic and activity, such as views, users, sessions, engagement, events, key events and revenue where available. Reports can include breakdowns by date, source and channel, country or city, device or browser, event name and page path or query string. Where available, recent aggregate activity may appear on the dashboard. BidoCMS uses the reports to display and compare site and page performance. The reporting connection does not install an Analytics tag or create events on your public website.

To connect, open **Settings → Analytics → Connect Google Analytics**, choose a Google account that has access to the GA4 property, and approve the requested access on Google's consent screen. Choose the matching property or stream if prompted. You can use **Check access** to verify the connection later. BidoCMS caches report responses for a short time to display reports efficiently. The current cache normally expires after 15 minutes for historical reports and 60 seconds for realtime reports.

## Other Google services

**Page Performance** can send a published page URL and the selected mobile or desktop strategy to Google's PageSpeed Insights and Chrome UX Report services. BidoCMS shows Lighthouse audit results and available aggregated Chrome experience metrics. It can retain measurement history in the installation. These checks use service credentials and are independent of the Google Search Console and Analytics account connections.

**Google Business Profile**, when enabled, uses a separate connection and permission. It can retrieve and, at the user's direction, manage business information, media, posts and review replies. The [Google Business Profile privacy policy](https://social.bidocms.com/privacy/google-business) describes the separate scope, operation, disconnection and deletion process.

## Storage, sharing and Google Limited Use

The BidoCMS Google service passes the installation and report information needed to process authorization and requests between that installation and Google. The installation stores its OAuth connection and report data in its own database. The gateway handles Google requests and does not maintain a separate central reporting archive. OAuth grants and Google report payloads are stored in encrypted form where the integration persists them. The CMS uses permissions and site boundaries to restrict access to connection settings and reports.

An installation administrator can grant an installed Agent access to saved Search Console reports or selected Business Profile data. If the Agent also has permission to call an AI provider or an external service, a user-directed run can send data to that configured provider and retain results in the installation or in exports. Review the Agent, its permissions and the destination before authorizing a workflow that uses Google data. The Google Limited Use requirements apply to that use.

Google data is used to provide the integrations described here. We do not sell it or use it for advertising, unrelated profiling or training AI models. We share it with Google and with providers only as needed to operate the authorized functionality, maintain security, or comply with legal obligations, subject to applicable Google restrictions. Authorized personnel may access Google data only where permitted by Google's Limited Use requirements, for example to investigate a security issue or provide support with the user's agreement. Hosting and service providers may process information outside Québec or the user's jurisdiction, depending on the installation and providers configured.

BidoCMS's use and transfer of information received from Google APIs to any other app will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Disconnect Google and delete retained data

1. **Search Console.** In **Settings → Search Console**, choose **Disconnect**. BidoCMS removes the locally stored Google authorization and pending sign-in attempts, stops collecting reports through that connection and hides the archive. Historical reports and URL Inspection records remain in the installation. Reconnecting with matching verified access may make them available again.
2. **Google Analytics.** In **Settings → Analytics**, choose **Disconnect**. BidoCMS removes the local authorization and clears its cached Analytics reports and pending sign-in attempts. This does not remove a Search Console connection or the separate Page Performance history.
3. **Google Account access.** To revoke the app's access on Google's side, go to [Google Account third-party connections](https://myaccount.google.com/connections), find the relevant BidoCMS app and remove its access. If the same Google account and app are used for other installations, those connections may also be affected. Disconnecting in BidoCMS or revoking a connection in Google does not delete the source data in your Google properties.
4. **Retained data.** To request deletion of a retained Search Console archive, URL Inspection records, Page Performance history or other data held by the installation, contact the installation operator. For an installation operated by Bidotech, contact the Privacy Officer below. Include the website URL, the connected property if known and the categories of data to delete. We may verify your identity and authority before acting on the request. Please do not send Google passwords or authorization tokens.

Backups can retain copies until they expire or are removed under the operator's backup policy. A report exported to a file remains with the recipient until they delete it. Data that must be retained for legal, security or recovery purposes is handled according to those requirements. Other operational and support records are kept for the time needed for their purpose and applicable obligations.

## Your choices and privacy requests

You can ask for access to or correction of your personal information, withdraw consent where relevant, or request deletion where applicable. For a website run by another organization, contact that organization about its data. For bidocms.com or a service operated by Bidotech, contact the Privacy Officer at Bidotech Group Inc. at [info@bidotech.com](mailto:info@bidotech.com). You can also use this address to ask about retention, service providers or where data is processed, or to make a privacy complaint.

## Updates to this policy

We publish changes here with a revised effective date. If our planned use of Google data changes, we will update the applicable disclosure and obtain further consent where Google requires it before using data for the new purpose.
