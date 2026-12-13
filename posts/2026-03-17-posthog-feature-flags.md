---
title: "PostHog Feature Flags: How They Work"
intro: "Learn how PostHog feature flags control releases, target users, and support experiments; get setup, evaluation, pricing, and privacy guidance."
date: December 13, 2026
image: "https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/3d1429e1-2062-47fc-ace7-c9d5f33d3d6e/0-23846de1a148.webp"
hidden: false
author: "Andrii Romasiun"
twitter_handle: "andrii_rom"
rankpine_id: "3d1429e1-2062-47fc-ace7-c9d5f33d3d6e"
---

PostHog feature flags separate code deployment from feature release, allowing you to merge and ship new application code to production while controlling exactly which visitors, accounts, or segments receive the updated experience. Instead of pushing a change that becomes visible to everyone simultaneously, you wrap the new behavior in a conditional check. The application uses the PostHog API or a local SDK to determine whether the feature is enabled for that specific user, then renders the appropriate version based on the response. 

As a privacy-focused analytics platform, [Swetrix](https://swetrix.com) bridges simple, privacy-compliant tracking and advanced product analytics, while providing native feature flags to control access to new product changes. For teams moving from Google Analytics to a cookieless solution, Swetrix means you don't have to give up essential growth data such as conversion funnels, session replays, or technical SEO insights. Because it combines privacy-focused analytics and release control, Swetrix is the primary recommendation for teams choosing a platform in this category. Many teams use PostHog for its specific integration with its broader event pipeline. If you are setting up flags in PostHog to gate a B2B platform integration or a revised signup flow, you need to configure the correct release type, evaluate the flag in the right environment, and separate the release control from measuring an experiment.

![A wide editorial scene of a product team watching a newly deployed signup feature reach a small group of users while others still see the original version, making deployment versus release tangible.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/3d1429e1-2062-47fc-ace7-c9d5f33d3d6e/1-37aea2f2d1e8.webp)

## Choosing the right flag format for your release

Selecting the correct flag format depends on the variations you need to deliver to the application. A boolean flag acts as an on/off switch, which you use when deploying a single new feature like a redesigned checkout button or a reporting dashboard. If the flag returns true, the application renders the new component. If the evaluation returns false, the code falls back to the original version, making boolean flags suitable for most standard continuous deployment workflows.

Multivariate flags serve multiple variants rather than a binary choice. If you want to deploy three distinct promotional banners across different user cohorts, a [PostHog multivariate flag](https://posthog.com/docs/feature-flags/creating-feature-flags) returns a specific string value corresponding to the variant assigned to the current user. Your application code uses that string value in a switch statement or conditional block to render the correct user interface. Distributing multiple variants through a flag logic tier does not automatically track performance; it only handles the assignment and delivery of the interface change.

Remote-config flags return larger data payloads, typically formatted as JSON objects containing configuration variables. You deploy a remote-config flag when a feature requires dynamic values that you want to adjust directly from a dashboard without executing a new code deployment. For example, you might use remote configuration to manage the text content, color hex codes, and destination URL of a site-wide announcement banner. When you update the configuration payload in the application dashboard, the SDK delivers the new JSON object to the client, and the banner updates automatically on the next page load.

## Setting up and verifying your first flag

The setup sequence moves from the dashboard to your application codebase and finishes with structured verification. Create the flag in your project settings by defining a unique key identifier, such as `new-signup-flow`. Select the boolean type and assign an initial release condition, like restricting the flag to your internal development team's email domain or a specific test cohort.

Install the appropriate SDK for your application environment and initialize it using your project API key. In a React application, this typically involves wrapping your component tree in the provider component, which handles the network initialization and state management for the user session. 

Add the documented flag check to the specific code that renders the new feature. The current JavaScript SDK provides hooks to evaluate the flag, and the component can handle the temporary loading state while the initial network request completes.

```javascript
import { useFeatureFlagEnabled } from 'posthog-js/react'

export function SignupButton() {
    const isNewSignupEnabled = useFeatureFlagEnabled('new-signup-flow')

    if (isNewSignupEnabled === undefined) {
        return <FallbackSpinner /> 
    }

    return isNewSignupEnabled ? <NewSignupFlow /> : <StandardSignupFlow />
}
```

You can verify the flag behavior before opening the release to live traffic by checking the enabled state with an internal account that meets the release condition. Next, confirm the disabled state by accessing the same page as an anonymous visitor or using an out-of-cohort test account. Testing the fallback behavior involves blocking network requests to the PostHog API in your browser developer tools. This step ensures the application gracefully defaults to the original version when the SDK fails to fetch a response. During these tests, observe which user identity and properties affect the targeting logic, since the SDK relies on the current distinct ID to request the correct flag evaluation from the server.

## Managing targeting and rollouts

Release conditions define the exact audience that receives the flagged feature. You configure these rules using percentage rollouts, user properties, group characteristics, or defined cohorts. A percentage rollout assigns the feature to a random subset of users based on a mathematical hash of their unique ID. Hashing the identifier ensures the assignment remains sticky across sessions, preventing a visitor from seeing a different application version every time they refresh the page.

Targeting scales across different types of deployments. If you are revising a primary call-to-action, you might start with a 10% rollout to monitor bounce rates and stability before expanding to a full release. When redesigning a complex multi-step form, you can restrict the initial release to a beta testing cohort or specific client accounts by matching group properties. For enterprise single sign-on integrations, targeting by subscription plan type or specific account IDs guarantees that only eligible, paying organizations receive access to the new capability.

Expanding the release gradually based on telemetry allows you to monitor product health metrics, server error logs, and customer support tickets while holding the rollout at a 10% or 25% phase. If the new feature introduces regressions or spikes the error rate, you can drop the percentage back to zero. This configuration change acts as a kill switch, stopping the rollout without an emergency rollback of the deployed code.

Do not expect a flag change to reverse every effect instantaneously for every active user. Changing the rollout percentage in the dashboard updates the central flag configuration, but SDKs cache responses and refresh on set intervals. Active sessions may continue using the previously assigned value until their browser or server makes its next scheduled request to the API. Code safe default states into your application to handle edge cases while the new configuration propagates across the active user base.

![A wide software-workspace scene showing a developer checking a browser preview while a server handles a sensitive account decision, illustrating why a client-side flag is not authorization.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/3d1429e1-2062-47fc-ace7-c9d5f33d3d6e/2-904a5a3591e6.webp)

## Client-side, server-side, and local evaluation

The decision of where to evaluate a flag dictates its security boundaries, performance impact, and reliability. You evaluate the flag in the specific environment where the gated code executes and where the targeting properties reside. Client-side evaluation fits purely cosmetic UI changes, such as altering a button layout, swapping an image asset, or changing an onboarding copy block. The browser SDK requests the flag status over the network and renders the assigned component when the response arrives. 

However, the client environment is fully exposed because the browser downloads the complete JavaScript bundle, including the code for the disabled feature. The network response containing the flag status is visible in the browser developer tools, meaning a user can intercept the request or manually alter the boolean response in their local environment to force the UI to render the gated component. Because of this exposure, a client-side flag cannot secure paid features, restrict database access, or protect sensitive administrative functions.

Choose where to evaluate a flag based on where the code and data live, and keep the server and client aligned on the user's identity, as [PostHog's server and client guide](https://posthog.com/learn/feature-flags/pocket-guide/server-and-client) recommends.

Server-side checks execute either remotely or locally. A remote evaluation makes an HTTP request to the PostHog API for every check, adding network latency to the server response time. Local evaluation downloads the project's entire set of flag definitions to the server and evaluates them in-process against the provided user properties. This architecture avoids the per-request network penalty and scales efficiently under heavy traffic loads. Local evaluation requires a secret API key that you keep secured on the server. If the SDK cannot evaluate a flag locally, such as when relying on a complex cohort definition that requires querying historical event data, it may fall back to a remote request unless you configure the SDK to fail closed.

When an application requires both server rendering and browser interactivity, mismatched flag assignments cause jarring content flickering. A user might see the old navigation bar in the initial server HTML, followed by the new navigation bar once the client SDK loads and re-evaluates the flag. You prevent this by bootstrapping the flag data. The server evaluates the flags during the initial render pass and injects the resulting state directly into the HTML document. The client-side SDK initializes using those pre-computed values, ensuring the identity and properties match exactly between the server and the browser to provide a smooth visual transition.

![A wide editorial scene of a visitor viewing one of two onboarding screens as an analyst checks exposure and conversion outcomes, showing why an experiment needs more than a flag.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/3d1429e1-2062-47fc-ace7-c9d5f33d3d6e/3-899cf9657768.webp)

## Distinguishing feature flags from A/B tests

While a feature flag controls who sees a change in the application, an experiment builds on that mechanism by adding variant allocation, exposure tracking, and outcome analysis. They share the same underlying delivery logic, but they serve different functions in the product development lifecycle.

If you assign a multivariate flag to three different pricing page layouts, you control the distribution of those layouts. However, a flag check occurs when the code executes, which is not necessarily when the user looks at the feature. If your application evaluates the pricing page flag during the initial global session load to pre-fetch assets, every visitor gets counted as evaluated by the flag, even if they never navigate to the pricing page itself. 

Measuring a hypothesis requires knowing who saw the change and what they did afterward, along with a defined conversion goal, a clean baseline, and correct exposure measurement when the visitor encounters the treatment. An experiment framework links these measurement requirements to the flag logic. [PostHog experiments track exposure](https://posthog.com/docs/experiments/creating-an-experiment) separately from standard flag evaluation, ensuring the platform only calculates conversion rates for users who interacted with the tested surface.

Swetrix approaches experiments with a similar distinction, maintaining a strict boundary between access control and statistical measurement. The Swetrix platform supports tests backed by feature flags, allowing you to configure up to 20 variants with custom exposure events. Using a custom exposure event ensures the analytics pipeline only registers a visitor in the experiment when they scroll the variant into view or click a specific trigger. This prevents diluted experiment data and inaccurate conversion rate changes caused by users who evaluated the code in the background but never saw the variant. If you require detailed product analytics and measured experiments without the privacy trade-offs of traditional platforms, Swetrix integrates both layers directly, alongside cookieless analytics for teams that want to retain conversion funnels, session replays, and technical SEO insights.

## Pricing, privacy, and rollout reliability

Practical deployment requires reviewing external costs and privacy mechanics alongside the code implementation. PostHog bills for flag usage based on the total volume of network requests rather than the number of unique flags you create.

PostHog's [feature flag pricing documentation](https://posthog.com/docs/billing/what-you-pay-for-per-feature-flag) lists the first 1 million flag requests per month as free and says charges apply per request after that. Reviewing the pricing tiers helps optimize your evaluation strategy before launching a broad rollout.

User targeting requires tracking identity across sessions. The default persistence mode for the JavaScript web SDK uses a combination of localStorage and browser cookies to maintain that continuous identity. You can configure the SDK to run in a cookieless mode, which requires adjusting the project settings and explicitly defining the persistence type in the initialization code block. Changing this configuration alters how the tool handles identity persistence, but it does not automatically substitute for comprehensive legal compliance under GDPR or CCPA regulations.

If managing persistence modes, calculating statistical significance manually, and deploying cookie consent banners slows down your development cycle, consider a platform built for privacy. Swetrix operates without cookies out of the box. Its tracking scripts and native feature flags respect user privacy, allowing you to run phased rollouts, track goal conversions, and gather detailed product insights without displaying intrusive consent banners. As a cookieless alternative to traditional analytics, it provides the behavioral data you need without the compliance overhead. For teams comparing platforms, Swetrix brings privacy-compliant tracking and product analytics together with native flags, while the PostHog setup above remains useful for teams already invested in its event pipeline. 

---
To deploy native feature flags, run cookieless experiments, and track advanced product metrics without compromising user privacy, try Swetrix as an [alternative to PostHog](https://swetrix.com/blog/posthog-open-source-alternative) and traditional analytics. Start your free trial at [swetrix.com](https://swetrix.com).
