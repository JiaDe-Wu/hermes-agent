---
sidebar_position: 4
title: "Hermes Mobile"
sidebar_label: "Hermes Mobile"
description: "Connect the Hermes Mobile app to your self-hosted Hermes gateway over Tailscale Serve or Cloudflare Tunnel with Nous Portal OAuth and end-to-end encrypted push notifications."
---

# Hermes Mobile

The **Hermes Mobile** app connects directly to the same **Hermes gateway** (`hermes gateway`, Webapp listener on default port `9120`) that powers the **Hermes Desktop** app, the browser Webapp, CLI, TUI, and your messaging channels — sharing the same sessions, memory, skills, and routines.

:::tip[Want a turnkey setup without self-hosting?]
If you don't want to self-host, configure a tunnel, or keep a computer awake as a background service, **[Hermes Cloud](https://portal.nousresearch.com/cloud)** in Nous Portal gives you a turnkey one-click managed Hermes instance you can connect to directly from the **Hermes Mobile** app, the **Hermes Desktop** app, and browsers.
:::

## 1. Update Hermes on your host machine

Update Hermes directly inside the **Hermes Desktop** app, or run `hermes update` from a terminal:

```bash
hermes update
```

On default installs, updating to the latest Hermes automatically installs and enables the official **Hermes Mobile** connector plugin (`hermes-mobile-app-connector`), which handles device pairing and end-to-end encrypted push notification previews. Automatic installs are skipped if `security.allow_lazy_installs` is disabled, if you previously disabled or removed the plugin, or if the catalog download failed — you can check or install it manually before pairing notifications in Step 6:

```bash
hermes plugins list
# If missing or disabled:
hermes plugins install hermes-mobile-app-connector
hermes plugins enable hermes-mobile-app-connector
hermes gateway restart --detach
```

## 2. Make sure the gateway runs in the background

Your phone connects to the **Hermes gateway** running on your host machine. Recent Hermes installs offer to set up the background gateway automatically, so check if it is already running first:

- **In the Hermes Desktop app:** Open **Settings → System → Startup** and make sure **Run Hermes in the background at login** is turned on.
- **From the CLI:** Check whether the gateway service is already installed and active:

  ```bash
  hermes gateway status
  ```

  Look for an enabled, active running service (on Linux systemd, `enabled` and `active (running)`). If no gateway service is installed yet, install and start it:

  ```bash
  hermes gateway install
  hermes gateway start
  ```

**Platform notes:**

- **Linux (systemd):** `hermes gateway install` tries `loginctl enable-linger <user>` without `sudo` first so the user service survives logout and starts at boot. Only if your system denies non-root lingering (or `loginctl` fails) do you need to run `sudo loginctl enable-linger $USER` manually.
- **macOS (launchd):** Installs a LaunchAgent (`~/Library/LaunchAgents/ai.hermes.gateway.plist`) that starts automatically when you sign in.
- **Windows (Task Scheduler):** Installs a Scheduled Task triggered **at login, not at boot**. After a reboot, sign in to your Windows account so the gateway starts.

## 3. Set up a private HTTPS tunnel (Tailscale Serve or Cloudflare Tunnel)

Keep `webapp.host` bound to loopback (`127.0.0.1`, port `9120`) and front the gateway Webapp with **Tailscale Serve** or **Cloudflare Tunnel** — the two recommended safe remote-access methods.

:::danger[Never directly port-forward Hermes to the web without SSL/TLS]
**Never directly port-forward port `9120` on your router or firewall to the public internet without a reverse proxy or tunnel terminating SSL/TLS in front of it.** The gateway Webapp listens on plain HTTP (`127.0.0.1:9120`); exposing it directly leaks session tokens, sign-in traffic, and full agent control over the wire. Always use **Tailscale Serve** or **Cloudflare Tunnel** below (or a TLS-terminating reverse proxy such as Caddy, nginx, or Traefik) paired with **Nous Portal OAuth**.
:::

### Option A: Tailscale Serve (recommended — private tailnet)

Tailscale Serve terminates tailnet-only HTTPS at `https://<machine>.<tailnet>.ts.net` and forwards traffic to `http://127.0.0.1:9120` without exposing your gateway to the public internet.

1. Install and sign in to [Tailscale](https://tailscale.com/) on both your host computer and your phone.
   - **MagicDNS** is enabled by default on new tailnets.
   - If **Serve** or **HTTPS Certificates** are not yet enabled on your tailnet, `tailscale serve` prints a one-click browser approval link — open it once to approve, then re-run the command.
2. Check existing Serve routes first so you don't overwrite an existing port-443 app, then start Tailscale Serve for port `9120`:

   ```bash
   tailscale serve status
   tailscale serve --bg 9120
   tailscale serve status
   ```

3. Copy the `https://<machine>.<tailnet>.ts.net` URL printed in the output for Step 4.

:::danger[Never use `tailscale funnel` for private access]
Use **`tailscale serve`**, never `tailscale funnel`. Funnel exposes your gateway to the public internet, whereas `tailscale serve` restricts access strictly to devices signed into your tailnet.
:::

:::note[Certificate Transparency logs]
Enabling Tailscale HTTPS certificates publishes your `*.ts.net` hostname in public Certificate Transparency (CT) logs. Outsiders still cannot connect to a `tailscale serve` endpoint because it only accepts traffic from your tailnet.
:::

### Option B: Cloudflare Tunnel (recommended — no VPN app on your phone)

Cloudflare Tunnel reaches your host over an outbound connection from `cloudflared` (no open router ports and no VPN app required on your phone) and also gives you remote browser and Hermes Desktop access to the same `https://<your-hostname>` URL with no extra setup.

**Prerequisites:** a free Cloudflare account and a domain on Cloudflare DNS. *(If you don't own a domain, use **Option A: Tailscale Serve** above for a free `.ts.net` hostname.)*

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/), go to **Networking → Tunnels** → **Create a tunnel** and name it (e.g. `hermes`).
2. Under **Setup Environment**, pick your host's OS and architecture and run the commands under **Install and Run** in a terminal on your Hermes host — this installs `cloudflared` as a background service (macOS, Linux, Windows, or Docker; see [Cloudflare Tunnel docs](https://developers.cloudflare.com/tunnel/get-started/)). Once connected, select **Continue**.
3. On the tunnel's **Routes** tab, select **Add route** → **Published application**, pick your subdomain (`https://<your-hostname>`), set **Service URL** to `http://127.0.0.1:9120` (keeping `webapp.host: 127.0.0.1` when `cloudflared` runs on the same machine), and select **Add route**.
4. Keep two gotchas in mind:
   - **Use a named tunnel, not a quick tunnel (`cloudflared tunnel --url …`):** quick-tunnel `trycloudflare.com` URLs rotate on every restart and break your registered Nous Portal OAuth callback.
   - **Do not layer Cloudflare Access in front of this route:** Hermes Mobile and Hermes Desktop need direct access to the Webapp's Nous Portal OAuth gate without an extra Cloudflare Access login wall in front.
5. If `cloudflared` runs on **another machine or container** on your LAN rather than on the same host over `127.0.0.1`, bind the Webapp to a reachable interface and add the proxy's IP or dedicated subnet to `dashboard.trusted_proxies` in `~/.hermes/config.yaml` (see [Public URL and trusted proxies](./features/webapp-auth.md#public-url-and-trusted-proxies)).

### Hosts with no public address or open inbound ports

A cloud VM in a private subnet, with no public IP and no inbound firewall rules, can still serve Hermes Mobile. Whatever you put in front of the gateway has to meet these conditions:

- **HTTPS to the phone.** Voice input and other secure-context features only work on an `https://` address.
- **WebSocket upgrades pass through** on `/api/ws`, and idle sockets stay open.
- **Requests reach the gateway unchanged:** the `Host` header, `Authorization`, `X-Hermes-Session-Token`, cookies, and the query string (WebSocket sign-in uses `/api/ws?token=`). Turn response caching off.
- **`webapp.public_url` is the exact `https://` origin the phone uses.** Hermes adds that host to its `Host` and `Origin` allowlist and answers `400` to other hosts.
- **A sign-in provider is configured.** Nous Portal OAuth is the default choice. On a host that cannot use it, provision a [deployment session token](./features/webapp-auth.md#deployment-session-token) in the gateway's environment and choose **Token** under **Sign In** in the app.

:::danger[A forwarder to `127.0.0.1` needs `webapp.public_url`]
With `webapp.host` on loopback and no `webapp.public_url`, the sign-in gate is off (see [When the sign-in gate engages](./features/webapp-auth.md#when-the-sign-in-gate-engages)). If a tunnel or proxy answers `400` for the `Host` header, set `webapp.public_url`. Do not rewrite `Host` to `127.0.0.1` in the proxy: that makes every request look local. Before you share the URL, check that `curl -s http://127.0.0.1:9120/api/status | jq .auth_required` prints `true`.
:::

These front doors meet the conditions above and only need outbound connections from the host (for example through a NAT gateway):

- **Tailscale Serve (Option A above).** Sign a headless server in with an auth key (`sudo tailscale up --auth-key=<tskey-auth-...> --hostname=hermes`), then run the Option A commands with `sudo`. The phone needs the Tailscale app, which takes Android's single VPN slot. When both the host and the phone sit behind restrictive NAT or firewalls, Tailscale cannot connect them peer to peer and relays traffic through its DERP servers, which is slower; allowing inbound UDP `41641` on the host may restore direct connections ([Tailscale firewall ports](https://tailscale.com/kb/1082/firewall-ports)).
- **Cloudflare Tunnel (Option B above).** `cloudflared` dials Cloudflare on port `7844` ([Tunnel with firewall](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/configure-tunnels/tunnel-with-firewall/)). Nothing to install on the phone. Needs a Cloudflare account and a domain on Cloudflare DNS.
- **A CDN that reaches a private origin**, for example Amazon CloudFront with a [VPC origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html). Bind `webapp.host` to the instance's private IP, allow port `9120` only from the CDN's origin-facing address list (for CloudFront, the managed prefix list `com.amazonaws.global.cloudfront.origin-facing`), use an HTTPS-only behavior with caching disabled that forwards all viewer headers, cookies, and query strings, and set `webapp.public_url` to the distribution's `https://` URL. Nothing to install on the phone and no domain needed. The URL is on the public internet, so the gateway's sign-in is the only gate: use Nous Portal OAuth or a long session token, and consider a rate-limiting rule in front. A CloudFormation template and walkthrough are in [sample-hermes-agent-on-aws-with-bedrock](https://github.com/JiaDe-Wu/sample-hermes-agent-on-aws-with-bedrock/blob/main/docs/mobile-app-cloudfront.md).

The app's **SSH & Mosh** tab does not apply to these hosts: it needs an SSH port your phone can reach. Use the **Gateway address** tab with the `https://` URL.

Verify a token-gated gateway from any computer before you connect the phone:

```bash
curl -s -o /dev/null -w '%{http_code}\n' https://<your-hostname>/api/sessions
# 401
curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $TOKEN" https://<your-hostname>/api/sessions
# 200
```

## 4. Enable Nous Portal OAuth and Web access

Authenticate with **Nous Portal OAuth** (strongly recommended over basic username/password auth) and register the `https://` URL from Step 3 either in **Hermes Desktop** or from the **CLI**:

- **In the Hermes Desktop app:**
  1. Open **Settings → Providers** (`Accounts` tab) and sign in to **Nous Portal** (confirm it shows **Connected**).
  2. Open **Settings → Machines → Web access**, select **My own URL**, paste your `https://<your-hostname>` address, and click **Start**.
  3. Hermes registers the Nous OAuth client automatically and displays **Running** (*"Served through your URL."*).

- **From the CLI (headless or terminal-only hosts):**

  ```bash
  hermes auth add nous
  hermes webapp register --public-url https://<your-hostname>
  hermes webapp --host 127.0.0.1 --port 9120 --no-open
  hermes gateway restart --detach   # reload public_url & OAuth registration if the Webapp was already running on 9120
  hermes webapp --status
  ```

  Confirm `hermes webapp --status` reports `Serving at http://127.0.0.1:9120` (restarting the gateway guarantees the listener picked up your new `webapp.public_url` and OAuth registration).

## 5. Connect the Hermes Mobile app

- **Over Tailscale Serve:**
  1. Open the **Tailscale** app on your phone and confirm it is **Connected** and shows your host peer.
  2. Open **Hermes Mobile** and tap **Connect to a Self-Hosted Server**.
  3. Under **Direct**, enter your full address: `https://<machine>.<tailnet>.ts.net` (**no port number**). Hermes detects Nous Portal sign-in automatically and switches **Method** to **Browser**.
  4. Tap **Connect**, sign in with your **Nous account**, and choose which agents you want available on your phone.
- **Over Cloudflare Tunnel:**
  1. Open **Hermes Mobile** and tap **Connect to a Self-Hosted Server**.
  2. Under **Direct**, enter your full address: `https://<your-hostname>` (**no port number**).
  3. Tap **Connect**, sign in with your **Nous account**, and choose your agents.

## 6. Set up push notifications

Once connected, pair your phone with the `hermes-mobile-app-connector` plugin for push notifications:

1. In Hermes Mobile, open **Settings → Notifications**, scroll to **Instances**, tap your server, allow notifications if prompted by your phone, and tap **Set up notifications**.
   Once paired, the status card shows **Paired on this device.** (`THIS DEVICE: Paired`, `PLUGIN: Up to date`, `SERVER PLATFORM: Connected`).
2. Under **Notify Me About**, pick the events that should alert your phone:
   - **Agent Replies**
   - **Approvals & Questions**
   - **Automations & Deliveries**
   - **Gateway Status**
3. Under **Message Sources**, set **Desktop Messages** to **Always**, **Only when I’m away**, or **Never**. Choosing **Only when I’m away** skips routine alerts while you are active at your computer (approvals and questions still notify).
4. Toggle **Sub-agent Completions** separately if you want alerts when delegated sub-agents finish, then tap **Send Test** to verify delivery.

**End-to-end encrypted previews:** Notification previews are encrypted end to end with **AES-256-GCM** on your agent and decrypted on your phone — the push relay and OS push providers cannot read them. If encrypted previews are unavailable, Hermes sends a content-free alert rather than plaintext.

## Troubleshooting

If your phone can't connect later, check these first:

- **Tailscale is connected on your phone:** Open the Tailscale app, confirm the VPN toggle is on, and verify your host peer appears online.
- **Your host computer is awake and logged in:** Keep **Run Hermes in the background at login** enabled in **Settings → System → Startup** (macOS LaunchAgents and Windows Task Scheduler tasks start at login; on Linux check `hermes gateway status` to confirm systemd linger is active).
- **Web access still shows Running / Serving:** Confirm **Settings → Machines → Web access** shows **Running** in Hermes Desktop, or run `hermes webapp --status` on the host and verify it prints `Serving at http://127.0.0.1:9120`. If it prints `Unavailable` or `The gateway is not running`, address the printed reason and run `hermes gateway restart`.
- **URL rejected or won't connect:** Make sure you entered `https://<your-hostname>` with **no `:9120` port** — Tailscale Serve and Cloudflare Tunnel both terminate HTTPS on standard port 443.
- **Notification pairing fails or connector plugin is missing:** Run `hermes plugins list` on your host to confirm `hermes-mobile-app-connector` is installed and enabled. If it was skipped (`security.allow_lazy_installs: false`, previously disabled/removed, or an earlier download failure), run `hermes plugins install hermes-mobile-app-connector && hermes plugins enable hermes-mobile-app-connector && hermes gateway restart --detach`, then retry **Set up notifications** in the mobile app.

For other sign-in providers (such as self-hosted OIDC or deployment session tokens) and reverse-proxy details, see [Webapp Authentication](./features/webapp-auth.md). Basic username/password auth is discouraged and should only be used as an offline/isolated LAN fallback.

## FAQ

### Where do I download the official Hermes Mobile app?

Install the app published by **Nous Research**:

- **iOS / iPadOS (Hermes Agent by Nous Research):** [App Store](https://apps.apple.com/us/app/hermes-agent-by-nous-research/id6807440627)
- **Android (Hermes Agent by Nous Research):** [Google Play](https://play.google.com/store/apps/details?id=ai.nousresearch.hermes.mobile)
- **Overview page:** [hermesagent.com/mobile](https://hermesagent.com/mobile)

Only sign in or enter API keys in apps published by **Nous Research**. If you entered credentials in an unofficial app, revoke those keys at [portal.nousresearch.com](https://portal.nousresearch.com) and update any reused passwords.

### Which phones, OS versions, and regions are supported?

- **iPhone:** iOS 26.0 and newer
- **Android:** Android 9 (API 28) and newer
- **Regions:** Available everywhere the Apple App Store and Google Play support, except restricted jurisdictions and Mainland China on iOS.

If your phone runs an older OS version, use the web app at [portal.nousresearch.com](https://portal.nousresearch.com).

### Do I need a subscription to use Hermes Mobile with a self-hosted Hermes Agent?

No. You do not need a Nous Cloud subscription to connect Hermes Mobile to your own self-hosted gateway. Choose **Connect to a Self-Hosted Server** on the welcome screen and follow Steps 1–6 above. In-app subscriptions and credit packs are only for [Hermes Cloud](https://portal.nousresearch.com/cloud) instances and Portal credits.

### Are Device Access integrations (Calendar, Health, etc.) available?

Device Access integrations (Calendar, Health, and similar on-device access) are not currently enabled. Updates will be announced in our release notes.

### Do lock-screen push notifications show message content?

No. Previews are end-to-end encrypted on your agent and decrypted only on your phone (see [Set up push notifications](#6-set-up-push-notifications)):

- **Android:** Notification channels use private lock-screen visibility with a generic locked preview while your phone is locked.
- **iOS:** When your phone is locked or the decryption key is unavailable, notifications fall back to a generic alert with no message content or actions.

### How do I cancel or restore a mobile subscription?

- **Cancel:** Deleting the app does not cancel a store subscription. Cancel directly in the [Apple App Store](https://support.apple.com/en-us/118428) or [Google Play](https://support.google.com/googleplay/answer/7018481). Access normally continues through the end of the current paid period. Note that Hermes Cloud agent hosting is separate from your subscription: cancelling does not stop or delete an existing Cloud agent, and ongoing hosting draws from account credits once the paid period ends.
- **Restore on a new phone (iOS):** Sign in to your Nous account, open the in-app shop, and tap **Restore Purchases**.
- **Restore on a new phone (Android):** Sign in with the same Google account and Nous account to sync automatically.
- **Subscription tied to another store account:** Switch your phone's store sign-in back to the Apple ID or Google account used to purchase the plan.

### Why are my existing plan or credits missing, or why is the mobile shop hidden?

- **Missing plan or credits:** You may have signed into a second Nous account (for example via a different login provider or Apple's Hide My Email). Check the email shown in the bottom-left of [portal.nousresearch.com](https://portal.nousresearch.com), then log out in Hermes Mobile, tap **Switch account**, and sign in with that exact email.
- **Mobile shop hidden:** The in-app shop is intentionally hidden when your account already has an active web subscription or an open web invoice, to prevent duplicate billing. Manage web plans and billing at [portal.nousresearch.com](https://portal.nousresearch.com).

### What are the policies on refunds, account sharing, privacy, and age?

- **Refunds:** Under our [Terms of Service](https://portal.nousresearch.com/terms), fees are non-refundable for unused or partial billing periods. For Apple App Store or Google Play purchases, submit refund requests directly through [Apple](https://reportaproblem.apple.com/) or [Google Play](https://support.google.com/googleplay/workflow/9813244). For suspected web billing errors, email `support@nousresearch.com`.
- **Sharing:** Under our [Terms of Service](https://portal.nousresearch.com/terms), personal accounts are for one person. Teams should assign each member their own seat on a team account.
- **Privacy & Privacy Mode:** See our [Privacy Policy](https://portal.nousresearch.com/privacy). Enable **Privacy Mode** in Portal Account Settings to opt out of inference payload storage and training. Email `privacy@nousresearch.com` for data exports or privacy requests.
- **Minimum age:** Users must be at least 13 years old (or the higher local age of digital consent); ages 13 to 17 require parent or guardian permission, supervision, and payment details.
- **Delete account:** In Hermes Mobile, open **Settings → Nous Portal** (Account page), tap the `...` menu, and select **Delete Account** (takes effect 7 days after confirmation). Cancel any Apple App Store or Google Play subscription in the store first so billing stops.

### Need help?

- **Community support:** Join the [Nous Research Discord](https://discord.gg/NousResearch) for setup questions and general troubleshooting (do not share account or billing details in public channels).
- **Account or billing support:** Email `support@nousresearch.com` from the email on your Nous account (or include the email shown in the bottom-left of [portal.nousresearch.com](https://portal.nousresearch.com)).
- **Privacy requests:** Email `privacy@nousresearch.com`.

