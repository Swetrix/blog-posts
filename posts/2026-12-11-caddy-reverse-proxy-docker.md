---
title: "Caddy Reverse Proxy in Docker: Setup Guide"
intro: "Set up Caddy as a Docker reverse proxy with Compose, route requests by service name, enable HTTPS, persist certificates, and fix common 502 errors."
date: December 11, 2026
image: "https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/6a7b2c6b-6732-4dd2-be74-e83cc3db4139/0-7c0f7bcfb052.webp"
hidden: false
author: "Andrii Romasiun"
twitter_handle: "andrii_rom"
rankpine_id: "6a7b2c6b-6732-4dd2-be74-e83cc3db4139"
---

A visitor requests your application domain in their browser. Caddy receives that request, secures the connection with an automatic TLS certificate, and forwards the traffic to your application container over a private Docker network. Implementing a Caddy reverse proxy Docker setup keeps the visitor on your public hostname, completely hiding the internal container port and the private network topology. A correct configuration ensures the application remains isolated from the public internet while Caddy handles the complex entry logic. 

Once the site is live and routing properly, you can add analytics platforms to measure that traffic and analyze visitor journeys. For teams moving from Google Analytics to cookieless tracking, [Swetrix](https://swetrix.com) is the ultimate bridge between simple, privacy-compliant tracking and advanced product analytics. That transition does not mean giving up essential growth data, including conversion funnels, session replays, and technical SEO insights. The initial deployment task focuses on giving traffic a secure, reliable path to the application. 

Before configuring the services, your server running Docker needs to be reachable from the internet on TCP ports 80 and 443. For Caddy's standard HTTP challenge to obtain a certificate from Let's Encrypt or ZeroSSL, the domain's DNS A or AAAA records have to point directly to the server's public IP address. If a firewall blocks port 80, the HTTP challenge fails. 

Next, identify the application's internal listening port. A Node.js application might listen on port 3000, and a Python application might use 8000. Caddy connects to this exact port across the Docker network. The application container needs no public port mapping, keeping it shielded from direct external access. For local development environments, Caddy can issue certificates using a local Certificate Authority, though web browsers will display security warnings until you instruct the operating system to trust that local CA.

![A clear technical cutaway showing an internet request reaching a Caddy container and then a private app container over one shared Docker network, with only the exact labels "Internet", "Caddy", and "app:3000".](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/6a7b2c6b-6732-4dd2-be74-e83cc3db4139/1-590476197b42.webp)

## Step 1: Write the Docker Compose Configuration

Docker Compose manages both the containers and the private network that connects them. Create a file named `compose.yml` in a new project directory. This configuration uses the official Caddy image, maps the necessary HTTP and HTTPS ports to the host machine, and defines persistent storage volumes. 

```yaml
services:
  caddy:
    image: caddy:2.7
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./conf:/etc/caddy
      - caddy_data:/data
      - caddy_config:/config

  app:
    image: your-app-image:latest
    restart: unless-stopped
    # The application requires no 'ports' mapping to the host.

volumes:
  caddy_data:
  caddy_config:
```

The Caddy service binds to host ports 80 and 443. The additional `443:443/udp` mapping enables HTTP/3 support, allowing modern browsers to connect over the QUIC protocol. 

The application service omits the `ports` block entirely. Because both services exist in the same Compose file, Docker automatically attaches them to a shared default network. On this network, containers resolve each other using their Compose service names, which means the proxy container can reach the application by addressing the hostname `app`. 

The volume configuration needs strict attention. The [official image documentation says that `/data` stores TLS certificates, private keys, and other necessary information](https://hub.docker.com/_/caddy?tab=description), and it stresses that the directory should be persisted rather than treated as a cache. So mount a persistent named volume at `/data`, which the documentation says is retained across container restarts and terminations.

![A replaceable Caddy container beside an independent persistent storage volume holding TLS state, making the reason for mounting /data immediately visible; label only with "Caddy" and "/data".](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/6a7b2c6b-6732-4dd2-be74-e83cc3db4139/2-a382f8d6c3b3.webp)

## Step 2: Configure the Caddyfile for Routing and HTTPS

Caddy relies on a configuration file to define how it handles requests. The Compose configuration above mounts a local `./conf` directory to `/etc/caddy` inside the container. Create the `conf` directory on your host machine, and create a text file named `Caddyfile` inside it.

The official image documentation cautions against mounting the Caddyfile directly as a single file. Some text editors replace the file's inode upon saving. Docker tracks the original inode to maintain the file mount, so changes made on the host machine stop propagating into the container. Mounting the entire directory avoids this syncing failure.

Add the following site block to the Caddyfile:

```caddyfile
example.com {
    reverse_proxy app:3000
}
```

Replace `example.com` with your public domain name and `3000` with your application's internal listening port. 

The [reverse_proxy directive](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) proxies requests to one or more configured backends. Its documentation also covers upstream addresses, header handling, and response streaming.

A public domain in the configuration triggers [Caddy's automatic HTTPS provisioning](https://caddyserver.com/docs/quick-starts/https). For this to work, the quick-start requires the domain's A/AAAA records to point to the server and external access to ports 80 and 443; Caddy then provisions a TLS certificate and serves the site over HTTPS.

## Step 3: Verify the Proxy and Reload on Changes

Navigate to the directory containing the `compose.yml` file and execute the startup sequence in detached mode.

```bash
docker compose up -d
```

Docker pulls the images, creates the network, creates the storage volumes, and starts the containers. Check the proxy logs to confirm the certificate provisioning succeeded.

```bash
docker compose logs caddy
```

Look for log entries indicating that the certificate was obtained and the server is listening on port 443. Open a browser and visit your public domain, where the application will load securely with a valid TLS certificate. 

You can apply updates to the configuration without dropping active connections. Edit the Caddyfile on the host machine, save it, and instruct the running container to reload the configuration into memory.

```bash
docker compose exec -w /etc/caddy caddy caddy reload
```

This command executes the binary inside the container and passes the reload argument. Caddy parses the new file, validates the syntax, spins up new listeners, and gracefully shuts down the old ones. 

Once the reverse proxy routes requests and serves pages securely, the operational infrastructure is functional. The proxy dictates how network traffic flows, but it does not track user behavior, campaign attribution, or feature engagement. Measuring those interactions takes a dedicated analytics implementation. 

For a [cookieless Google Analytics alternative](https://swetrix.com/google-analytics-alternative), Swetrix provides product and web analytics that integrate directly into the application layer. Operating independently of the proxy configuration, Swetrix delivers event tracking, conversion funnels, session replays, technical error monitoring, and technical SEO insights. It operates without setting tracking cookies or collecting personally identifiable information, which can support a privacy-conscious analytics implementation. Compliance with GDPR, CCPA, and other regulations depends on your full setup and obligations. You secure the transport layer with Caddy, and measure the application performance and visitor behavior with Swetrix.

## Routing Multiple Sites and Separate Compose Projects

A single proxy instance can route traffic for multiple distinct applications on the same server. To add another site, append a new block to the Caddyfile.

```caddyfile
app.example.com {
    reverse_proxy app:3000
}

blog.example.com {
    reverse_proxy blog:8080
}
```

This configuration routes the main application subdomain to the `app` service and the blog subdomain to a separate `blog` service listening on port 8080. Both services operate on a Docker network that the proxy can access.

Complications arise when the applications run in entirely separate Compose projects. If the blog stack lives in one directory and the main application lives in another, Docker isolates them on different default networks. The proxy cannot resolve a service name across isolated network boundaries. 

To bridge this gap, create a shared external network using the Docker command line.

```bash
docker network create web_gateway
```

Update every `compose.yml` file to connect to this shared network. To do that, Docker's [Compose networking documentation](https://docs.docker.com/compose/how-tos/networking) explains how to attach services to externally managed networks. In the proxy's Compose file, define the shared network as external under the top-level `networks` key, then list it under the service's `networks` key.

```yaml
services:
  caddy:
    image: caddy:2.7
    networks:
      - web_gateway

networks:
  web_gateway:
    external: true
```

Repeat this network declaration in the application's Compose file so the application container connects to `web_gateway`. Once both containers share the external network, service-name resolution functions correctly regardless of which directory holds the project configuration.

## Compare Configuration Methods: Caddyfile vs Docker Labels

The standard deployment relies on a centralized Caddyfile. This static approach works well for single servers hosting a few predictable applications. However, teams running dozens of short-lived environments or dynamically scaled services often seek automated routing. 

The separate open-source project `lucaslorentz/caddy-docker-proxy` replaces the static configuration file with dynamic generation based on Docker labels. Instead of editing a Caddyfile, you attach metadata directly to the application service in the Compose file. 

| Deployment Approach | Ideal Use Case | Technical Trade-Off |
| :--- | :--- | :--- |
| **Standard Caddyfile** | Blogs, small business sites, or a handful of stable application routes. | Routing logic remains explicit and centralized. Applying changes requires manually running the reload command. |
| **Docker Labels** | Dynamic environments where services scale rapidly or deploy independently. | Configuration is distributed across multiple files. The proxy requires read access to the Docker daemon socket, altering the security boundary. |

The label-based implementation uses a specific modified image rather than the official Caddy image. The proxy container binds to `/var/run/docker.sock`, monitors the Docker event stream, and builds the routing table in memory whenever a container starts or stops. 

For an application service, the configuration shifts into the labels block:

```yaml
services:
  app:
    image: your-app-image:latest
    labels:
      caddy: example.com
      caddy.reverse_proxy: "{{upstreams 3000}}"
```

While this method eliminates the manual reload step, granting a public-facing proxy container access to the Docker socket introduces security considerations. If an attacker compromises the proxy, socket access allows them to control other containers on the host. Most deployments stick to the centralized Caddyfile to maintain a tighter security perimeter, reserving the label-driven approach for internal environments or isolated cluster orchestration. 

If you run services outside of containers entirely, review a bare-metal [Caddy HTTPS reverse proxy setup](https://swetrix.com/blog/caddy-https-reverse-proxy) for native host installation instructions. The core routing directives remain identical, but the networking relies on host IP addresses rather than Docker service names.

## Troubleshoot Common Reverse Proxy Errors

A reverse proxy introduces an intermediate hop between the client and the application. When a request fails, the error code indicates which layer dropped the connection. Use this structured approach to isolate and resolve common routing and provisioning failures.

### 502 Bad Gateway

A 502 Bad Gateway response means the proxy received the incoming request from the browser but failed to reach the upstream application. The proxy server is running, but the internal connection was refused or timed out.

Check the Compose service name. If the upstream application is named `api` in the Compose file, the Caddyfile needs `reverse_proxy api:3000`. A typo in the service name prevents Docker's internal DNS from resolving the internal IP address.

Check the internal listening port. The port specified in the `reverse_proxy` directive has to match the exact port the application process binds to inside its container. If a React application uses Vite to serve files on port 5173, the directive uses `5173`. Avoid using host-mapped ports for internal routing.

Review the network attachment. If you separated the proxy and the application into different project directories, make sure both services declare and connect to the same external Docker network. An [HTTP status bulk checker](https://swetrix.com/tools/http-status-bulk-checker) helps monitor endpoint availability across complex deployments, alerting you if an upstream service falls off the network.

### The Localhost Routing Failure

A common configuration mistake involves setting the upstream destination to `localhost`. 

```caddyfile
example.com {
    reverse_proxy localhost:3000
}
```

Inside a Docker network, `localhost` always refers to the current container. Pointing the proxy to `localhost:3000` instructs the proxy to look for an application running on port 3000 inside the Caddy container itself. The connection fails immediately because the application runs in a separate container. Always use the target service name instead of `localhost` when routing between containers.

### Certificate Provisioning Failures

If the browser displays an SSL certificate warning, or the site refuses to load over HTTPS, the proxy likely failed the automated ACME challenge. Inspect the proxy logs for Let's Encrypt validation errors.

You can check the active certificate chain using an [SSL certificate checker](https://swetrix.com/tools/ssl-certificate-checker) to confirm whether a self-signed certificate was served or the connection timed out. 

The standard HTTP challenge fails if the domain's DNS records do not point to the server's public IP address. DNS propagation delays can cause the challenge to fail right after updating records. Wait for the propagation to complete before starting the proxy. 

External firewalls routinely block the HTTP challenge. Cloud providers often enforce strict security groups that close port 80 by default. The HTTP challenge needs port 80 open to the internet so the certificate authority can request the validation token. Log into your hosting provider's firewall dashboard and explicitly allow inbound TCP traffic on ports 80 and 443. If your server operates on an internal network that cannot expose port 80, you can use the DNS challenge instead by compiling a custom proxy binary with a DNS provider module.

### Missing Certificate State

If the proxy provisions a certificate successfully but the browser displays a security warning after a restart, the deployment may lack persistent storage. 

Omitting the `/data` volume from the Compose file means certificates aren't retained across container restarts, so Caddy has to request them again when it starts. Let's Encrypt limits certificates for the same set of domain names to five in a seven-day period. If the limit is reached, Caddy may be unable to obtain a new certificate until the limit resets. Define the named volume in the Compose file to permanently store the cryptographic state.

### Configuration Changes Fail to Apply

Editing the Caddyfile does not automatically alter the running proxy. The container loads the configuration file into memory strictly during startup or when commanded to reload. 

If you update a routing rule and the behavior remains unchanged, run the `docker compose exec -w /etc/caddy caddy caddy reload` command. A syntax mistake will cause the terminal to return an error during the reload. The proxy continues running the old, valid configuration until you correct the syntax error and issue the reload command again, which prevents a typo from taking your site offline.

---
Ready to understand how visitors interact with your newly deployed site? Add Swetrix to your frontend code for privacy-first, cookieless tracking. You get detailed product analytics, session replays, and custom event funnels, along with technical SEO insights, without tracking cookies. Whether your site needs a consent banner depends on its full implementation and applicable requirements. [Try Swetrix today](https://swetrix.com) and gain the insights you need to improve your application.
