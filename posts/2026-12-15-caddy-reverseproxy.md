---
title: "Caddy `reverse_proxy`: A Practical Guide"
intro: "Configure Caddy’s `reverse_proxy` directive with a simple Caddyfile, Docker guidance, header tips, and a Swetrix self-hosting example."
date: December 15, 2026
image: "https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/73644374-fe06-4e72-b902-644cdf7d85bb/0-4b0977124a2b.webp"
hidden: false
author: "Andrii Romasiun"
twitter_handle: "andrii_rom"
rankpine_id: "73644374-fe06-4e72-b902-644cdf7d85bb"
---

Configuring the Caddy `reverse_proxy` directive routes a public domain to a backend application. By the end of this tutorial, you will have a working proxy handling traffic, managing certificates, passing correct client headers, and serving a Dockerized Swetrix analytics dashboard. Before you begin, point a public domain record to your server's IP address. You need Caddy running on that machine, Docker installed for the application layer, and network access to verify the published ports.

## Before You Start: Understand `reverse_proxy`

The [`reverse_proxy` directive documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) describes how Caddy proxies requests to one or more backends. Its syntax uses an underscore, and this guide uses the Caddyfile directive for persistent deployments.

Caddy's [reverse-proxy documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) lists the `method` and `rewrite` options. It also says the proxy supports WebSocket connections, performing the HTTP upgrade before switching to a bidirectional tunnel.

Caddy passes most incoming request headers through unchanged, but by default it sets or augments the `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` headers. It ignores client-supplied values in these headers by default, which limits spoofing when Caddy is directly exposed. If a CDN or another proxy sits in front, configure it as a trusted proxy so Caddy can use its forwarded client information.

This routing layer separates network management from application logic. You can use it to expose applications like Swetrix Community Edition to the public internet. Caddy handles the secure connection and host routing, while Swetrix processes website traffic, tracks custom events, and generates session replays. If you use the managed Swetrix Cloud service, you do not need to configure Caddy.

## Step 1: Proxy a Site With a Minimal Caddyfile

Begin the configuration by proxying a single site. Open your Caddyfile and define the public hostname, followed by the proxy directive and the upstream address.

```caddyfile
app.example.com {
    reverse_proxy localhost:3000
}
```

The Caddyfile site address tells Caddy which domain to serve. For a standard public deployment, that domain's A or AAAA records must point to the server, ports 80 and 443 must be open externally, Caddy must be able to bind to those ports (or have them forwarded to it), and Caddy's data directory must be writable and persistent. With those conditions met, Caddy enables Automatic HTTPS, obtains and renews managed certificates, and redirects HTTP to HTTPS, as described in [Caddy's Automatic HTTPS documentation](https://caddyserver.com/docs/automatic-https). The default HTTP challenge requires external access to port 80, the TLS-ALPN challenge requires external access to port 443, and HTTP redirects use port 80, so both ports need to be reachable for the default public setup.

The directive block contains the upstream address `localhost:3000`. This address dictates where Caddy sends the decrypted traffic. Caddy evaluates this location from its own runtime environment, so the proxy looks for an application listening on port 3000 on the same machine where the web server process runs. You can use an [SSL certificate checker](https://swetrix.com/tools/ssl-certificate-checker) to confirm that the public hostname presents a matching certificate, but the checker does not inspect the connection between Caddy and the upstream.

## Step 2: Match the Upstream Address to Your Docker Network

Moving an application into Docker changes how Caddy reaches the upstream because `localhost` depends on where Caddy runs. Use an upstream address that matches the network environment of the Caddy process.

![A side-by-side network diagram contrasts host-run Caddy reaching a loopback-published Swetrix proxy with Caddy reaching the service on a shared Docker network, labeled "Host-run Caddy", "127.0.0.1:8080", "Shared Docker network", and "nginx-proxy:80".](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/73644374-fe06-4e72-b902-644cdf7d85bb/2-396915ff89c9.webp)

### When Caddy Runs on the Host

Containers on a Compose network resolve services by name, while connections from the host use a published host port, as [Docker's Compose networking guide](https://docs.docker.com/compose/how-tos/networking) explains. So when Caddy runs on the host, publish the container port and point Caddy to that host port.

In your application's Compose file, map the port using the format `127.0.0.1:8080:3000`. The first two fields bind host loopback at port 8080, while the final field targets the listening port inside the container.

Your Caddyfile directive then targets that host loopback address: `reverse_proxy 127.0.0.1:8080`. The traffic flows from the public internet into the web server, through the host-level proxy, and finally into the published Docker port.

### When Caddy Shares a Docker Network

When you run Caddy as a container alongside your application, `localhost` refers only to Caddy's own container. Put both containers on the same Docker network, then use the application's service name as the upstream address. If the application service is named `app` and listens on port 3000, your directive becomes `reverse_proxy app:3000`. Docker's internal DNS resolves the service name to the container's IP address, keeping the Caddy-to-app connection on the shared network without publishing the app's port to the host.

## Step 3: Put Swetrix Community Edition Behind Caddy

Apply these networking rules to a concrete deployment. Swetrix Community Edition is a self-hosted analytics platform. Adapting its official Docker deployment places Caddy in front of the application.

### Preserve Swetrix’s Existing Routes

The [Swetrix self-hosting guide](https://swetrix.com/docs/selfhosting/how-to) documents the Docker architecture and its internal `nginx-proxy` container. In Swetrix v5, that proxy serves the frontend dashboard at `/` and sends API requests to the backend under `/backend/`.

Caddy's [reverse-proxy documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) says upstream addresses cannot include paths or query strings, so use the `rewrite` directive for request URI changes.

![A routing diagram traces a browser request through Caddy to Swetrix’s bundled Nginx, then branches to the frontend and API paths, labeled "Browser", "Caddy", "Swetrix Nginx entry point", "/", and "/backend/".](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/73644374-fe06-4e72-b902-644cdf7d85bb/1-126d743d0419.webp)

### Choose the Upstream and Resolve Port 80

The default [Swetrix deployment](https://swetrix.com/docs/selfhosting/how-to) maps its internal Nginx proxy to host port 80. That can conflict with Caddy running directly on the same host, since a standard Automatic HTTPS setup also uses port 80. Resolve this by changing the host-side published port in the Swetrix configuration.

Locate the `nginx-proxy` service in the `compose.yaml` file. Change the port mapping from `80:80` to a host-loopback port such as `127.0.0.1:8080:80`. This publishes the entry point on host loopback at port 8080, leaving public port 80 available for Caddy.

Update your Caddyfile to match this adjusted upstream location:

```caddyfile
analytics.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

If you run the outer proxy inside Docker on the same custom network as the analytics platform, you do not need to publish the port to the host. Use the service name directly: `reverse_proxy nginx-proxy:80`. The host port 8080 used above is an example for host-run deployments; adjust it if another service occupies it.

### Set Swetrix’s Public URLs

The reverse proxy handles the incoming network connection, but Swetrix also needs its public address in the application configuration. The [Swetrix configuration reference](https://swetrix.com/docs/selfhosting/configuring) describes the frontend `BASE_URL` as the public URL used by the browser and the API's `BASE_URL` as the basis for Google OAuth redirect URIs.

Open your Swetrix environment configuration. Find the frontend `BASE_URL` variable and set it to your full public hostname, such as `https://analytics.example.com`. Do not use a Docker hostname or a localhost address here, because the frontend reads this value in the visitor's browser.

Set the API's `BASE_URL` to the same public domain. Swetrix uses it to construct Google integration OAuth redirect URIs, so confirm that the resulting URI matches the callback registered with Google.

## Step 4: Forward Client IPs Through a Trusted Proxy Chain

Swetrix uses visitor IP addresses for geolocation, so the API needs the client's address rather than only the address of the last proxy. When Caddy is the first proxy, it adds the connecting client's address to the `X-Forwarded-For` header. If a CDN sits in front, Caddy initially sees the CDN's address instead.

Set the `CLIENT_IP_HEADER` environment variable to `x-forwarded-for` when Caddy is the first proxy. If Cloudflare is in front, Swetrix's [client IP guidance](https://swetrix.com/docs/selfhosting/how-to) recommends using `cf-connecting-ip`. To inspect headers returned by the public host, use an [HTTP headers checker](https://swetrix.com/tools/http-headers-checker). To confirm what the API receives, inspect a test endpoint or the application logs.

Caddy's [reverse-proxy documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) says the global `servers > trusted_proxies` option enables real client IP parsing and recommends pairing that option with `client_ip_hash`.

## Step 5: Verify the Routes and Fix Common Failures

Test the deployment by loading the public hostname in a browser. The analytics dashboard should appear with a valid TLS certificate. Next, test an API path to ensure backend routing works. If the deployment fails, use the following symptoms to isolate the break in the proxy chain.

| Symptom | Cause and Verification |
|---|---|
| The web server cannot bind port 80 | Another service already occupies the HTTP port. Check whether the bundled `nginx-proxy` is still publishing host port 80. Change the host-side mapping in the Compose file, or run Caddy in a container and publish its own ports. |
| The proxy returns a 502 Upstream Error | The upstream address is unreachable from the server's runtime environment. Confirm the address matches where the process runs. Avoid using `127.0.0.1` inside a container unless you are deliberately targeting that container's own loopback. |
| The dashboard loads, but API requests fail | Traffic reaches the Nginx entry point, but the path is malformed. Confirm you did not add a rewrite directive in the Caddyfile. The `/backend/` URI prefix must remain intact for the internal proxy to route requests to the API container. |
| Visitor IPs look wrong or show proxy addresses | The API may be reading the wrong header, or the proxy chain may not be trusted. Review `CLIENT_IP_HEADER`. If a CDN is present, verify its client-IP header and the ranges in Caddy's `trusted_proxies` configuration. |
| OAuth callbacks or public links use the wrong hostname | The application may be generating a redirect from an internal address. Check both `BASE_URL` values in the application environment configuration and confirm they match the public domain. |

If you encounter a 502 error, inspect the Caddy logs for the reverse-proxy error. The log message often includes the upstream address and whether the connection was refused or timed out.

If your deployment has multiple application instances, list them as multiple upstreams in the `reverse_proxy` directive. Caddy's default load-balancing policy is random, while `lb_policy round_robin` iterates through upstreams in turn, as described in its [load-balancing documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy). Health checks are opt-in: active checks require `health_uri` or `health_port`, while passive checks require a positive `fail_duration`.

Once the public hostname routes correctly through the reverse proxy and the dashboard loads, the infrastructure setup is complete. Create an account in the dashboard, generate a tracking snippet, and begin collecting website data. The dashboard can then report collected events and, when session replay storage is configured, session replays.

---

**[Explore Swetrix](https://swetrix.com) to learn about its self-hosted analytics dashboard and how it can help you monitor website traffic.**
