# NGINX Learning Notes — 15 December 2026

**Environment:** Ubuntu 24.04.5 LTS in WSL  
**NGINX version:** 1.24.0 (Ubuntu)  
**Practice website:** TechNova  
**Website URL:** `http://localhost:8080`  
**Website directory:** `/var/www/tech-company/`

> These notes cover only the topics discussed and commands inspected during the 15 December 2026 learning session. Commands listed under “Pending practice” were suggested but their results were not shared during this session.

---

## 1. NGINX worker processes and connection capacity

The NGINX configuration includes:

```nginx
worker_processes auto;

events {
    worker_connections 768;
    # multi_accept on;
}
```

### `worker_processes auto;`

- Tells NGINX to choose the worker-process count based on the available CPU processing units.
- In this environment, `nproc` returned `16`, and the earlier process inspection showed 16 NGINX worker processes.
- NGINX has a master process that manages the worker processes.

### `worker_connections 768;`

- Sets the maximum number of simultaneous connections a worker process can handle.
- With 16 workers, the simple configured total is `16 × 768 = 12,288` worker connection slots.
- This is a theoretical configuration figure, **not a guarantee of 12,288 simultaneous website users**. File-descriptor limits, memory, client behaviour, and connections to backend services also affect actual capacity.

### `multi_accept`

- The line `# multi_accept on;` is commented out, so it is not enabled by this configuration.
- `multi_accept` controls whether a worker accepts multiple new connections when notified that connections are available, rather than accepting one at a time.

---

## 2. NGINX event-driven architecture and `epoll`

NGINX uses an event-driven model. A worker can monitor many connections and respond when those connections are ready for reading or writing. It does not need to create a separate process for every client connection.

### What is `epoll`?

- `epoll` is a Linux kernel mechanism for monitoring many file descriptors.
- It reports when monitored descriptors are ready for I/O, such as when socket data can be read or written.
- On Linux, NGINX normally selects `epoll` automatically when it is available, unless another event method is explicitly configured.
- The event method is a runtime choice; it is not necessarily displayed as a `--with-...` build option.

The `events` block inspected earlier contained `worker_connections 768;` and a commented-out `multi_accept` line. No explicit `use` directive had been shown.

**Important distinction:** `epoll` monitors I/O readiness; `worker_connections` sets a worker's connection limit; `worker_processes` controls how many worker processes are started.

---

## 3. File descriptors and NGINX limits

A **file descriptor** is an operating-system handle used by a process to refer to an open resource. NGINX uses file descriptors for client sockets, website files, log files, and connections to backend applications.

The number of connections NGINX can handle is therefore affected by both `worker_connections` and the available file descriptors.

### Commands used and findings

| Command / inspection | Result | What it tells us |
|---|---:|---|
| `ulimit -n` | `10240` | Open-file limit for the interactive shell; it is not automatically the NGINX worker's limit. |
| `cat /proc/209/limits \| grep "Max open files"` | Soft `1024`, hard `1048576` | Actual limits shown for worker PID 209. |
| `sudo cat /proc/208/limits \| grep "Max open files"` | Soft `1024`, hard `1048576` | Actual limits shown for master PID 208. |
| `sudo systemctl show nginx --property=LimitNOFILE` | `LimitNOFILE=1048576` | The service's hard open-file limit property. |
| `sudo systemctl show nginx -p LimitNOFILE -p LimitNOFILESoft` | Hard `1048576`, soft `1024` | Confirms the service has different soft and hard limits. |
| `sudo systemctl show --property=DefaultLimitNOFILE` | `DefaultLimitNOFILE=1048576` | systemd manager's reported default hard open-file limit. |
| `sudo cat /proc/1/limits \| grep "Max open files"` | Soft `1048576`, hard `1048576` | Limits shown for PID 1, the systemd process in this environment. |

### Soft limit versus hard limit

- **Soft limit:** The limit currently enforced for the process.
- **Hard limit:** The ceiling to which the soft limit may be raised, subject to permissions and system rules.

For the running NGINX master and worker inspected:

- Soft limit: `1024`
- Hard limit: `1048576`

The interactive shell's `10240` value is separate from the NGINX service's effective process limits.

### `worker_rlimit_nofile`

This NGINX directive controls the maximum number of open file descriptors for worker processes. It belongs in the **main configuration context**, outside the `events` and `http` blocks. For example:

```nginx
worker_rlimit_nofile 8192;
```

The following command was used to look for an explicit setting:

```bash
sudo nginx -T | grep worker_rlimit_nofile
```

No matching directive was printed, so `worker_rlimit_nofile` was not explicitly present in the effective NGINX configuration inspected.

### systemd service inspection

The service file was inspected with:

```bash
sudo systemctl cat nginx
```

The unit was located at `/usr/lib/systemd/system/nginx.service`. Important entries included:

| Entry | Purpose |
|---|---|
| `Type=forking` | NGINX starts as a background daemon. |
| `PIDFile=/run/nginx.pid` | Identifies the master process through its PID file. |
| `ExecStartPre` | Tests the configuration before startup. |
| `ExecStart` | Starts NGINX. |
| `ExecReload` | Requests an NGINX configuration reload. |
| `ExecStop` | Requests a graceful NGINX shutdown. |
| `TimeoutStopSec=5` | Sets the service stop timeout. |

The displayed unit file did not contain an explicit `LimitNOFILE=` line. The service properties nevertheless showed a soft limit of `1024` and a hard limit of `1048576`. The exact source of the service's soft-limit value was not established during this session, so no configuration change was made.

---

## 4. Inspecting the NGINX build options

Command used:

```bash
nginx -V 2>&1 | grep -o "with-.*"
```

Some relevant build options found in the output:

| Build option | What it provides |
|---|---|
| `--with-http_ssl_module` | HTTP SSL/TLS support, used for HTTPS configuration. |
| `--with-http_v2_module` | HTTP/2 support. |
| `--with-http_stub_status_module` | Basic NGINX status information. |
| `--with-http_realip_module` | Support for setting the client address from trusted proxy information. |
| `--with-threads` | Thread-pool support for certain operations. |
| `--with-pcre-jit` | Just-in-time compilation support for regular-expression processing. |

Having a module compiled into NGINX does **not** mean that its feature is automatically enabled for the website. It may still require configuration.

---

## 5. NGINX service logs with `journalctl`

Command used:

```bash
sudo journalctl -u nginx -n 30 --no-pager
```

This displays the latest 30 systemd journal entries for the NGINX service without opening the interactive pager.

Log messages observed included:

- `Starting nginx.service` — systemd began starting NGINX.
- `Started nginx.service` — NGINX started successfully.
- `Reloading nginx.service` — systemd began reloading NGINX.
- `Reloaded nginx.service` — the reload operation completed.
- `Stopping nginx.service` / `Stopped nginx.service` — the service was stopped.
- `[notice] ... signal process started` — NGINX reported that the reload signal process had started.

These logs show service lifecycle activity. They do not by themselves identify the active NGINX event mechanism.

---

## 6. HTTP Keep-Alive

HTTP Keep-Alive allows multiple HTTP requests to reuse a persistent TCP connection rather than establishing a new TCP connection for every request.

For example, a browser loading a website may request the HTML page and then several other resources. Reusing a connection can reduce repeated connection-establishment overhead.

### Directives inspected

Command used:

```bash
sudo nginx -T 2>&1 | grep -E "keepalive_timeout|keepalive_requests"
```

No matching lines were printed. This means these directives were not explicitly set in the effective configuration inspected; NGINX's defaults apply.

For the NGINX 1.24.0 version used in this session:

| Directive | Default | Meaning |
|---|---:|---|
| `keepalive_timeout` | `75s` | How long an idle client connection is kept open. |
| `keepalive_requests` | `1000` | Maximum number of requests allowed over one keep-alive connection before it is closed. |

HTTP/1.1 persistent connections are enabled by default unless connection handling is configured otherwise.

---

## 7. HTTP protocol versions

There is no HTTP/1.2. The commonly used versions are HTTP/1.0, HTTP/1.1, HTTP/2, and HTTP/3.

| Version | Main idea |
|---|---|
| HTTP/1.0 | Earlier version; connections were generally closed after a response unless persistence was negotiated. |
| HTTP/1.1 | Persistent connections are supported by default, allowing connection reuse. |
| HTTP/2 | Supports multiplexing multiple request/response streams over one TCP connection. |
| HTTP/3 | Uses QUIC over UDP rather than TCP. |

### TechNova's current protocol configuration

The current TechNova server block listens on port `8080` using plain HTTP. It does not contain an HTTPS listener or an HTTP/2 configuration.

The NGINX build includes `--with-http_v2_module`, which means HTTP/2 support is available in the build, but it has not been enabled for TechNova. HTTP/3 has not been configured.

A command to explicitly check an HTTP/1.1 response is:

```bash
curl -I --http1.1 http://localhost:8080/
```

The expected first response line for a successful request is similar to:

```text
HTTP/1.1 200 OK
```

---

## 8. Useful commands from this session

```bash
# Check the current shell's open-file limit
ulimit -n

# Inspect a running process's open-file limits
sudo cat /proc/209/limits | grep "Max open files"

# Inspect NGINX service open-file limits
sudo systemctl show nginx -p LimitNOFILE -p LimitNOFILESoft

# Inspect systemd's reported default open-file limit
sudo systemctl show --property=DefaultLimitNOFILE

# Inspect the NGINX systemd unit and overrides
sudo systemctl cat nginx

# Inspect NGINX build options
nginx -V 2>&1 | grep -o "with-.*"

# Read recent NGINX service logs
sudo journalctl -u nginx -n 30 --no-pager

# Check whether Keep-Alive directives are explicitly configured
sudo nginx -T 2>&1 | grep -E "keepalive_timeout|keepalive_requests"

# Check the HTTP/1.1 response from TechNova
curl -I --http1.1 http://localhost:8080/
```

---

## 9. Pending practical checks

The following were proposed during the session, but their outputs were not shared yet:

1. Inspect the full effective `events` block:

   ```bash
   sudo nginx -T 2>&1 | grep -A 10 "^events"
   ```

2. Test whether two HTTP/1.1 requests reuse the same connection:

   ```bash
   curl --http1.1 -v -o /dev/null http://localhost:8080/ -o /dev/null http://localhost:8080/about.html
   ```

3. Confirm the HTTP/1.1 response line:

   ```bash
   curl -I --http1.1 http://localhost:8080/
   ```

**No NGINX configuration changes were made as part of the file-descriptor investigation or Keep-Alive discussion.**

---

## 10. Key takeaways

- `worker_processes`, `worker_connections`, and file-descriptor limits affect NGINX connection handling in different ways.
- `epoll` is a Linux I/O event-notification mechanism used by NGINX's event-driven architecture when selected.
- The shell's `ulimit -n` does not necessarily match the limits of a systemd-managed NGINX process.
- A process has separate soft and hard resource limits.
- NGINX build support for a module does not automatically enable that feature in a website's configuration.
- `journalctl` helps inspect NGINX service startup, reload, and shutdown events.
- HTTP/1.1 supports persistent connections; HTTP/2 adds multiplexing; HTTP/3 uses QUIC over UDP.
- TechNova remains a static website served over plain HTTP on port `8080`.



# Forward Proxy and Reverse Proxy

## 1. What is a proxy server?

A **proxy server** is an intermediary between two systems. Instead of communicating directly, one system sends its request through the proxy, and the proxy handles communication with the destination.

The two common types are:

- **Forward proxy** — represents or serves the client side.
- **Reverse proxy** — represents or serves the server side.

The main difference is whose side the proxy sits on and what it is designed to protect or manage.

---

## 2. Forward Proxy

A **forward proxy** sits between clients and the websites or services they want to access. The client sends its request to the proxy, and the proxy forwards the request to the destination server.

### Request flow

```text
Client computer
      |
      | 1. Request to visit a website
      v
Forward Proxy
      |
      | 2. Forwards the request
      v
Internet / Destination website
      |
      | 3. Sends the response
      v
Forward Proxy
      |
      | 4. Returns the response
      v
Client computer
```

### Example

Imagine an organisation has 100 employee computers. The organisation wants internet access to pass through one controlled gateway.

Instead of every computer connecting directly to websites, employees' requests go through a forward proxy.

The proxy can apply the organisation's internet-access rules before forwarding requests.

### Common uses

1. **Access control:** Allow or block access to selected websites.
2. **Privacy at the destination:** The destination generally sees the proxy's public IP address rather than the client's direct public IP address. This does not guarantee anonymity.
3. **Filtering:** Apply organisation policies to web requests.
4. **Caching:** Cache eligible responses to reduce repeated downloads and bandwidth use.
5. **Monitoring:** Record or audit requests according to the organisation's policies and applicable privacy rules.

### Where is it commonly used?

- Corporate and campus networks.
- Managed internet gateways.
- Content filtering systems.
- Some privacy and web-access services.

---

## 3. Reverse Proxy

A **reverse proxy** sits in front of one or more backend servers. Clients connect to the reverse proxy, and the reverse proxy forwards each request to an appropriate backend server.

The client communicates with the reverse proxy as though it were the website's server. The backend server may not be directly exposed to the public internet.

### Request flow

```text
Client / Web browser
        |
        | 1. Request for the application
        v
   Reverse Proxy
        |
        | 2. Selects a backend and forwards request
        v
   Backend application
        |
        | 3. Sends response
        v
   Reverse Proxy
        |
        | 4. Returns response to client
        v
Client / Web browser
```

### Example

Suppose a company hosts an application with these backend services:

- Website frontend: `127.0.0.1:3000`
- Python / FastAPI application: `127.0.0.1:8000`
- Another application service: `127.0.0.1:9000`

NGINX can listen on the public HTTP/HTTPS ports and forward requests to the appropriate backend based on the URL path or hostname.

For example:

```text
https://example.com/        -> frontend on 127.0.0.1:3000
https://example.com/api/    -> API on 127.0.0.1:8000
https://admin.example.com/  -> admin service on 127.0.0.1:9000
```

### Common uses

1. **Backend protection:** Keep application servers off direct public exposure where appropriate.
2. **Load balancing:** Distribute requests across multiple backend servers.
3. **TLS termination:** Handle HTTPS certificates and encryption at the proxy, then communicate with a backend using the configured secure or internal connection.
4. **Routing:** Send requests to different services based on hostname, URL path, or other rules.
5. **Caching and compression:** Cache eligible responses and compress responses before sending them to clients.
6. **Centralised controls:** Apply request limits, security headers, and logging at one entry point.

### Where is it commonly used?

- Web application hosting.
- Microservices architectures.
- API gateways and application entry points.
- Applications with multiple backend servers.
- Production deployments using NGINX, HAProxy, or cloud load balancers.

---

## 4. Forward Proxy vs Reverse Proxy

| Comparison | Forward proxy | Reverse proxy |
|---|---|---|
| Sits in front of | Clients | Backend servers |
| Represents | The client side | The server side |
| Main purpose | Controls or mediates clients' outbound access | Receives inbound traffic and forwards it to backend services |
| Typical direction | Client → proxy → internet/server | Client → proxy → backend server |
| Destination usually sees | The forward proxy as the connecting client | The reverse proxy as the connecting client to the backend |
| Common features | Filtering, access policy, outbound caching | Load balancing, TLS termination, routing, caching, backend protection |
| Example software | Squid | NGINX, HAProxy, Apache HTTP Server |

**Easy way to remember:**

- Forward proxy: proxy for the **client**.
- Reverse proxy: proxy for the **server**.

---

## 5. How NGINX works as a reverse proxy

NGINX is commonly used as a reverse proxy. The `proxy_pass` directive tells NGINX where to send a request.

### Example architecture

```text
Browser
   |
   | http://localhost:8081
   v
NGINX reverse proxy (port 8081)
   |
   | proxy_pass http://127.0.0.1:8000
   v
Backend application (port 8000)
```

In this example, the backend application must already be running and listening on `127.0.0.1:8000`.

### Example NGINX server configuration

This is an example configuration only. It does not need to be added to the existing TechNova site unless you are doing the reverse-proxy practical.

```nginx
server {
    listen 8081;
    server_name localhost;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Explanation of the directives

| Directive / variable | Purpose |
|---|---|
| `listen 8081;` | Makes NGINX listen on port 8081 for this example. |
| `server_name localhost;` | Matches requests addressed to `localhost`. |
| `location /` | Matches requests under the root URL path. |
| `proxy_pass` | Forwards the request to the backend application. |
| `proxy_set_header Host $host;` | Passes the original request host to the backend. |
| `X-Real-IP $remote_addr` | Passes the client IP address observed by NGINX. |
| `X-Forwarded-For $proxy_add_x_forwarded_for` | Preserves/appends the forwarded client IP chain. |
| `X-Forwarded-Proto $scheme` | Tells the backend whether the original request used HTTP or HTTPS. |

The backend should trust forwarded headers only from known, trusted proxy servers. Otherwise, a client may be able to supply misleading header values.

### Basic configuration workflow

After creating or editing an NGINX configuration file:

```bash
sudo nginx -t
```

This tests the configuration syntax and validity.

If the test succeeds, reload NGINX:

```bash
sudo systemctl reload nginx
```

Then test the reverse-proxy URL, provided the backend application is running:

```bash
curl -i http://localhost:8081/
```

A successful proxy setup should return the response generated by the backend application. If the backend is not running or is unreachable, NGINX commonly returns a `502 Bad Gateway` response.

---

## 6. Can NGINX act as a forward proxy?

NGINX is primarily used as a web server and reverse proxy. Its standard open-source HTTP proxy module is designed to proxy requests to upstream servers; it is not a general-purpose forward proxy with full support for ordinary browser proxying and HTTPS `CONNECT` tunnelling out of the box.

A dedicated forward-proxy solution such as **Squid** is generally a more suitable choice when an organisation needs managed outbound web access, access-control lists, and HTTP/HTTPS proxy functionality.

Do not assume that adding `proxy_pass` to an NGINX `server` block creates a complete forward proxy. `proxy_pass` is commonly used for reverse-proxying to an upstream application.

---

## 7. Important points to remember

- A proxy is an intermediary that forwards communication between systems.
- A forward proxy is positioned on the client side and manages outbound requests.
- A reverse proxy is positioned in front of backend servers and manages inbound requests.
- NGINX is widely used as a reverse proxy.
- `proxy_pass` forwards requests from NGINX to an upstream backend.
- Reverse proxies can provide routing, load balancing, TLS termination, caching, compression, and centralised access controls.
- A reverse proxy does not automatically make an application secure; backend access, forwarded headers, TLS, authentication, and firewall rules still need correct configuration.

