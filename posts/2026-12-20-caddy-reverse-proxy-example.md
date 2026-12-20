---
title: "Caddy Reverse Proxy Example That Works"
intro: "Copy a working Caddyfile, route a domain to a local or Docker app, enable automatic HTTPS, and verify the setup with a short test sequence."
date: December 20, 2026
image: "https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/bab58ed9-59ca-4e20-bc1d-2b244c19f723/0-ee26e8567f85.webp"
hidden: false
author: "Andrii Romasiun"
twitter_handle: "andrii_rom"
rankpine_id: "bab58ed9-59ca-4e20-bc1d-2b244c19f723"
---

Routing a public domain to a local application requires a web server that accepts external traffic, secures the connection, and forwards requests to your backend. A concise Caddyfile can do this, as the following Caddy reverse proxy example shows.

Once the proxy is live, you can measure incoming traffic and understand user behavior with Swetrix, a privacy-first, cookieless analytics dashboard that integrates directly with these deployments without requiring intrusive cookie consent banners.

## The Smallest Working Proxy Configuration

A reverse proxy sits between the internet and your application, receiving incoming HTTP or HTTPS requests, processing them, and opening a separate connection to your backend server to fetch the response. This architecture keeps your application server isolated from direct internet exposure.

The most basic configuration requires a Caddyfile containing a site block and a single directive. Create a file named `Caddyfile` and add the following lines:

```caddyfile
example.com {
    reverse_proxy 127.0.0.1:3000
}
```

Replace `example.com` with your registered domain name. The address `127.0.0.1:3000` is the upstream destination, assuming you have an HTTP application actively listening on port 3000 on the same machine where Caddy is running. 

The `reverse_proxy` directive proxies requests to one or more backends, with options such as `method` and `rewrite` for request manipulation, as described in the [reverse_proxy documentation](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy).

While the connection between the visitor's browser and Caddy will be encrypted, the secondary connection from Caddy to the upstream application on `127.0.0.1:3000` happens over unencrypted HTTP. This setup is standard practice when both services run on the same secure host.

## Check the Prerequisites for Automatic HTTPS

When the server starts, this configuration triggers Caddy's automatic HTTPS setup. Caddy automatically attempts to provision a TLS certificate for the domain specified in the site block, renew that certificate before it expires, and redirect all plain HTTP traffic to HTTPS.

Before this automated process can succeed, your infrastructure must meet three specific requirements.

First, your domain must resolve to the public IP address of the server running Caddy. You configure this by creating an A record in your DNS provider's dashboard pointing to your server's IPv4 address, along with an AAAA record if you support IPv6. 

Second, ports 80 and 443 must be open and reachable from the public internet. Certificate authorities like Let's Encrypt use port 80 to verify that you control the domain through an HTTP-01 challenge, while port 443 handles ALPN-01 challenges and serves the encrypted traffic. If a cloud provider firewall or a local utility like `ufw` blocks either port, certificate issuance fails.

Third, Caddy stores public certificates and private keys in its configured storage, which must be writable and persistent for automatic HTTPS on public domains. The default storage location depends on how Caddy is installed and run, as the official [automatic HTTPS guide](https://caddyserver.com/docs/automatic-https) explains.

![A clear network-flow illustration shows a browser reaching a Caddy gateway over HTTPS, followed by a separate plain-HTTP hop to a local app; no text.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/bab58ed9-59ca-4e20-bc1d-2b244c19f723/1-f54cc48ca1c7.webp)

## Step 1: Point Caddy at the Right Upstream

The address you type into the configuration file depends entirely on how your backend application connects to the network. Applications running directly on the host operating system use different networking rules than services running inside a container environment like Docker Compose.

### Proxying to a Same-Host Application

When you run an application natively on the server using Node.js, Python, or Go, it typically binds to a local port. You specify this reachable address directly in the Caddyfile.

```caddyfile
example.com {
    reverse_proxy 127.0.0.1:8080
}
```

The loopback address `127.0.0.1` ensures the proxy communicates with the service running on the same machine. If your application binds to `0.0.0.0`, it accepts connections from any network interface, though specifying the loopback address in the proxy configuration remains the safest routing method. You can review similar host-level configurations in our [Caddy HTTPS reverse proxy setup](https://swetrix.com/blog/caddy-https-reverse-proxy) walkthrough.

### Proxying to a Docker Compose Service

Docker Compose creates an isolated private network for your containers. Inside this network, containers resolve each other using their service names rather than IP addresses. Running both the proxy and your application within the same `docker-compose.yml` file ensures they share this network automatically.

```caddyfile
example.com {
    reverse_proxy app:3000
}
```

In this scenario, `app` is the exact name of the service defined in the Compose file, and port `3000` is the internal container port where the application listens. You do not use the host-published port. For example, if your Compose file maps `"8080:3000"`, the proxy still targets port 3000 because the traffic never leaves the Docker bridge network to hit the host operating system.

If the proxy runs natively on the host but the application runs in Docker, they do not share a bridge network. In that case, you must map the container's port to the host in your Compose file and instruct the proxy to target `127.0.0.1:8080`.

![A Docker network cutaway shows Caddy and an app in separate containers on one private network, with the app’s published host port outside that boundary; no text.](https://cdn.rankpine.com/website/8df9bdef-394e-4e49-a723-5b18608373fb/article/bab58ed9-59ca-4e20-bc1d-2b244c19f723/2-ec34e386dc5d.webp)

## Step 2: Route APIs or Separate Apps

Single applications eventually grow into multiple services, such as a static frontend for visitors paired with a separate Node.js backend to handle API requests. You can split traffic between these distinct upstreams using either path-based routing or subdomains.

### Route an API Under a Specific Path

Path routing evaluates the URL requested by the browser and sends the traffic to different local ports based on the result. You configure this routing using handle blocks. 

```caddyfile
example.com {
    handle_path /api/* {
        reverse_proxy 127.0.0.1:8080
    }

    handle {
        reverse_proxy 127.0.0.1:3000
    }
}
```

The `handle_path` directive strips the matched prefix from the URL before forwarding the request. If a browser requests `example.com/api/users`, the upstream application on port 8080 receives a request for `/users`. This method works well when the backend application does not know it sits behind an `/api/` prefix.

If your backend expects the full `/api/users` path, use `handle /api/*`, which keeps the `/api` prefix; `handle_path` strips that prefix. A `handle` block with no matcher then acts as the fallback route, and its directives determine how requests that miss the API match are handled. For complex rules, the [handle directive documentation](https://caddyserver.com/docs/caddyfile/directives/handle) explains that `handle` blocks at the same nesting level are mutually exclusive.

### Give Each App a Subdomain

Path routing can introduce frontend routing bugs if relative links in HTML or JavaScript files do not account for the prefix. Assigning separate hostnames to each service avoids these issues.

```caddyfile
app.example.com {
    reverse_proxy 127.0.0.1:3000
}

api.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

Each hostname operates as an independent site block, prompting the server to provision separate certificates for `app.example.com` and `api.example.com`. Both subdomains must have DNS A records pointing to the server. This approach separates the two applications cleanly at the DNS level without requiring path manipulation.

## Step 3: Validate, Reload, and Test the Proxy

Applying a new configuration requires validating the syntax and reloading the service, because a typo can prevent Caddy from accepting the new configuration.

First, verify that the upstream application is running and accepting connections by executing this command from the same environment where the proxy operates:

```sh
curl -i http://127.0.0.1:3000/
```

If the application responds, the terminal displays its HTTP response headers and status code, which can be 200 OK. If the connection is refused, troubleshoot the application or the container network before modifying the proxy.

Next, validate the syntax of your configuration file without applying it. 

```sh
caddy validate --config ./Caddyfile
```

Use `caddy validate` to test whether a configuration file is valid; for Caddyfiles, `caddy adapt --validate` loads and provisions the adapted configuration without starting the server. The [command-line reference](https://caddyserver.com/docs/command-line) describes these commands and their flags.

Once the file passes validation, instruct the running process to reload the configuration. Reloading applies the changes gracefully without dropping active connections. If you installed the standard systemd service on Linux, use this command:

```sh
sudo systemctl reload caddy
```

Finally, test the public URL from an external network or a different machine. Adding the verbose flag lets you inspect the TLS handshake and the response headers.

```sh
curl -v https://example.com/
```

The verbose output confirms whether the certificate is valid, lists the protocol negotiated during the handshake, and displays the HTML returned by your upstream application.

With traffic flowing securely, you can integrate analytics directly. Rather than building complex tracking pipelines, add the Swetrix tracking script to your application's frontend. Because Swetrix operates entirely without cookies, you monitor pageviews, referral sources, and custom events while maintaining full GDPR compliance. The integration takes minutes and keeps your infrastructure lean.

## Troubleshoot Common Reverse Proxy Errors

A configuration mismatch typically results in a blank page, a gateway error, or a routing failure. You can isolate the problem by checking the specific symptoms.

### 502 Bad Gateway

A 502 error indicates the proxy received the request from the browser but could not establish a connection to the backend application. The proxy functions properly, but the upstream destination is missing or rejecting the traffic.

Check the upstream application logs to ensure the service has not crashed. If it remains active, verify the port bindings. A frequent mistake in Docker setups involves telling the proxy to target `127.0.0.1:3000` when the port was never published to the host using a `ports` array in the Compose file. Verify that the address matches the network architecture you deployed.

### SSL/TLS Connection Errors

If the browser displays a privacy warning or a certificate error, automatic provisioning may have failed, or the browser may be unable to validate the certificate.

Review the system logs using `sudo journalctl -u caddy --no-pager | less` and look for ACME challenge failures. If the logs show connection timeouts during the HTTP-01 challenge, check whether your firewall is blocking port 80 or your DNS records have propagated. If you use Cloudflare proxying and validation is failing, temporarily disable it to test whether it is interfering with Let's Encrypt validation.

### 404 Not Found on API Routes

If the primary application loads but API requests return 404 errors, the routing logic is misaligned with the backend code.

Check whether you used `handle` or `handle_path`. If your backend expects to receive `/api/v1/users`, but you used `handle_path /api/*`, the proxy stripped the prefix and requested `/v1/users`. The backend application cannot find that route and returns a 404. Switch back to `handle` to preserve the necessary prefix.

## WebSockets, Headers, and Client Tracking

Modern web applications often rely on real-time features and accurate client data. While older web servers require complex boilerplate to support WebSockets or pass visitor IPs to analytics platforms, the default Caddy configuration handles this automatically.

### WebSocket Support

WebSockets require the HTTP connection to upgrade to a persistent TCP stream. Many legacy servers require explicit configuration blocks with `Connection: Upgrade` headers to permit this transition. Caddy supports WebSocket upgrades transparently out of the box. If your application uses Socket.io or native WebSockets, the standard `reverse_proxy` directive passes the upgrade request without additional configuration flags.

### Forwarded Headers and Analytics

When a reverse proxy intercepts a request, the backend application sees the proxy's IP address instead of the visitor's IP address, obscuring geolocation data and complicating rate-limiting. 

To solve this, proxies append specific headers to the request before forwarding it. Caddy automatically sets `X-Forwarded-For` with the client's actual IP address, `X-Forwarded-Proto` to indicate whether the original request was HTTP or HTTPS, and `X-Forwarded-Host` with the requested domain. You do not need to add `header_up X-Forwarded-For {remote}` to your configuration block. The software ignores client-supplied values for these headers to prevent users from spoofing their IP addresses. For more context on manually overriding headers for complex architectures, read the [Caddy Reverse Proxy A Practical Guide](https://swetrix.com/blog/caddy-reverse-proxy).

Because Caddy processes these headers automatically, backend tools can use the visitor's IP address and original request details. If you deploy Swetrix to monitor product growth, its cookieless tracking script lets you measure user activity without placing cookies on visitors' devices.

---

**Understand your traffic without the compliance headache**  
Once your reverse proxy is routing traffic securely, you need to know how users interact with your application. [Swetrix](https://swetrix.com) provides powerful, cookieless analytics that track user journeys, custom events, and conversion funnels. Stay fully GDPR compliant, ditch the cookie banner, and get the product insights you need to grow. Start your free trial today.
