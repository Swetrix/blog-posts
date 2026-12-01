---
title: "Configure Multiple Reverse Proxies in Caddy"
intro: "Learn how to route multiple domains and apps with Caddy, split traffic by URL path, balance upstreams, and verify Docker and HTTPS setup."
date: December 1, 2026
image: "https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/4847a4eb-83ba-44c3-9176-04ec882dd5ff/0-110336fae6e1.webp"
hidden: false
author: "Andrii Romasiun"
twitter_handle: "andrii_rom"
rankpine_id: "4847a4eb-83ba-44c3-9176-04ec882dd5ff"
---

A single Caddy gateway can route public traffic to several distinct applications. You can configure host-based routing for separate domains, path-based routing to split traffic across different backend services, and upstream pools to balance requests across multiple replicas. Managing these distinct workloads from a single configuration file keeps your deployment clean, reduces memory overhead compared to running multiple web server daemons, and consolidates your network perimeter under one reliable entry point.

Before modifying your configuration, ensure you have control over your domain name DNS records. Your backend services need to be running and reachable from the server hosting Caddy, and your firewall rules require incoming connections allowed on ports 80 and 443. If your services run inside isolated virtual networks or separate physical servers, verify that the host machine can establish TCP handshakes with each internal target IP address and port before putting Caddy in front of them.

Setting up a proxy establishes your routing layer, while measurement and analytics happen separately after the traffic successfully reaches the destination application. For example, Swetrix operates as a privacy-first measurement tool inside your application. It tracks traffic and product journeys without interfering with the Caddy routing configuration that sits in front of it. While Caddy handles TLS handshakes, connection multiplexing, and request forwarding, application-level tools record how visitors interact with your pages once those requests arrive.

## Step 1: Choose the Routing Pattern

A single Caddyfile accommodates multiple routing strategies simultaneously. Before writing configuration directives, define the relationship between the incoming URL and the destination application. A Caddy setup with multiple reverse proxies typically follows one of three architectural patterns.

| Routing Goal | URL Structure | Caddyfile Approach |
| :--- | :--- | :--- |
| Independent apps | `shop.example.com` and `blog.example.com` | Separate site blocks |
| Microservices | `example.com/api/` and `example.com/` | `handle` and `handle_path` directives |
| Application scaling | `example.com` to app replica 1 and 2 | Multiple upstreams in one `reverse_proxy` |

Caddy evaluates incoming requests against the defined site blocks. When a request matches more than one potential address, the proxy [selects the most specific matching address](https://caddyserver.com/docs/caddyfile/concepts) rather than cascading through blocks top to bottom. This means a request for `api.example.com` routes to a dedicated block for that subdomain, bypassing a wildcard block for `*.example.com`.

Selecting between subdomains and subpaths involves practical architectural trade-offs. Using dedicated subdomains gives each application a separate origin, which can help isolate host-only cookies and keep CORS and content security policies separate. This separation can reduce the risk of authentication token leakage across distinct services. Conversely, routing multiple applications by path keeps them on a single origin and avoids cross-origin preflight requests, but it requires backend applications to tolerate path prefixes or URL rewriting. 

Upstream pools solve a different operational challenge entirely. Instead of separating different business domains or service boundaries, an upstream pool targets scalability and high availability. You route one public address to multiple identical backend processes, giving your system the ability to absorb larger traffic spikes and tolerate individual process crashes without returning errors to end users. Identify your hostnames, note any specific path prefixes your apps require, and map out the internal IP addresses or container names the proxy needs to reach.

![For the routing-pattern section, show one Caddy gateway directing requests along distinct paths to separate apps, with visual cues for host-based and path-based routing and no text.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/4847a4eb-83ba-44c3-9176-04ec882dd5ff/1-19b750cfa5b6.webp)

## Step 2: Add the Matching Route to the Caddyfile

Every configuration below relies on the `reverse_proxy` directive. The surrounding syntax changes depending on whether requests are matched by hostname, URL path, or backend pool. Choose the pattern that fits your specific application architecture, or combine them across multiple blocks when managing a complex deployment.

### Route Separate Domains or Subdomains

Routing independent applications requires distinct site blocks. Each domain receives its own configuration grouping, which isolates the proxy rules for that application. This separation allows you to apply unique headers, access rules, and upstream targets to each site without leaking settings to your other services.

Open your Caddyfile and define a block for each domain:

```caddyfile
blog.example.com {
    reverse_proxy blog:3000
}

shop.example.com {
    reverse_proxy shop:8080
}

api.example.com {
    reverse_proxy api:9000
}
```

The domain names act as the site addresses, and the values following `reverse_proxy` serve as the upstream destinations. Replace these placeholders with your actual backend addresses. If you run the gateway directly on a host machine, point the upstreams to the relevant loopback address and port, such as `127.0.0.1:3000`. Alternatively, when deploying inside a shared container network, use the internal service names.

Because Caddy evaluates blocks independently, each domain automatically triggers its own automated certificate order. The proxy tracks certificate renewal dates for `blog.example.com`, `shop.example.com`, and `api.example.com` separately in its local data storage. If one upstream service stops running or experiences an internal crash, the proxy continues serving valid TLS certificates and proxying traffic for the remaining functional domains without disruption.

When managing numerous subdomains with identical transport requirements, you can define shared configuration snippets to eliminate duplicate lines. Snippets let you bundle reusable security headers, compression rules, or logging blocks, importing them directly into multiple site blocks with a single directive. This keeps your Caddyfile concise as your application catalog grows.

### Route Multiple Apps Under One Domain

Combining a frontend application and a backend API under a single domain avoids cross-origin resource sharing (CORS) complexity. However, path-based routing requires explicit request matching to prevent the frontend application from intercepting API calls. When routing multiple services under one domain, the order and precision of your path matchers determine whether requests reach the correct application code.

Define a single site block, then use mutually exclusive handlers to split the traffic:

```caddyfile
example.com {
    handle /api {
        redir /api/ 308
    }

    handle_path /api/* {
        reverse_proxy api:8000
    }

    handle {
        reverse_proxy website:8080
    }
}
```

The exact `/api` handler catches requests lacking a trailing slash and issues a permanent redirect to `/api/`. Without this exact match, a bare request to `/api` falls through to the final handler, which could trigger a 404 error from the frontend application. This occurs because path matchers in Caddy are strict and exact; the pattern `/api/*` matches `/api/` and `/api/users`, but it will not match the bare string `/api`. Addressing this edge case explicitly prevents subtle routing bugs when external clients omit the trailing slash.

The `handle_path` directive matches any request beginning with `/api/` and strips that prefix before forwarding the payload. For instance, a user requesting `example.com/api/users` sends a request to the proxy. The proxy then modifies the request path to `/users` before handing it to the upstream service at port 8000. This behavior is ideal when using standalone microservices that expect their routes to begin at the root directory rather than behind a designated subfolder.

If the backend application expects to see `/api/users` in the incoming request, replace `handle_path` with `handle` because the standard `handle` directive preserves the entire URL path. Frontend single-page applications often need a base-path or public-URL environment variable when hosted under a subfolder. If the application framework cannot generate relative asset links and redirects for a specific subpath, host that application on a dedicated subdomain instead. When a frontend generates absolute asset paths like `/assets/app.js` instead of `/subpath/assets/app.js`, the browser attempts to fetch those files from the root domain, causing asset loading failures.

Unmatched paths fall through to the final unqualified `handle` block. To prevent unmatched requests from reaching a default web application, replace that final block with an explicit `respond` directive to drop the traffic:

```caddyfile
    handle {
        respond "Resource Not Found" 404
    }
```

Failing closed with an explicit 404 status protects internal resources and prevents unexpected request loops when a backend service changes its route structure.

![For the upstream-pool subsection, show two identical application servers receiving alternating request streams from one gateway, distinguishing a backend pool from unrelated apps; no text.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/4847a4eb-83ba-44c3-9176-04ec882dd5ff/2-001023df6cba.webp)

### Balance Multiple Instances of One App

Distributing traffic across multiple replicas of the same application requires an upstream pool. This configuration assigns several backend targets to a single proxy directive, so group the replica addresses together inside the proxy block:

```caddyfile
api.example.com {
    reverse_proxy api-1:8080 api-2:8080 {
        lb_policy round_robin
        health_uri /healthz
    }
}
```

Caddy's documented default load-balancing policy is `random`, and retries are disabled by default. But with an explicit [upstream pool and policy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy), `round_robin` iterates through each upstream in turn, so this configuration sends requests to `api-1` and `api-2` in sequence.

Listing two upstreams does not automatically designate one as the primary server and the other as a fallback backup. To implement active failover routing, change the load balancing policy to `lb_policy first`. This policy instructs Caddy to send incoming requests to the first upstream listed in the configuration, routing to the second upstream only when the primary target becomes unavailable.

Active failover with this configuration relies on health checks, because without a defined `health_uri`, Caddy cannot detect a failed primary in advance. Since retries are disabled by default, requests sent to that primary can fail rather than being retried against the secondary. When you define `health_uri /healthz`, Caddy sends background HTTP requests to that endpoint at periodic intervals. If the primary instance fails to respond with a healthy HTTP 200 series code, the proxy removes it from the active rotation and automatically sends subsequent traffic to the secondary instance. When the primary instance recovers and passes health checks again, Caddy restores it as the primary destination.

## Step 3: Connect Caddy to Docker, DNS, and HTTPS

A configured route functions only when external requests can reach the gateway, and the gateway can reach the designated upstreams. Deploying the proxy often introduces network isolation constraints. Resolving container network addresses and opening host firewall rules are mandatory steps before public routing can succeed.

![For the Docker section, show a cutaway server with a Caddy container and neighboring app containers on a shared network, plus a secure public connection reaching the proxy; no text.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/4847a4eb-83ba-44c3-9176-04ec882dd5ff/3-ed2fcc5441ec.webp)

When deploying with Docker Compose, containers on the same network [reach one another by service name](https://docs.docker.com/compose/how-tos/networking), and Compose's internal DNS resolves each service name to its container IP address. So a proxy can reach the `api` service by name at its container port, such as `api:8000`. For service-to-service traffic, use the container port rather than the host-mapped port, which is for access from outside the network. This works when the gateway and application containers share a network in your `docker-compose.yml` file.

In production environments, backend application containers do not need their ports published directly to the host machine. When you declare `ports: - "8080:8080"` on a backend container, Docker binds that port to all host interfaces by default, which can bypass some host firewall rules and expose the service directly to external networks without TLS. Leaving application ports unmapped on the host and connecting Caddy to the containers through an internal bridge network routes public traffic through Caddy for TLS termination and header validation.

Public routing requires working domain name resolution. Create A records for IPv4 addresses and AAAA records for IPv6 addresses in your DNS provider's dashboard. These records need to point the domain and any routed subdomains directly to the server hosting the proxy. If you configure multiple subdomains across different site blocks, every individual subdomain must resolve to that same public IP address before Caddy can provision certificates.

For a registered public domain whose DNS points to the server, Caddy automatically provisions a TLS certificate when the server is externally reachable on ports 80 and 443. So check your cloud firewalls, security groups, and local machine firewalls to allow access on both ports, as the [HTTPS quick-start](https://caddyserver.com/docs/quick-starts/https) requires.

Once your routing architecture is deployed and traffic flows successfully to your applications, establishing visibility into that traffic becomes a priority. While Caddy handles request multiplexing at the boundary, you still need to know who is using your services and how they move through your product. As a cookieless [Google Analytics alternative](https://swetrix.com/google-analytics-alternative), Swetrix provides traffic metrics and behavioral data without introducing complex tracking infrastructure. 

Independent bloggers can track clean visitor totals and identify which referral channels bring the most readers without burdening visitors with cookie banners. For marketing teams and software businesses operating multiple routed applications, Swetrix extends beyond simple pageviews by offering custom conversion funnels, session replays, and performance monitoring across all your connected subdomains. Implementing Swetrix on your frontend applications allows you to monitor referral sources, track custom conversion events, and analyze user journeys across your routed domains while remaining compliant with GDPR and CCPA regulations.

## Step 4: Validate the Caddyfile and Troubleshoot

Apply a strict validation check before restarting the proxy service. Formatting errors or conflicting directives prevent the gateway from starting, which can take all routed sites offline simultaneously. Running a verification check in advance isolates typos, missing brackets, and syntax regressions before they disrupt active traffic.

Run the built-in validation command against your configuration file:

```bash
caddy validate --config Caddyfile
```

Validation parses the syntax, loads the directives, and provisions the configuration in memory without starting the server or opening ports. A successful check confirms the file structure is correct. If you manage Caddy via systemd or inside a running container, apply your verified changes with `caddy reload --config Caddyfile`. The reload command performs an in-memory transition to the new configuration, maintaining active TCP sockets so users do not experience dropped requests during updates.

If the validation passes but traffic fails to route correctly, review the HTTP response codes returned to the browser. You can inspect the exact proxy headers using an [HTTP Headers Checker](https://swetrix.com/tools/http-headers-checker) to isolate whether the response originates from the gateway or the upstream application. Examining proxy headers reveals whether the connection failed at Caddy itself or if an upstream application generated an application-level error.

A 502 Bad Gateway error indicates the proxy received the public request but failed to establish a connection with the upstream target, pointing to an internal network failure. Check that the backend application is running, the specified port is correct, and the proxy container has network access to the target service. Inside containerized environments, verify that backend servers bind to `0.0.0.0` rather than `127.0.0.1`. A process listening only on the loopback address of its own container will reject connection attempts coming from the Caddy container, triggering an immediate 502 error at the gateway.

A 503 Service Unavailable error typically occurs when configuring an upstream pool. This response indicates the proxy connected to the network, but no healthy upstreams are available to receive the request. Review the `health_uri` path in the application to confirm it returns a 200 OK status to the proxy's health check probes. If your health checks expect specific headers, or if authentication middleware intercepts the probe and returns a 401 or 403 status, Caddy marks the instance dead and refuses to send user traffic to it.

Path routing failures usually present as 404 errors or broken frontend layouts. If an API route returns a 404, check the prefix-stripping behavior by removing `handle_path` temporarily and using `handle` to determine if the upstream application expects the full URL structure. If a single-page application loads a blank screen, inspect the browser console for missing JavaScript bundles. This error indicates the application generated root-relative asset URLs instead of respecting the path prefix, which requires a base-path configuration update within the application build step itself.

To help identify transient upstream issues, configure structured access logging inside your site blocks. Adding a logging directive outputs detailed JSON records for every proxied request:

```caddyfile
example.com {
    log {
        output file /var/log/caddy/access.log
    }

    reverse_proxy api:8000
}
```

These access logs capture upstream response times, dial latency, and exact status codes, making it straightforward to diagnose slow queries or intermittent backend timeouts.

When a temporary deployment or maintenance window takes an upstream offline, you can configure the proxy to serve a clean status page instead of a generic proxy error. Replace the upstream directive with a static response for the duration of the maintenance:

```caddyfile
api.example.com {
    respond "API Maintenance in Progress" 503
}
```

This returns a clear HTTP status code to clients while you troubleshoot or upgrade the backend services. Once the application is healthy, restore the proxy directive and reload the configuration to resume normal traffic distribution.

---

Swetrix is a privacy-first, open-source analytics platform designed to replace Google Analytics. It delivers advanced product analytics, including conversion funnels, custom event tracking, and session replays, without using cookies or collecting personally identifiable information. Keep your sites GDPR-compliant and fast without sacrificing deep behavioral insights. Start measuring your traffic today at [Swetrix.com](https://swetrix.com).
