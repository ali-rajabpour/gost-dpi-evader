# GOST DPI-Resistant HTTPS Proxy

> *"The internet is a right, not a privilege. Access to information should never
> be gated by borders, firewalls, or censorship. This project exists to help
> restore that right — one encrypted packet at a time."*

A lightweight encrypted proxy you deploy on [Dokploy](https://dokploy.com/) with
nothing but a domain and a few env vars. Traffic leaves your machine as ordinary
HTTPS to a real domain with a valid Let's Encrypt certificate, so to a DPI box it
is indistinguishable from you visiting a normal website.

An optional [standard HTTPS proxy](#optional-standard-https-proxy-not-dpi-resistant)
can be switched on for apps that only understand regular proxies, such as
[9router](https://github.com/decolua/9router)'s Proxy Pools. It is locked to an
IP allowlist and is **not** DPI-resistant.

**Author:** Ali Rajabpour Sanati — [Rajabpour.com](https://rajabpour.com)

**License:** MIT — free forever, for everyone. See [LICENSE](LICENSE).

## How it works

```
client (gost)  ──HTTPS/WSS──▶  Traefik (TLS, Let's Encrypt)  ──mws──▶  gost-tunnel
   local proxy      :443            Dokploy edge, your domain      :8080   container
```

- **gost** speaks a multiplexed WebSocket (`mws`) proxy on a secret path.
- **Traefik** (built into Dokploy) terminates real TLS on your domain and only
  forwards requests that match `Host + secret path`. Everything else 404s, so
  probing the bare domain reveals nothing.
- **DPI resistance** comes from the outer layer being genuine HTTPS/WSS to a
  domain with a valid cert — no custom TLS fingerprint, no self-signed cert, no
  odd port. The multiplex (`mws`) also cuts handshakes, so it stays fast.

## Prerequisites

- A Dokploy server (with its default Traefik + `letsencrypt` resolver).
- A domain whose A record points at the Dokploy host (or at a CDN that
  proxies to the Dokploy host).
- `gost` v3 on your client machine — https://github.com/go-gost/gost/releases
  - macOS: `brew install gost`
  - Linux: download the tarball from the releases page, extract, and move
    the `gost` binary to `/usr/local/bin/`.
  - The `dokploy-network` Docker network must exist (Dokploy creates it by
    default).

## Deploy (Dokploy)

1. Create a new **Compose** service in Dokploy, source this repo.
2. Open the **Environment** tab, paste `env-example`, fill in real values:

   | Var              | What                                             |
   |------------------|--------------------------------------------------|
   | `DOMAIN`         | Domain routed to the proxy (`proxy.example.com`) |
   | `PROXY_USER`     | Proxy username                                   |
   | `PROXY_PASSWORD` | Proxy password (`openssl rand -hex 16`)          |
   | `WS_PATH`        | Secret path, leading `/` (`echo "/$(openssl rand -hex 8)"`) |
   | `CERT_RESOLVER`  | `letsencrypt` (default) or empty for a custom cert uploaded via Dokploy UI |
   | `MAX_CONNECTIONS`| Simultaneous connections allowed per proxy service (default `256`) |
   | `GOST_IMAGE`     | Optional image/tag override                      |

   The `HTTPS_PROXY_*` variables are optional — see
   [the HTTPS proxy section](#optional-standard-https-proxy-not-dpi-resistant).

3. Point the domain in Dokploy's domain settings to port `8080` (or let the
   labels handle it — they already do).
4. **Deploy.** If `CERT_RESOLVER=letsencrypt`, wait for the cert to issue
   (first request may lag a few seconds). If `CERT_RESOLVER` is empty, make
   sure a custom cert for `DOMAIN` is already uploaded in Dokploy's
   **Certificates** section.
5. If using a CDN (Cloudflare, etc.), enable WebSocket support in the CDN
   settings. The CDN must also proxy HTTP (port 80) to the origin so Let's
   Encrypt's ACME HTTP-01 challenge can reach Traefik for cert renewals.

## Client setup

Run gost locally to expose a plain proxy that forwards through the tunnel.

Local **HTTP** proxy on `127.0.0.1:8080`:

```bash
gost -L "http://127.0.0.1:8080" \
     -F "mwss://PROXY_USER:PROXY_PASSWORD@DOMAIN:443?path=WS_PATH"
```

Local **SOCKS5** proxy on `127.0.0.1:1080`:

```bash
gost -L "socks5://127.0.0.1:1080" \
     -F "mwss://PROXY_USER:PROXY_PASSWORD@DOMAIN:443?path=WS_PATH"
```

`mwss` = `mws` over TLS. The cert is validated against `DOMAIN`, so no insecure
flags are needed. Point your app at the local proxy:

```bash
curl -x http://127.0.0.1:8080 https://api.ipify.org   # should show the server IP
```

## Optional: standard HTTPS proxy (not DPI-resistant)

Some apps can only use a regular `http://`, `https://` or `socks5://` proxy and
cannot run a gost client. [9router](https://github.com/decolua/9router)'s Proxy
Pools are one example. For those, this stack can also publish a standard HTTPS
proxy, so a server you own can send its traffic out through this server's IP:

```
allowed server  ──HTTPS proxy──▶  Traefik :443 (TLS, IP allowlist)  ──PROXY protocol──▶  https-proxy
 e.g. 9router      your subdomain     HostSNI router, conn cap                         :8081 container
```

> **This is not DPI-resistant.** It is an ordinary proxy on its own hostname,
> recognisable to anything inspecting the traffic. Use it between servers you
> control, not to get through censorship — that is what the mws tunnel is for.

It stays off until you enable it, and it does not change the mws tunnel.

### Enable it

1. **Create a DNS-only record.** Add an A record for a new subdomain (for
   example `px.example.com`) pointing at this server. If you use Cloudflare,
   set it to **DNS only (grey cloud)**. This reveals the server's IP for that
   hostname. Behind Cloudflare's proxy (orange cloud) it cannot work:

   - Cloudflare rejects proxy `CONNECT` requests, so the proxy never answers.
   - Every caller would arrive from a Cloudflare IP, so the IP allowlist could
     not tell your server from anyone else.
   - Cloudflare terminates TLS, so it would read the proxy credentials.

   **Why a second hostname?** The mws tunnel's `DOMAIN` is normally
   orange-clouded, which this proxy cannot be, and one hostname cannot be both.
   On Traefik's side, a TCP route claims every TLS connection for its
   hostname, which would also swallow the tunnel's web route. A subdomain is
   free — it is just one more DNS record. If you only use the HTTPS proxy, the
   tunnel still needs `DOMAIN` set, but nothing has to point at it.

   **Using a Cloudflare Origin certificate? Use a nested subdomain.** Many
   Dokploy setups upload a Cloudflare Origin wildcard certificate
   (`*.example.com`) so orange-clouded sites work. That certificate breaks the
   HTTPS proxy in two ways:

   - Traefik only asks Let's Encrypt for a certificate when no uploaded
     certificate already covers the hostname. `*.example.com` covers
     `px.example.com`, so Traefik serves the Origin certificate instead.
   - Cloudflare Origin certificates are trusted only by Cloudflare's own
     servers. With the grey cloud your client connects straight to the server,
     sees that certificate, and rejects it. 9router cannot be told to skip the
     check.

   A wildcard matches exactly one label, so `*.example.com` does **not** cover
   `outbound.go.example.com`. Pick a two-level name like that and Traefik gets
   a normal, publicly trusted Let's Encrypt certificate for it. Without a
   wildcard certificate on the server, any subdomain works.
2. **Set the environment** in Dokploy and redeploy:

   | Var                       | What |
   |---------------------------|------|
   | `HTTPS_PROXY_ENABLED`     | `true` publishes it through Traefik. `false` (default) keeps it unreachable. |
   | `HTTPS_PROXY_DOMAIN`      | The DNS-only subdomain from step 1. Must differ from `DOMAIN`. |
   | `HTTPS_PROXY_ALLOWED_IPS` | Who may connect: comma-separated IPs or CIDRs, **no spaces** (`203.0.113.10,198.51.100.0/24`). Empty means nobody. |
   | `HTTPS_PROXY_USER`        | Optional. Defaults to `PROXY_USER`. |
   | `HTTPS_PROXY_PASSWORD`    | Optional. Defaults to `PROXY_PASSWORD`. Separate credentials are recommended: when `DOMAIN` is orange-clouded Cloudflare can read the mws credentials, while these stay off Cloudflare because `HTTPS_PROXY_DOMAIN` is DNS-only. |
   | `MAX_CONNECTIONS_PER_IP`  | Simultaneous connections allowed from each allowed IP (default `128`). Every allowed IP gets its own budget. |

   `CERT_RESOLVER` and `MAX_CONNECTIONS` (the total for the service) apply here too. With
   `CERT_RESOLVER=letsencrypt`, Traefik requests a certificate for
   `HTTPS_PROXY_DOMAIN` on the first connection.

3. **Use it** from an allowed server:

   ```
   https://HTTPS_PROXY_USER:HTTPS_PROXY_PASSWORD@HTTPS_PROXY_DOMAIN:443
   ```

   Check it from that server:

   ```bash
   curl -x "https://USER:PASSWORD@px.example.com:443" https://api.ipify.org   # prints this server's IP
   ```

### Use it with 9router

In the 9router dashboard, open **Proxy Pools** and add a pool:

- **Proxy URL:** `https://HTTPS_PROXY_USER:HTTPS_PROXY_PASSWORD@HTTPS_PROXY_DOMAIN:443`
- **Strict proxy:** on, so a failed proxy never falls back to a direct connection.
- **Active:** on.

Proxy URL format:

```
https://<user>:<password>@<host>:443
  │       │       │          │     └─ always 443, Traefik's HTTPS entrypoint
  │       │       │          └─ HTTPS_PROXY_DOMAIN, e.g. outbound.example.com
  │       │       └─ HTTPS_PROXY_PASSWORD (or PROXY_PASSWORD if unset)
  │       └─ HTTPS_PROXY_USER (or PROXY_USER if unset)
  └─ https: TLS to the proxy itself. Not http:// and not socks5://
```

Example: `https://3f9a1c0e7b2d4a61:9d8e7f6a5b4c3d2e1f0a9b8c7d6e5f4a@outbound.example.com:443`

Values from `openssl rand -hex` need no escaping. Any other `@ : / ? #` in the
user or password must be percent-encoded (`@` → `%40`, `:` → `%3A`).

Press **Test** — it should report this server's IP. Then open the provider
account that should leave through this server and select the pool. 9router
only has to be allowed in `HTTPS_PROXY_ALLOWED_IPS`; nothing else changes on
the 9router side.

### How it is protected

- **IP allowlist, enforced twice.** Traefik drops callers outside
  `HTTPS_PROXY_ALLOWED_IPS` before they reach gost. Traefik then passes the
  real caller IP to gost over PROXY protocol, and gost's own admission list
  checks it again. If that header ever goes missing, every caller looks like
  Traefik and is refused — the failure is closed, not open.
- **Probe resistance.** A caller that gets past the allowlist but sends wrong
  or no credentials receives a plain `404`, not a proxy login prompt.
- **Connection caps.** Each allowed IP may hold at most
  `MAX_CONNECTIONS_PER_IP` connections, and the service at most
  `MAX_CONNECTIONS` in total. The allowlist decides *who* gets in; the caps
  only stop an allowed client from exhausting the server. A busy client like
  9router opens one connection per in-flight request, so raise the per-IP cap
  if it starts seeing refused connections.
- **Toggle.** With `HTTPS_PROXY_ENABLED=false` Traefik does not route to it at
  all.

Its limits:

- Any allowed caller holding the credentials can reach other containers on
  `dokploy-network`, not only the internet. Allow servers you control only.
- Certificate transparency logs publish every Let's Encrypt hostname, so
  expect scanners to find `HTTPS_PROXY_DOMAIN`. The allowlist is what keeps
  them out.

## Security notes

- Keep `WS_PATH` and credentials secret — they are the only thing between the
  public internet and an open proxy.
- Rotate `PROXY_PASSWORD` / `WS_PATH` if leaked; redeploy to apply.
- Both containers run as an unprivileged user with a read-only filesystem, all
  Linux capabilities dropped, `no-new-privileges`, and caps of 128 MB memory
  and 64 processes.
- A failed proxy login gets a plain `404` on both services (probe resistance).
- Each service accepts at most `MAX_CONNECTIONS` simultaneous connections; the
  HTTPS proxy also limits each caller IP to `MAX_CONNECTIONS_PER_IP`.

## Updating

Bump the tag in `docker-compose.yml` (or set `GOST_IMAGE`) and redeploy. Latest
tags: https://hub.docker.com/r/gogost/gost/tags — pin a version rather than
`latest` for reproducible deploys.

## Troubleshooting

| Symptom                          | Check                                              |
|----------------------------------|----------------------------------------------------|
| 404 from the domain root         | Expected — you must hit `WS_PATH`.                 |
| Client can't connect             | `path=` matches `WS_PATH` exactly (leading `/`).   |
| TLS / cert errors                | A record resolves to Dokploy (or CDN proxies to it); cert finished issuing.|
| Auth failures                    | No `: / @ ? #` in the password (breaks the URL). A wrong password returns `404`, not `407`. |
| WebSocket upgrade fails          | CDN WebSocket support not enabled.                 |
| Cert renewal fails               | CDN not proxying port 80 to origin (ACME HTTP-01). |
| `i/o timeout` on client          | DNS not resolving `DOMAIN`; check `/etc/resolv.conf`. |
| HTTPS proxy: connection closed immediately | Caller IP not in `HTTPS_PROXY_ALLOWED_IPS`, or the list contains spaces. |
| HTTPS proxy: works, then some requests are refused under load | Caller hit `MAX_CONNECTIONS_PER_IP` or `MAX_CONNECTIONS`; raise it and redeploy. |
| HTTPS proxy: TLS error / wrong cert | `HTTPS_PROXY_DOMAIN` is orange-clouded in Cloudflare, or its A record does not point at this server. |
| HTTPS proxy: certificate not trusted, Let's Encrypt never issues one | A wildcard certificate uploaded to Dokploy (e.g. a Cloudflare Origin `*.example.com`) covers `HTTPS_PROXY_DOMAIN`, so Traefik serves it instead of requesting Let's Encrypt. Use a nested name such as `outbound.go.example.com`, which the wildcard does not match. |
| HTTPS proxy: `404` through the proxy | Wrong `HTTPS_PROXY_USER` / `HTTPS_PROXY_PASSWORD`. |
| HTTPS proxy: every caller refused | `HTTPS_PROXY_ENABLED` is not `true`, or Traefik stopped sending PROXY protocol (see the comment in `docker-compose.yml`). |
