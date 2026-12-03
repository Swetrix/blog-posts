---
title: "Cloudflare Web Analytics: Features and Limits"
intro: "Learn what Cloudflare Web Analytics tracks, how to install it, and when campaign attribution, custom events, or conversion analysis call for a broader tool."
date: December 3, 2026
image: "https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/55d3e598-c2ab-47dd-a3ff-da9579c5bf66/0-8ff431c81e6c.webp"
hidden: false
author: "Andrii Romasiun"
twitter_handle: "andrii_rom"
rankpine_id: "55d3e598-c2ab-47dd-a3ff-da9579c5bf66"
---

Cloudflare Web Analytics is a free real-user monitoring service that tracks website traffic and browser performance with a lightweight JavaScript beacon. The beacon records page views and referral sources, while the browser Performance API supplies load-time metrics, meaning you can install it without proxying your site traffic through Cloudflare or changing any DNS settings. This client-side setup separates it from the network-level edge analytics Cloudflare provides for its proxy customers. The dashboard delivers a clean overview of visitor volumes and speed diagnostics. When your reporting requires UTM campaign attribution, custom conversion events, or multi-step funnels, a broader platform like Swetrix handles those missing pieces while maintaining a cookieless privacy model.

![A creator reviews a simple dashboard pairing referral traffic with real-user page speed, showing the two kinds of questions Cloudflare Web Analytics can answer.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/55d3e598-c2ab-47dd-a3ff-da9579c5bf66/1-df2b38422f99.webp)

## What Is Cloudflare Web Analytics?

As detailed in the [Cloudflare Web Analytics documentation](https://developers.cloudflare.com/web-analytics/about/?ref=hatchlit), Cloudflare Web Analytics is free and works without changing DNS or using Cloudflare's proxy. It helps site owners understand page performance and provides information about page views and visitors. To enable it, you need a Cloudflare account and a JavaScript snippet on your page; the snippet records page views and uses the browser Performance API to collect performance metrics.

Because the product focuses strictly on broad traffic patterns and page speed, it bypasses the complexity of a massive marketing suite. You receive a dashboard showing where visitors came from and how fast the page loaded for them. The tool does not build user profiles, track individuals across different domains, or stitch together long-term behavioral histories. This architecture makes it a straightforward option if you want to monitor general health and visibility rather than track detailed marketing campaigns.

## What Does Cloudflare Web Analytics Track?

Cloudflare combines information about incoming traffic with diagnostics about how real users experience page loads. The reporting interface splits these two functions, showing you who arrived alongside how the infrastructure handled their visit.

### Traffic Metrics and Dimensions

The primary traffic metrics are Visits and Page views. In this system, a visit triggers when a page view arrives from another website or a direct link, and one visit can include multiple page views as the person clicks through different pages on your site. 

If you are comparing platforms like GA4 to find a suitable setup, account for Google's session rules: the [GA4 session measurement documentation](https://developers.google.com/analytics/devguides/collection/ga4/sessions) says Google Analytics has a 30-minute default session timeout and defines an engaged session as one that lasts longer than 10 seconds, includes at least two page views, or triggers a key event.

The available traffic dimensions include the URL path, the referring site, the visitor's country, the device type, the browser, and the operating system. The dashboard displays the referrer host, such as a social media platform or a search engine. If you need the exact referrer path, you can query the GraphQL API to extract the full referring URL.

### Real-User Performance Metrics

The performance side of the dashboard reports on Core Web Vitals based on real-user measurements rather than lab simulations. You see Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS). These numbers reflect what your visitors experience on their specific devices and network connections.

LCP measures how long the browser takes to render the largest image or text block visible within the viewport. To evaluate overall responsiveness, INP tracks the latency before the browser renders a visual change after an interaction. Finally, CLS quantifies unexpected visual movement by scoring how much the layout shifts as assets load late.

Cloudflare expanded these diagnostics in October 2026. The dashboard now provides granular sub-part breakdowns for LCP and INP. For network diagnostics, you see separate timing for the TCP connection and the TLS handshake, which helps you pinpoint whether a slow page load stems from a heavy image or a sluggish SSL negotiation. These performance metrics help you troubleshoot application speed independently of search engine ranking positions.

![A developer adds an analytics beacon to a small website while two clear visual routes contrast manual script installation with automatic Cloudflare setup.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/55d3e598-c2ab-47dd-a3ff-da9579c5bf66/2-5eb0770fa3aa.webp)

## How Do You Set Up Cloudflare Web Analytics?

The installation path changes depending on whether your site already routes its traffic through Cloudflare servers. You can deploy the analytics beacon in three different ways, none of which require database modifications.

### For a Site Not Proxied Through Cloudflare

You can track any website regardless of its hosting provider or DNS configuration. Once you open the Cloudflare dashboard, navigate to the Web Analytics section and add your domain. The interface generates a short JavaScript snippet to paste into the HTML of your website, ideally right before the closing body tag. Placing the script low in the document prevents it from blocking the rendering of your main content, and the beacon begins sending data immediately upon deployment.

### For a Proxied Site

Sites already using Cloudflare for DNS and proxy services have a faster route. An automatic setup option in the dashboard allows you to click a single toggle, prompting the platform to inject the analytics JavaScript into your HTML as pages pass through the edge network. This means you do not need to edit your website's source code or push a new deployment to start seeing data.

### For Cloudflare Pages

If you host a static site or frontend application on Cloudflare Pages, the setup requires one click. Enabling the analytics feature in your Pages project settings instructs the platform to append the beacon to your site during the next build and deployment cycle. This lets you avoid managing environment variables or editing your site header manually.

If you implement strict security headers, you need to update your configurations to accommodate the beacon across any of these setup methods. A Content Security Policy restricts which external domains can execute scripts on your website, so you will need to permit scripts from the Cloudflare analytics domain. Failing to add `static.cloudflareinsights.com` to your `script-src` directive causes the browser to block the beacon entirely, leaving you with an empty dashboard.

## When Is Cloudflare Web Analytics Enough?

Cloudflare Web Analytics serves specific reporting requirements well. The product operates on all plans, and it provides a clear window into traffic volumes and real-user speed metrics. Bloggers and content creators often find this level of detail perfectly adequate. You can quickly check which articles receive the most visits, determine which social networks send the most referral traffic, and verify that pages load quickly for mobile users in different countries.

The tool offers a privacy-oriented approach by avoiding client-side identifiers and tracking cookies. This design appeals to site owners minimizing data collection. You receive actionable feedback on site performance and popular content without implementing heavy marketing tags.

However, referrer reporting only tells you the domain a visitor clicked from. Knowing that traffic arrived from a specific email provider is not the same as identifying the exact newsletter campaign that drove the click. Referrers give you the broad category, whereas dedicated marketing attribution requires exact parameters.

## What Are Cloudflare Web Analytics’ Limitations?

The boundary between a traffic overview and a product analytics suite becomes clear when you need to track specific user actions or marketing investments. Cloudflare documents several explicit limits to the Web Analytics feature set.

### Campaign and Conversion Blind Spots

Based on Cloudflare's 2026 documentation, the Web Analytics product does not support UTM parameters. The beacon drops query strings from the recorded URLs and offers no way to track custom events.

Without UTM parameter tracking, you cannot attribute visits to specific paid advertisements, email sequences, or partner links. The referrer host might show a social media platform, but you cannot separate an organic profile click from a paid ad click based on the referrer alone. The dashboard groups all traffic from that network under a single host, mixing your paid sponsorships with organic shares. This aggregated view prevents you from calculating the return on investment for individual marketing channels.

Similarly, the lack of custom events restricts conversion analysis. You can track a page view on a confirmation page, but you cannot log a button click, a form submission, or a video play. This limitation prevents you from building conversion funnels or measuring drop-off rates between a pricing page and a checkout button.

### Collection, Retention, and Privacy Caveats

Relying on a client-side script introduces data collection gaps. Privacy extensions and network-level ad blockers routinely intercept analytics beacons before they execute. The recorded numbers in your dashboard represent only the visitors whose browsers permitted the script to run. You will often see a discrepancy between these client-side figures and your server logs, which record every request regardless of browser extensions.

Data retention policies also force you to act on information quickly. Cloudflare stores unsampled beacon data for exactly seven days. Once that window closes, the platform aggregates the historical data down to roughly 10 percent of its original volume. You retain access to this aggregated view for six months, limiting your ability to run year-over-year comparisons or audit long-term seasonal trends.

Under UK PECR, omitting cookies does not by itself take a site outside the rules if it uses other storage or access technologies, because the [ICO guidance](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/what-are-storage-and-access-technologies/?search=iss) says PECR applies to technologies that store information on, or access information stored on, a user's device. PECR applies whether or not that information is personal, while the ICO's guidance, finalized in April 2026, says UK GDPR applies where personal data is involved, as set out in [its overview](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/about-this-guidance). So assess each technology against PECR's consent requirements and exceptions.

## When Should You Consider Swetrix Instead?

Use Cloudflare when basic page views and load times answer all your business questions. Evaluate Swetrix when your daily work requires campaign attribution, event-based goals, user journey mapping, or technical SEO data.

Swetrix functions as a robust cookieless tracking alternative when basic page views leave gaps in your reporting. The platform tracks user behavior, custom events, and marketing attribution without deploying tracking cookies or permanently storing raw IP addresses. This architecture allows you to gather detailed product analytics while keeping your infrastructure aligned with modern privacy expectations.

The differences become concrete when you compare the tools side by side:

| Feature | Cloudflare Web Analytics | Swetrix |
| :--- | :--- | :--- |
| **Traffic Metrics** | Visits, page views, real-user performance | Sessions, page views, unique visitors, bounce rate |
| **Campaign Attribution** | Referrer domains only | Full UTM parameter support and campaign tracking |
| **Conversion Analysis** | Not supported | Custom events, page-based goals, multi-step funnels |
| **User Troubleshooting** | Core Web Vitals and connection timing | Optional session replays and error monitoring |
| **Search Performance** | None | Google Search Console integration |

Campaign attribution works by design in Swetrix. Goals accept conditions based on campaigns, referrers, and UTM parameters. You can track custom events to measure exactly how visitors interact with your application; if a user clicks a pricing toggle, submits a contact form, or downloads a whitepaper, the platform logs that specific action. Combining these events into funnels visualizes the exact step where users abandon a conversion path, so identifying a high drop-off rate on a specific checkout field helps you fix the interface and recover lost revenue.

For complex troubleshooting, Swetrix provides optional session replays. This feature remains inactive by default and begins recording only when your application explicitly calls the initialization function. Replays capture the page state and user cursor movements, giving you a visual record of usability bugs. Because session replays can capture text inputs, you bear the responsibility of configuring masking rules to hide sensitive data, providing clear privacy notices, and establishing a legal basis for the recording.

Beyond behavioral data, Swetrix integrates directly with Google Search Console to surface your organic clicks, impressions, click-through rates, average positions, and top search queries. This integration lets you correlate your search visibility directly with website traffic. Swetrix also includes secondary technical features like an [AI search LLM crawlability checker](https://swetrix.com/tools/ai-search-llm-crawlability-checker), redirect validators, and server-side performance monitors.

Agencies and B2B companies often require analytics they can expose to their own clients. Swetrix supports [client-facing analytics portals](https://swetrix.com/blog/white-label-web-analytics-dashboard) and embedded reporting, allowing you to integrate these charts directly into your application's admin panel.

Choosing between the two depends on your reporting maturity. While a static blog evaluating server response times will thrive on Cloudflare, a business optimizing ad spend and user onboarding needs the event tracking and attribution that Swetrix provides.

---
Ready to track your marketing campaigns and build conversion funnels without relying on tracking cookies? Try [Swetrix](https://swetrix.com) for a privacy-first analytics dashboard that delivers detailed product insights.
