---
title: "Setting up routes and subdomains on an Uberspace asteroid"
date: "2026-12-15"
draft: false
tags:
  - selfhosting
---

Here's some advice for how to have your services running on specific routes (like `https://example.uber.space/flux`) and subdomains (like `https://nextcloud.example.uber.space/`) on your Uberspace asteroid. That stuff is probably in the [Uberspace manual](https://u7manual.uberspace.de/), but I had a bit of a hard time getting things set up with the info I found there, because those docs kind of assume you are only running one service/software on your asteroid (that's your Uberspace server). So here's my addendum:

## Routes

There's basically two cases for this:

- You have a backend service running on a certain port and you want to point a specific route like `https://example.uber.space/flux` to point to whatever port that software -- in this case, say, [Miniflux](https://u7lab.uberspace.de/guide_miniflux/) -- is running on. Confirm that your service is running (e.g. on port 9000) and it's as simple as running `uberspace web backend set /flux --http --port 9000` on your asteroid.

- But then there's full-stack PHP software like the URL shortener [YOURLS](https://u7lab.uberspace.de/guide_yourls/), which you will install into a folder like `/var/www/virtual/example/html/yourls`. Now you need to tell Uberspace to run an HTTP server for the `/yourls` route and handle all the PHP files. If you cloned yourls into the correct folder (named like your desired route), you can now set up an Apache server for this folder by running: `uberspace web backend set /yourls --apache`. YOURLS will now be available under `https://example.uber.space/yourls`.

## Subdomains

In order to create subdomains you do mostly the same.

- If it's a backend service like Miniflux, just run `uberspace web backend set nextcloud.example.uber.space --http --port 9000`.

- If it's a PHP service like [Nextcloud](https://u7lab.uberspace.de/guide_nextcloud/) and you want it to be accessible via `https://nextcloud.example.uber.space`, instead of downloading the files to a new folder inside `/var/www/virtual/example/html/`, you create a new folder called `nextcloud.example.uber.space` inside of `/var/www/virtual/example/` and put all the Nextcloud files in there. Now in order to set up an Apache server for the subdomain, you run `uberspace web backend set nextcloud.example.uber.space --apache`.

And that's it! Actually, it's pretty straightforward. I think most confusion steams from the fact that the Uberspace docs tell you to put everything into `/var/www/virtual/example/html/` folder, which is the correct way, if you want to have some software accessible through the root URL (`https://example.uber.space` in our case). But if you're running several softwares in parallel on your asteroid, routes and subdomains are the way.

<!--

Yes—not only is this possible on Uberspace 7, Uberspace’s architecture actually makes locking down your services very clean once you remove them from the public frontend.

Because Uberspace is shared hosting without `root` access or kernel `/dev/net/tun` privileges, **standard WireGuard or OpenVPN daemons will not run directly** on an asteroid. However, you have several great options—including **Tailscale in userspace mode**, **SSH tunnels**, **Cloudflare Tunnels (Zero Trust)**, or **`oauth2-proxy`**.

---

### Step 1: Take your services off the public internet

On Uberspace 7, every account runs inside its own isolated **Linux network namespace** with its own private `127.0.0.1` loopback interface. Meanwhile, Uberspace’s firewall blocks all incoming traffic except ports `80`/`443` (handled by Uberspace’s shared `nginx`) and `22` (SSH).

As noted in the manual you linked, `uberspace port add` and `uberspace web backend set` only work if your app binds to `0.0.0.0` or `::`. To make a service **100% private**:

1. **Remove the public exposure:**
   * If you opened a firewall port: `uberspace port del <port>`
   * If you configured a web backend: `uberspace web backend del / --http` (or the path/domain you used)
2. **Bind your service to `127.0.0.1` (localhost) instead of `0.0.0.0` / `::`.**
   * Because of Uberspace's network namespaces, a process listening on `127.0.0.1` is **only reachable from inside your own Uberspace account**—neither the internet, nor Uberspace's shared `nginx`, nor other users on the same server can connect to it.

Once your services are bound to `127.0.0.1`, pick one of the access methods below.

---

### Option 1: Tailscale in Userspace Mode (Closest to a private WireGuard VPN)

Even without `root` or `/dev/net/tun`, **Tailscale** works on Uberspace using `--tun=userspace-networking`. Combined with `tailscale serve`, you can expose your `127.0.0.1` services over WireGuard-encrypted connections *only* to devices in your personal Tailnet, complete with valid `https://...ts.net` TLS certificates.

1. **Download the static Tailscale Linux `amd64` binaries** into `~/opt/tailscale` and symlink `tailscale` and `tailscaled` into `~/bin/`.
2. **Run `tailscaled` via `supervisord`** in `~/etc/services.d/tailscaled.ini`:
   ```ini
   [program:tailscaled]
   command=%(ENV_HOME)s/bin/tailscaled --tun=userspace-networking --state=%(ENV_HOME)s/tailscale/tailscaled.state --socket=%(ENV_HOME)s/tailscale/tailscaled.sock
   autostart=yes
   autorestart=yes
   ```
   *(Make sure `mkdir -p ~/tailscale` exists, then run `supervisorctl reread && supervisorctl update`.)*
3. **Authenticate your asteroid:**
   ```bash
   tailscale --socket=$HOME/tailscale/tailscaled.sock up
   ```
4. **Expose your `127.0.0.1` web services privately to your Tailnet:**
   ```bash
   # Serves http://127.0.0.1:8080 over HTTPS on https://<node>.<tailnet>.ts.net
   tailscale --socket=$HOME/tailscale/tailscaled.sock serve --bg 8080
   ```
   *(You can also map different local ports to different HTTPS ports like `--https=8443`, or different paths, or use `--tcp` for raw TCP ports. Note: in non-root userspace mode, proxy to TCP/HTTP ports on `127.0.0.1` rather than Unix domain sockets.)*

* **Pros:** True WireGuard mesh VPN; works seamlessly on phones/laptops; no public endpoints exposed on Uberspace at all. (You can also self-host the control plane with Headscale if you prefer not to rely on Tailscale's coordination server.)
* **Cons:** Because Uberspace sits behind CGNAT and `tailscaled` runs in userspace, traffic may occasionally relay through Tailscale DERP servers rather than direct peer-to-peer UDP (it remains end-to-end WireGuard encrypted, just with slightly higher latency).

---

### Option 2: SSH Tunneling (Simplest, zero extra server software)

If you only access these services from devices where you can open an SSH connection, you don't need to install anything on your Uberspace at all—this is the method Uberspace's own docs recommend for keeping admin UIs and databases private.

Forward local ports from your machine to your Uberspace's `127.0.0.1`:
```bash
ssh -N -L 8080:127.0.0.1:8080 -L 9090:127.0.0.1:9090 <user>@<host>.uberspace.de
```
Then open `http://localhost:8080` in your browser. You can put `LocalForward` entries into your local `~/.ssh/config` so running `ssh my-uberspace-tunnel` forwards everything at once.

* **Pros:** Nothing extra running on Uberspace; protected by your SSH keys; works for any TCP service (HTTP, databases, etc.).
* **Cons:** Less convenient on mobile devices or if you want persistent `https://` bookmarks without starting a tunnel first.

---

### Option 3: Cloudflare Tunnel (`cloudflared`) + Cloudflare Access (Zero-Trust in any browser)

If you want a **Zero-Trust** setup where you can log into your services from *any* browser (even on a work device where you can't install a VPN client):

1. Download the `cloudflared` Linux `amd64` binary to `~/bin/cloudflared` (it runs completely unprivileged in userspace).
2. Run it under `supervisord` (`~/etc/services.d/cloudflared.ini`). `cloudflared` makes **outbound** connections to Cloudflare and proxies to your local `127.0.0.1:<port>` services—no Uberspace ports or web backends needed.
3. In the **Cloudflare Zero Trust** dashboard, create an **Access Policy** in front of those subdomains (e.g., requiring your email OTP, GitHub/Google SSO, or hardware key before any request ever reaches Uberspace).

* **Pros:** No VPN client needed on client devices; no public ports or web backends open on Uberspace.
* **Cons:** Requires a domain using Cloudflare DNS, and Cloudflare terminates TLS at their edge.

---

### Option 4: `oauth2-proxy` with Uberspace Web Backends (No VPN or third-party proxy)

If you want to keep using Uberspace's own `nginx` + Let's Encrypt HTTPS (`https://sub.isabell.uber.space`) while still gating access behind an identity provider (GitHub, Google, OIDC, etc.):

* **Important gotcha:** Apache `.htaccess` basic auth **does not work** with `uberspace web backend set`, because Uberspace's `nginx` routes web backends directly to your app and bypasses Apache.
* Instead, Uberspace 7 actually ships **`oauth2-proxy`** pre-installed. You can:
  1. Keep your actual app bound to `127.0.0.1:<app_port>`.
  2. Run `oauth2-proxy` under `supervisord` listening on `0.0.0.0:<proxy_port>`, configured with `--upstream=http://127.0.0.1:<app_port>`.
  3. Point `uberspace web backend set` at `<proxy_port>`.

* **Pros:** Native Uberspace domains and Let's Encrypt certs; no VPN client required on your devices.
* **Cons:** `oauth2-proxy` itself is publicly reachable to present the login screen (unlike Tailscale/SSH), so you are relying on `oauth2-proxy` and your OAuth provider to keep unauthenticated traffic out of your backend apps.

---

### Which should you choose?
* **Want a private VPN across laptop & phone with no public endpoints?** Use **Tailscale (`--tun=userspace-networking` + `tailscale serve`)**.
* **Want maximum simplicity and only access from your own computer?** Use **SSH tunnels (`ssh -L`)**.
* **Want Zero-Trust SSO in any browser without installing a VPN client?** Use **Cloudflare Tunnel + Access** (or **`oauth2-proxy`** if you want to stay purely on Uberspace infrastructure).

-->
