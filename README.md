# SafeQRs: building, securing and running a safety app

[![Live](https://img.shields.io/badge/live-safeqrs.com-1f8a70?style=for-the-badge)](https://safeqrs.com)
![Role](https://img.shields.io/badge/role-build%20·%20security%20·%20DevOps-333333?style=for-the-badge)

> **A case study, not the source.** SafeQRs is a product of Safe QR Technologies Pvt Ltd and its
> code is private. This repo explains what I built, how I secured it and how I run it. It contains
> no company code, keys or server details.

## What it is

A QR sticker for a car, bike, child, pet or bag. When something goes wrong, a stranger scans it
with any phone camera. A web page opens, and with one tap they can **alert the owner's family**
(with location and a photo) or **call the owner over a private internet call**. The stranger never sees the owner's
phone number, and needs no app and no login.

What I built:

- **API:** Node.js 24, Express 5, MongoDB 8, socket.io
- **Owner app:** React Native / Expo for Android and iPhone, with native modules (call screen, NFC)
- **Calls:** WebRTC with a coturn relay so calls work on mobile data
- **Website and admin:** Next.js static builds on Cloudflare Workers

The app is on [Google Play](https://play.google.com/store/apps/details?id=com.safeqrs.app) and the [App Store](https://apps.apple.com/app/id6825758231).

## Architecture

```mermaid
flowchart LR
    stranger["Stranger<br/>any phone camera"] -->|scans sticker| caddy
    owner["Owner app<br/>React Native"] -->|HTTPS + socket.io| caddy
    admin["Admin site<br/>Cloudflare Workers"] -->|HTTPS| caddy
    site["safeqrs.com<br/>Cloudflare Workers"]
    subgraph vm["Azure VM, Ubuntu 24.04"]
        caddy["Caddy<br/>auto-TLS"] --> api["Express 5 API<br/>+ server-rendered scan page"]
        turn["coturn<br/>TURN relay"]
    end
    api --> db[("MongoDB 8")]
    api --> alerts["Alerts<br/>FCM · APNs · Telegram · ntfy · email"]
    stranger -.->|WebRTC call| turn
    turn -.->|WebRTC call| owner
```

## Security design

The rule everything follows: **a stranger never learns who the owner is or how to reach them
outside the app.**

### Every request goes through the same pipeline

```mermaid
flowchart LR
    a["Request ID +<br/>access log"] --> b["Helmet<br/>headers"] --> c["NoSQL<br/>guard"] --> d["CORS<br/>allow-list"] --> e["Rate limit<br/>+ auth"] --> f["zod<br/>validation"] --> g["Handler"]
```

- **Access log:** one line per request. It records no IP address and no query string, and masks tokens.
- **NoSQL guard:** a request body with a `$` field name is refused. Queries never take raw input
  as a filter.
- **zod validation:** unknown fields are dropped, so you can't promote yourself to admin. A wrong
  type gets a 400 that names the field. A malformed ID gets a 404, the same as an ID that doesn't
  exist.
- **CORS:** only our own origins are allowed, and cookies are never accepted cross-origin.

### Data protection

| Data | How it's stored |
|---|---|
| Phone numbers, addresses, locations | **AES-256-GCM** encrypted at rest |
| Session tokens, sticker secrets, IPs | **HMAC-SHA256** keyed hashes only |
| Admin passwords | scrypt, with lockout after repeated wrong attempts |
| Scans, live locations, photos, chats | deleted automatically by a retention job (7 to 180 days, depending on the data) |

### Calls

- The TURN relay uses **short-lived HMAC credentials** (`use-auth-secret`), never a fixed password.
- coturn's `denied-peer-ip` rules block **private, loopback and cloud-metadata ranges**
  (`10/8`, `127/8`, `169.254/16`, `172.16/12`, `192.168/16`, …), so the relay can't be used to
  reach internal services.

### Web headers

The website and admin send a strict CSP (`default-src 'self'`, `frame-ancestors 'none'`,
`object-src 'none'`), HSTS, `X-Frame-Options: DENY`, `nosniff`, and a `Permissions-Policy` that
turns off the camera, microphone, location and payment. The API's own pages use a nonce-based CSP.

### Tests

The server has **300+ automated tests**, run against a throwaway database. Dedicated security tests
check the headers, the CORS allow-list, request IDs, log masking, unknown-field dropping, type
errors, malformed IDs and NoSQL operator injection.

## Testing my own stack

I ran authorized tests against our own test server and apps. What I found and fixed:

| Severity | Finding | Fix |
|---|---|---|
| High | The app's call screen loaded **any URL** passed in `?url=` while microphone access was granted | Locked to our own call page; mic allowed for our host only; other links open in the browser |
| Medium | **Rate limits could be bypassed** by sending a made-up `X-Forwarded-For` on each request (35 scans, no 429) | Caddy now overwrites `X-Forwarded-For` with the real client address |
| Medium | A sign-in link opened while signed in **replaced the current account** | Sign-in links accepted only while signed out |
| Low | Android `allowBackup` was on | `allowBackup: false` |
| Info | Dependency advisories in server packages | Patched; static sites unaffected (no server runtime) |

Checked and clean: no exposed `.env`, `.git` or sticker files; every private API returns 401 without
sign-in; CORS answers only the admin origin.

**Load test** (on a local throwaway server): with 400 simultaneous users, 100% of requests were answered, and 200 alerts fired at
the same moment were all sent in 1.3 s, with flat memory over a soak test.

## DevOps

- **Azure:** an Ubuntu 24.04 VM in Central India, with NSG rules for HTTPS and the TURN ports.
  The VM was first a Spot instance; after two evictions in one afternoon, I moved it to a regular VM
  **keeping the same disk, public IP and NSG**, so nothing had to be reinstalled or re-pointed.
- **Caddy** handles automatic TLS. The app runs as a **systemd** service that restarts itself, with
  **nightly database backups**.
- **One command** sets up a fresh server (`setup-server.sh`), and one command updates it (`update.sh`).
- **Cloudflare:** the website and admin are static Next.js builds on Workers, rebuilt on every merge
  to `main`, with DNS on Cloudflare.
- **CI:** GitHub Actions type-checks and builds the website and admin on every push.
- **Releases:** signed Android builds and App Store/TestFlight uploads.

## How it was built

I built it with an AI coding agent (Claude Code) under my direction. I set the product and security
rules, tested on real phones, and ran the servers and releases. The project rules the agent worked
under include: never expose the owner's details, encrypt personal data, refuse raw input in
queries, and never commit keys.

---

**Rikin Rikhi**: Penetration Tester · [LinkedIn](https://linkedin.com/in/rikin-rikhi) · [GitHub](https://github.com/rikinhuh)
