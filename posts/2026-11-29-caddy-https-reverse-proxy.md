---
title: "Caddy HTTPS Reverse Proxy Setup"
intro: "Set up Caddy for automatic HTTPS, with host and Docker upstream examples and fixes for DNS, routing, and client-IP issues."
date: November 29, 2026
image: "https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/27913200-d3c4-41b4-a1e4-63585531ce4a/0-5d6c1f761778.webp"
hidden: false
author: "Andrii Romasiun"
twitter_handle: "andrii_rom"
rankpine_id: "27913200-d3c4-41b4-a1e4-63585531ce4a"
---

A reverse proxy sits at the edge of your network, receives public requests, and forwards them to a protected application. When you configure a Caddy HTTPS reverse proxy, Caddy handles the public-facing encryption. This process, known as TLS termination, means the secure connection ends at the proxy server, while the separate connection from the proxy to your application often remains plain HTTP. This architecture secures visitor traffic without forcing every internal service to manage its own cryptographic keys or certificates.

This article uses a self-hosted instance of Swetrix web analytics to demonstrate the configuration. The process covers host and Docker upstream examples, automatic certificate provisioning, and fixes for common routing issues.

## Before You Start: Check DNS, Ports, and Topology

Caddy automates certificate management, but that automation relies on strict environmental conditions. Before writing any configuration, verify that your domain’s DNS records point to the server’s public IP address, because a mismatched A or AAAA record can send certificate validation requests to the wrong host. [Caddy’s public-site requirements for automatic HTTPS](https://caddyserver.com/docs/automatic-https) include correct DNS records, externally reachable ports, and writable, persistent storage.

The server allows inbound external traffic on TCP ports 80 and 443. [Caddy’s challenge documentation](https://caddyserver.com/docs/automatic-https) specifies that HTTP-01 uses port 80 and TLS-ALPN-01 uses port 443, while Automatic HTTPS also uses port 80 for HTTP-to-HTTPS redirects. Blocking one port can disrupt the challenge method or visitor path that relies on it, so leave both ports reachable for a standard deployment.

Caddy needs writable, persistent storage for certificate data, and repeated issuance can encounter certificate authority rate limits, so keep the data directory persistent. That matches [Caddy’s automatic HTTPS guidance](https://caddyserver.com/docs/automatic-https), which says the default data directory must be writable and persistent and describes retry behavior intended to reduce rate-limit concerns.

Identify your deployment topology before proceeding. Caddy can run directly on the host alongside containerized applications, or inside its own Docker container on a shared virtual network. This topology determines the network addresses used in the proxy configuration. A host-based Caddy installation can reach containers through ports published to the host’s loopback interface, while a containerized installation can use Docker’s internal DNS and service names when both containers share a network.

![A request-path diagram shows a browser reaching "Caddy" over "HTTPS" and Caddy forwarding to the "app" over "HTTP", clarifying where TLS terminates.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/27913200-d3c4-41b4-a1e4-63585531ce4a/1-c213307fa7d2.webp)

## Step 1: Point Caddy at a Reachable Upstream

The Caddyfile defines how the server responds to incoming requests. Open the block with your public site address, followed by the proxy directive and the upstream destination. The destination address must match your specific network topology.

For a host-based Caddy installation proxying to an application running locally, the minimal Caddyfile looks like this:

```caddyfile
analytics.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

This upstream address works only when the application is reachable from Caddy through the host’s loopback interface on that port. For a containerized application, publish its port to the host’s loopback address before using this target. If the application stops, changes ports, or is reachable only on a private Docker network that Caddy cannot access, Caddy can return a 502 Bad Gateway error.

When Caddy runs as a container on the same Docker network as your application, the networking rules change. Inside a container, the address `localhost` or `127.0.0.1` refers only to the Caddy container itself, meaning you use the target application’s service name instead. A Docker-based Caddyfile block looks like this:

```caddyfile
analytics.example.com {
    reverse_proxy nginx-proxy:80
}
```

In a Swetrix deployment, direct Caddy to the included `nginx-proxy` service. Swetrix bundles this internal proxy to manage the split between the frontend dashboard and the backend API, so bypassing it can leave API requests unreachable.

The upstream connection from Caddy to the application uses plaintext HTTP by default. The [Caddy `reverse_proxy` directive documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) confirms that HTTPS must be configured separately for an encrypted upstream hop, which means securing visitor-to-proxy traffic does not automatically encrypt the proxy-to-application connection. For a single-server deployment where both Caddy and the application reside on the same machine or private Docker network, HTTP may be a practical choice, but use HTTPS when that internal hop crosses a network you do not trust.

## Step 2: Turn On Caddy Automatic HTTPS

Caddy activates automatic HTTPS by default whenever a site block contains a valid public hostname, so certificate generation, renewal, and redirection do not require separate rules.

When Caddy reads the configuration, it obtains a certificate from a certificate authority by completing an available validation challenge, then stores the certificate and private key in its configured data directory. It renews managed certificates automatically before they expire.

Caddy also creates an HTTP-to-HTTPS redirect by default, sending requests received on port 80 to the matching HTTPS URL on port 443. [Caddy’s automatic HTTPS documentation](https://caddyserver.com/docs/automatic-https) explains that this behavior depends on correct DNS and externally reachable ports, which you checked earlier.

If your network prohibits inbound traffic on port 80, the HTTP-01 challenge fails, but Caddy can still use TLS-ALPN-01 if port 443 is reachable. If neither challenge port can be reached from the internet, configure Caddy to use DNS validation, which proves domain ownership with a temporary TXT record instead of a web request. This method requires a Caddy build with a module for your DNS provider and API credentials. Stick to the standard HTTP and TLS-ALPN challenges unless your network requires DNS validation.

Test automatic provisioning by starting Caddy and opening your domain in a browser. A valid certificate and secure connection indicator confirm that Caddy is serving HTTPS, while the routing checks below verify that requests reach the application. If the browser displays an insecure connection warning, check the Caddy logs to identify which challenge failed.

![A routing diagram traces self-hosted Swetrix traffic through "Caddy" and "nginx-proxy", with "/" reaching "frontend" and "/backend/" reaching "API".](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/27913200-d3c4-41b4-a1e4-63585531ce4a/2-62ceed9e793e.webp)

## Step 3: Keep Swetrix Routing and Its Public URL Aligned

A reverse proxy does more than forward traffic: it also acts as the gateway to your application’s internal routing logic. Swetrix v5 uses an internal `nginx-proxy` container to direct traffic paths. According to [Swetrix’s self-hosting guide](https://swetrix.com/docs/selfhosting/how-to), requests sent to the root path `/` reach the frontend, while requests sent to `/backend/` route to the analytics API.

Preserve this routing structure by targeting the `nginx-proxy` container. If Caddy points directly to the Swetrix frontend container, it bypasses the API route and can leave API requests unreachable.

Swetrix must also recognize its own public address, so set the frontend container’s `BASE_URL` to match your public URL, including any non-standard port. The [v5.5.4 release notes](https://github.com/Swetrix/swetrix/releases) say the frontend reads this value at startup to support form submissions behind an HTTPS reverse proxy.

The same [release notes](https://github.com/Swetrix/swetrix/releases) identify a bug where Community Edition form submissions returned a 400 Bad Request behind an HTTPS reverse proxy. To apply the fix, update both the frontend and API images to v5.5.4 and confirm `BASE_URL` matches your public URL.

## Step 4: Preserve the Visitor’s Real IP

Accurate analytics depend on knowing the visitor’s origin. When traffic passes through a reverse proxy, the application receives a connection from the proxy’s IP address rather than the visitor’s device.

Caddy’s `reverse_proxy` directive lets you configure request headers sent upstream with `header_up`, which can set, add, delete, or replace them. The [Caddy `reverse_proxy` documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) describes those controls.

If a visitor sends a fake `X-Forwarded-For` header, Caddy ignores that value and sets or augments the header with the address of the incoming connection, which helps protect your traffic data from spoofing.

Configure Swetrix to read this header by setting the `CLIENT_IP_HEADER` environment variable to `x-forwarded-for`. Swetrix’s [self-hosting guide](https://swetrix.com/docs/selfhosting/how-to) recommends this value for reverse proxies other than Cloudflare.

When a CDN sits in front of Caddy, the CDN becomes the proxy’s direct network peer. Unless Caddy is configured to trust the CDN’s forwarded headers, Caddy sees the CDN’s IP rather than the visitor’s. For Cloudflare, set Swetrix’s `CLIENT_IP_HEADER` to `cf-connecting-ip`, which Cloudflare sets to the original visitor address.

Also configure Caddy’s `trusted_proxies` global option with the CDN’s published CIDR ranges. The [Caddy proxy documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) identifies this option as enabling real client IP parsing.

## Verify Each Hop and Troubleshoot Common Failures

Testing a reverse proxy requires validating the request chain from the browser through Caddy to Swetrix. Start by visiting your public domain over HTTPS. The browser should load the Swetrix login screen securely. Next, submit a test form or log into the dashboard to confirm the API processes `POST` requests correctly. Finally, deploy the tracking script to a test page and verify that the dashboard records the visitor’s location and IP address.

When a step fails, use the error code and application logs to isolate the broken hop.

Certificate errors typically appear as a browser warning or failed response before the request reaches your application. During testing, run `caddy run` in a terminal to view live logs, or inspect the service or container logs if Caddy is already running. Look for ACME validation errors. A timeout often points to incorrect DNS or blocked ports 80 or 443, while a permission error can indicate that the data directory is not writable. Correct the cause and let Caddy retry the certificate request.

A 502 Bad Gateway error on an HTTPS request indicates Caddy terminated TLS but failed to reach the upstream application. The upstream may be unreachable because its address, port, network, or application state is wrong. If Caddy runs on the host, verify that the application publishes its port to the loopback interface. If Caddy runs in Docker, check that both containers share a custom bridge network, because containers on the default bridge network cannot resolve each other’s service names. You can use `docker exec` to open a shell inside the Caddy container and run a basic curl request against the upstream address to test internal reachability.

Application-level errors, such as a 400 Bad Request during form submission, indicate that the request reached Swetrix but failed application validation. For the HTTPS proxy issue described above, verify `BASE_URL` and the v5.5.4 images before looking for another cause.

If Swetrix records all visits as originating from a single IP address, often `127.0.0.1` or the Docker gateway address, the application may be reading the wrong header. Check the `CLIENT_IP_HEADER` variable. If you use a CDN, verify the `trusted_proxies` settings and firewall rules for the origin server.

For HTTPS upstreams, the `Host` header may need to match the TLS SNI value used for routing and certificate selection, as the [Caddy `reverse_proxy` documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) explains. For HTTP upstreams, add an override only when the application requires one. The same [documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) says Caddy supports WebSocket connections by performing the HTTP upgrade and switching to a bidirectional tunnel.

Once your proxy successfully routes secure traffic and preserves accurate visitor data, your infrastructure is ready. A stable, cookieless analytics setup relies on this foundation, allowing Caddy to handle the complex routing and cryptography while your application gathers insights.

---

Ready to understand your website traffic without managing proxy configurations or cookie banners? [Explore Swetrix](https://swetrix.com) for a privacy-first, fully hosted analytics platform that delivers deep product insights.
