# Hadirly

B2B white-label digital invitation and QR guestbook platform built for Wedding Organizers, Event Organizers, venues, and event vendors in Indonesia.

**Live:** [hadirly.id](https://hadirly.id) · **Partner Showcase:** [inlux.hadirly.id](https://inlux.hadirly.id)

> **Note:** Hadirly is a commercial, closed-source SaaS platform. This repository contains no proprietary source code — it documents the architecture and engineering highlights for portfolio reference.

---

## Overview

Hadirly lets event vendors sell digital invitations and event-day QR guestbook check-in under their own brand without building software from scratch. Partners operate on non-expiring event credits with full brand isolation, custom domain/subdomain routing, and reception check-in tooling engineered to keep guest queues under 3 seconds.

---

## System Architecture

```mermaid
flowchart TB
  subgraph Clients["Client Surfaces"]
    Guest["Guest Invitation (Web & 3D Scroll)"]
    Partner["Partner Dashboard & Visual Editor"]
    Scanner["Event-Day QR Check-In PWA (iPad/Mobile)"]
    Display["Live Greeting Display & Seating Screen"]
    Printer["Bluetooth Mini Thermal Printer"]
  end

  subgraph Edge["Cloudflare Edge Layer"]
    Router["Subdomain & Custom Domain Router Worker"]
    Pages["Cloudflare Pages (Next.js 15 Edge Runtime)"]
    EarlyHints["HTTP/2 103 Early Hints & WebP Asset Preload"]
  end

  subgraph Data["State, Storage & Services"]
    D1["Cloudflare D1 (SQLite Relational Store)"]
    KV["Cloudflare KV (Tenant/Brand & Hot Cache)"]
    R2["Cloudflare R2 (Media, Gallery & Templates)"]
    Auth["Supabase Auth & Session Layer"]
    Push["Web Push VAPID (VIP Arrival Alerts)"]
    AI["Gemini AI Pool (Guest Q&A Concierge & Auto-Fill)"]
    Email["Resend (Transactional Notifications)"]
  end

  Guest --> Router
  Partner --> Router
  Scanner --> Router
  Display --> Router
  Scanner -.-> Printer

  Router --> Pages
  Pages --> EarlyHints
  Pages --> D1
  Pages --> KV
  Pages --> R2
  Pages --> Auth
  Pages --> Push
  Pages --> AI
  Pages --> Email
```

---

## Engineering Highlights

1. **Multi-Tenant White-Label & Custom Domain Routing**  
   A single core platform powers `hadirly.id` alongside independent partner domains and subdomains (such as `inlux.hadirly.id`). Tenant resolution and brand tokens run at the edge so end-clients only see the partner's brand.

2. **Sub-3s Offline-Capable Event-Day Operations**  
   Reception venues frequently have unstable Wi-Fi/cellular connections. Check-in runs as a PWA with Service Worker caching, QR scanning, **VIP Arrival Web Push Alerts** (VAPID ECDSA P-256 to MC & WO devices), **Live Greeting Display**, **Seating Plan & Souvenir Tracking**, and **Bluetooth Mini Thermal Printer** output.

3. **120+ Template Catalog & Scroll-Driven 3D Invitations**  
   Structured visual editor supporting classic responsive themes and interactive **scroll-driven 3D spatial invitations** (including bespoke Indonesian cultural heritage scenes), built with GSAP, Framer Motion, and Theatre.js plus WebP & HTTP/2 `103 Early Hints` preloading.

4. **AI Concierge & Lean Edge Infrastructure**  
   24/7 AI Guest Q&A concierge and auto-fill powered by multi-key Gemini routing with fallback, hosted on Cloudflare Pages + D1 + KV + R2 for predictable costs and low-latency responses across Indonesia.

---

## Capabilities Matrix

| Area | Capabilities |
| :--- | :--- |
| **Guest Experience** | 120+ responsive & scroll-driven 3D heritage themes, personalized guest links, RSVP & wishes, digital gift envelope, AI Guest Q&A Concierge, multi-language support |
| **Partner Dashboard** | Visual template editor, non-expiring credit billing, client & event management, WhatsApp distribution links, affiliate/referral tracking |
| **Event-Day Operations** | Offline-capable QR Check-In PWA (<3s scan), Live Greeting Display, VIP Arrival Web Push alerts (MC & WO), seating plan, souvenir tracking, Bluetooth thermal printer |
| **White-Label & Edge** | Multi-tenant subdomain & custom domain routing, isolated brand tokens, Cloudflare Pages + D1 + KV + R2, HTTP/2 103 Early Hints WebP preloading |

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Application & Runtime** | Next.js 15 (App Router, Edge Runtime), React, TypeScript |
| **UI & Motion** | Tailwind CSS, Radix UI, Headless UI, Framer Motion, GSAP, Theatre.js |
| **Edge Infrastructure** | Cloudflare Pages, Cloudflare Workers (Subdomain Router), D1, KV, R2 |
| **Auth & Messaging** | Supabase, Web Push VAPID (ECDSA P-256), Service Workers, Resend |
| **AI & Media** | Google Gemini API, FFmpeg WASM, WebP optimization pipeline |
| **Testing** | Vitest, structured template validation suite |

---

## Author

Built and maintained by **[Johan Paska](https://github.com/johanpaska)** — [hadirly.id](https://hadirly.id)
