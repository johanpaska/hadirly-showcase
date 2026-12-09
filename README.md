<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/cover-light.svg" />
  <img alt="Hadirly — Architecture and Engineering Case Study" src="./assets/cover-light.svg" width="100%" />
</picture>

[Live Platform](https://hadirly.id) · [White-Label Deployment (GIVI)](https://gividigital.com) · [Author Profile](https://github.com/johanpaska)

> **Note:** Hadirly is a commercial, closed-source SaaS platform. This repository contains **no proprietary source code** — it serves as a public architecture overview and engineering case study.

---

### Overview

**Hadirly** is a B2B white-label SaaS platform built for Wedding Organizers (WO), Event Organizers (EO), venues, and event vendors in Indonesia to sell digital invitations and QR guestbook check-in systems under their own brand — without building software infrastructure from scratch.

Instead of a recurring subscription model, partners operate on non-expiring event credits with full brand isolation, custom domains/subdomains, and event-day operational tooling designed to keep reception queues moving in under 3 seconds per guest.

---

### System Architecture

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

### Engineering Highlights

#### 1. Multi-Tenant White-Label & Custom Domain Routing
- A single core platform powers both the primary product (`hadirly.id`) and fully isolated brand deployments (such as `gividigital.com` and partner subdomains like `inlux.hadirly.id`).
- Centralized brand tokens and tenant resolution at the edge allow end-clients to experience the partner's identity with zero leaked upstream branding.

#### 2. Sub-3s Offline-Capable Event-Day Operations
- Reception venues often suffer from unstable cellular/Wi-Fi coverage. The check-in surface is built as a PWA with Service Worker caching and fast QR scanning so queues stay under 3 seconds per guest.
- Real-time operational features include **VIP Arrival Push Alerts** (Web Push VAPID ECDSA P-256 directly to MC and WO devices), **Live Greeting Display**, **Seating Plan & Souvenir Tracking**, and **Bluetooth Mini Thermal Printer** integration.

#### 3. 120+ Template Catalog & Scroll-Driven 3D Invitations
- Structured visual editor supporting both classic responsive themes and interactive **scroll-driven 3D spatial invitations** (including bespoke Indonesian cultural heritage scenes such as Balinese, Javanese, Bataknese, Minang, and Bugis templates).
- Built with GSAP, Framer Motion, and Theatre.js, paired with automated WebP conversion pipelines and Cloudflare HTTP/2 `103 Early Hints` preloading for smooth mobile rendering.

#### 4. AI Concierge & Edge-First Economics
- Includes a 24/7 AI Guest Q&A Concierge and content auto-fill backed by multi-key Gemini API routing with fallback.
- Running the entire stack on Cloudflare Pages + D1 + KV + R2 keeps infrastructure costs lean and predictable while delivering low-latency edge responses across Indonesia and Southeast Asia.

---

### Live Ecosystem & Deployments

| Surface | URL | Role |
| :--- | :--- | :--- |
| **Hadirly Core Platform** | [hadirly.id](https://hadirly.id) | Primary B2B white-label SaaS platform & template catalog |
| **GIVI Digital** | [gividigital.com](https://gividigital.com) | Multi-brand white-label deployment (120+ themes, 5 languages, QR check-in) |
| **INLUX Photobooth** | [inlux.hadirly.id](https://inlux.hadirly.id) | Commercial partner showcase & booking experience hosted on the Hadirly ecosystem |

---

### Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Application & Runtime** | Next.js 15 (App Router, Edge Runtime), React, TypeScript |
| **UI & Motion** | Tailwind CSS, Radix UI, Headless UI, Framer Motion, GSAP, Theatre.js |
| **Edge Infrastructure** | Cloudflare Pages, Cloudflare Workers (Subdomain Router), D1, KV, R2 |
| **Auth & Realtime Messaging** | Supabase, Web Push VAPID (ECDSA P-256), Service Workers, Resend |
| **AI & Media Tooling** | Google Gemini API, FFmpeg WASM, WebP optimization pipeline |
| **Testing** | Vitest, structured template validation suite |

---

### Contact & Inquiries

Built and maintained by **[Johan Paska](https://github.com/johanpaska)**.  
For B2B white-label partnerships or engineering inquiries: [hadirly.id](https://hadirly.id) · [johanpaska@gmail.com](mailto:johanpaska@gmail.com)
