<!--
GitHub Profile README for Skooh
Repo name should match the GitHub username/org, e.g. `skooh-io/skooh-io`
-->

<p align="center">
  <img alt="Skooh" src="https://skooh.io/images/skooh_light.svg" />
</p>

<p align="center">
  <strong>Simple, secure webhook forwarding for modern applications.</strong><br/>
  Connect SaaS apps to internal services behind corporate firewalls — without VPNs, tunnels, or setup headaches.
</p>

<p align="center">
  <a href="https://skooh.io">Website</a> •
  <a href="https://skooh.io/docs">Docs</a>
</p>

---

## What is Skooh?

Skooh helps you **receive, monitor, inspect, and replay webhooks** from SaaS tools (Stripe, Shopify, GitHub, etc.) and forward them to:
- your **local dev environment** (Desktop App)
- your **private network / internal services** (Docker proxy for production)

No tunnel juggling. No brittle firewall gymnastics. Just webhooks that arrive where you need them.

---

## Quick start (local development)

1) Create an account + webhook endpoint  
2) Point your webhook provider at your Skooh URL  
3) Run the Desktop App and forward to your local server

Example local handler:
- `http://localhost:3000/api/webhook`

---

## Quick start (Docker proxy)

Run the Skooh proxy and forward requests to an internal URL:

```bash
docker run -d \
  --name skooh-proxy \
  -e SKOOH_TOKEN=your_webhook_token \
  -e SKOOH_API_KEY=your_api_key \
  -e FORWARD_URL=http://host.docker.internal:3000/webhook \
  skooh/proxy
