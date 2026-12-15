<div align="center">
  <a href="https://milanwebportal.com">
    <img src="https://milanwebportal.com/images/Projects/milanwebportal.webp" alt="Milan Web Portal Banner" width="850" style="border-radius: 16px; box-shadow: 0 16px 48px rgba(0,0,0,0.5);" />
  </a>
  <h1>Milan Web Portal</h1>
  <p><b>Flagship digital agency platform, live client portal, automated uptime monitor, and interactive service ecosystem.</b></p>

  <p>
    <a href="https://milanwebportal.com">
      <img src="https://img.shields.io/badge/Website-milanwebportal.com-d3ad7f?style=flat-square" alt="Website" />
    </a>
    <a href="https://status.milanwebportal.com">
      <img src="https://img.shields.io/badge/Status_Page-Live_24%2F7-brightgreen?style=flat-square" alt="Status" />
    </a>
    <a href="https://milanwebportal.com/workflow">
      <img src="https://img.shields.io/badge/Workflow-Interactive-blue?style=flat-square" alt="Workflow" />
    </a>
    <a href="https://milanwebportal.com/procena">
      <img src="https://img.shields.io/badge/Cost_Estimator-Real--Time-orange?style=flat-square" alt="Cost Estimator" />
    </a>
  </p>

  <p>
    <b>Sub-Second Load Times</b> &bull; <b>Tailwind CSS 3.4</b> &bull; <b>Serverless Edge Functions</b> &bull; <b>Automated Uptime Monitoring</b>
  </p>
</div>

---

## Quick Navigation

- [Overview](#overview)
- [Key Modules & Platforms](#key-modules--platforms)
  - [1. Agency Showcase & Conversion Architecture](#1-agency-showcase--conversion-architecture)
  - [2. Dynamic Projects Portfolio (`projects.html`)](#2-dynamic-projects-portfolio-projectshtml)
  - [3. Interactive Project Cost Estimator (`procena.html`)](#3-interactive-project-cost-estimator-procenahtml)
  - [4. Client Payment Portal (`payment.html`)](#4-client-payment-portal-paymenthtml)
  - [5. 24/7 Automated Uptime System (`status/`)](#5-247-automated-uptime-system-status)
  - [6. Pricing Hub, Website Scanner, Blog & Admin Operations](#6-pricing-hub-website-scanner-blog--admin-operations)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Local Development & Build](#local-development--build)
- [License & Contact](#license--contact)

---

## Overview

**Milan Web Portal** is the central flagship platform for full-stack engineering, digital management, and high-conversion client experiences built by Milan Petkovski. It serves as both a high-traffic production marketing agency portal and an operational hub featuring client payment gateways, dynamic portfolio showcases, instant project cost calculators, and automated 24/7 service monitoring.

The architecture emphasizes sub-second Core Web Vitals, zero bloat, mobile-first responsive interfaces, and clean separation between static delivery and serverless edge automation.

---

## Key Modules & Platforms

### 1. Agency Showcase & Conversion Architecture

- **Home (`index.html`)**: Interactive hero presentation, service catalogs (Custom Web Engineering, SEO & Google Maps Authority, UI/UX Psychology), customer testimonials, and verified technical credentials.
- **Interactive Workflow (`workflow.html`)**: Live visual roadmap illustrating the 5-phase execution model from business discovery to production deployment.

### 2. Dynamic Projects Portfolio (`projects.html`)

- Live filterable case studies categorized across Enterprise, SaaS, E-Commerce, 3D WebGL, and Mobile Platforms.
- Real-time GitHub metadata integration fetching deployment status, metrics, and technology badges.

### 3. Interactive Project Cost Estimator (`procena.html`)

- Multi-step interactive pricing calculator allowing prospective clients to configure target specifications (design tier, backend requirements, integrations, delivery speed).
- Real-time dynamic budget calculations with immediate proposal submission directly into backend webhooks.

### 4. Client Payment Portal (`payment.html`)

- Seamless client checkout hub supporting modern payment methods (Credit Cards, PayPal, Bank Transfers, IPS).
- Automated receipt generation and order verification.

### 5. 24/7 Automated Uptime System (`status/`)

- Public status dashboard at [status.milanwebportal.com](https://status.milanwebportal.com) providing real-time telemetry on all live production client sites and API services.
- Background health checks powered by Supabase Edge Functions with automatic incident logging, latency metrics, and client add-on service requests.

### 6. Pricing Hub, Website Scanner, Blog & Admin Operations

- **Transparent Pricing & Service Packages (`cena-izrade-sajta.html`)**: Clear breakdown of web engineering packages, e-commerce setups, maintenance tiers, and add-on capabilities.
- **B2B Agency Partnership Hub (`partneri.html`, `/partneri` & `/partners`)**: Bilingual (SR/EN) agency partnership page covering White-Label and 15% referral models, SRB and EU/UK/US pricing tiers, interactive Consent Mode v2 / Enhanced Conversions / Server-Side CAPI tracking architecture inspector, and accessible partner inquiry form.
- **Website Performance & SEO Scanner (`skener-sajta.html`)**: Instant diagnostic scanner powered by Netlify serverless functions (`/api/scan-website`) for prospective clients.
- **Technical Blog & Case Studies (`blog/`, `studija-*.html`)**: Dedicated SEO & AEO/GEO landing pages, Serbian e-commerce card payment and NBS IPS QR implementation guides, and verified client case studies.
- **Internal Admin Portal (`admin.milanwebportal.com`)**: Centralized dashboard for monitoring operations, client requests, and automated IndexNow submissions.

---

## System Architecture

```mermaid
flowchart TD
    Visitor[Client / Site Visitor] -->|HTTPS| CDN[Netlify Global Edge CDN]

    subgraph Frontend Layer
        CDN --> Main[Agency Portal index.html]
        CDN --> Estimator[Cost Estimator procena.html]
        CDN --> Portfolio[Portfolio Engine projects.html]
        CDN --> Payment[Client Checkout payment.html]
        CDN --> Status[Status Dashboard status/]
    end

    subgraph Serverless Edge Services
        CDN --> Forms[forms.js / Netlify Functions]
        CDN --> Analytics[analytics.js]
        CDN --> EdgeMonitor[Supabase Edge Function: check-sites]
    end

    subgraph Data & Storage
        Forms --> Webhooks[Email & Webhook Dispatchers]
        EdgeMonitor --> Supabase[(Supabase DB: Health & Uptime Logs)]
        Status -->|Real-time Poll| Supabase
    end
```

---

## Tech Stack

| Technology                   | Role                  | Highlights                                                                     |
| :--------------------------- | :-------------------- | :----------------------------------------------------------------------------- |
| **Vite 8 & Vanilla JS**      | Core Engine           | Ultra-fast bundling, GSAP 3.15 animations, minimal JS overhead, and instant DOM operations. |
| **Tailwind CSS 3.4**         | Design System         | Fully responsive, custom dark theme tokens, and bespoke glassmorphism effects. |
| **Netlify Edge & Functions** | Hosting & Serverless  | Zero cold-start API endpoints, security headers, and webhook routing.          |
| **Supabase**                 | Cloud Database & Edge | Real-time telemetry, automated status checks, and data persistence.            |

---

## Local Development & Build

### Prerequisites

- **Node.js**: Version 18.x, 20.x, or 22.x LTS
- **npm**: Version 9.x or newer

### Setup

```bash
# Clone the repository
git clone https://github.com/milan-petkovski/Milan-Web-Portal.git
cd Milan-Web-Portal

# Install dependencies
npm install

# Start local development server
npm run dev
```

### Build for Production

```bash
npm run build
```

---

## ☕ The Story & Support

Hi! I am Milan, a 20-year-old student and web developer from Serbia. I founded **Milan Web Portal** to craft high-conversion digital ecosystems, custom web applications, and fast, scalable infrastructure for businesses and creators.

If you appreciate my work, open-source projects, or web tools, and want to support my late-night coding sessions, you can support my work:

- 💖 [Support my work via PayPal](https://paypal.me/milanwebportal)

Every contribution helps me maintain servers, build new open-source initiatives, and push the boundaries of modern web engineering. Thank you!

---

## License & Contact

- **Founder & Lead Developer**: Milan Petkovski
- **Official Website**: [https://milanwebportal.com](https://milanwebportal.com)
- **Direct Inquiries**: `contact@milanwebportal.com`
- **LinkedIn**: [Milan Petkovski](https://linkedin.com/in/milan--petkovski)
- **Support**: 💖 [Support via PayPal](https://paypal.me/milanwebportal)

---

<p align="center">Made with ❤️ by <b>Milan Web Portal</b></p>
