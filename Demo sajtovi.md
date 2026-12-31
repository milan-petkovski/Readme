# Premium Client Demos & Unified Demo Hub

<p>
  <img src="https://img.shields.io/badge/Projects-44_Total-emerald" alt="44 Projects" />
  <img src="https://img.shields.io/badge/Demo_Hub-43_Published-d3ad7f" alt="43 Published on Hub" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-ISC-blue.svg" alt="License: ISC" /></a>
  <img src="https://img.shields.io/badge/HTML5%20%2F%20CSS3%20%2F%20JS-Zero_Build-E34F26" alt="HTML5 CSS3 JS" />
  <img src="https://img.shields.io/badge/Vite-8.x-646CFF?logo=vite&logoColor=white" alt="Vite 8" />
  <img src="https://img.shields.io/badge/React-19.x-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Netlify-Edge_Functions-00C7B7?logo=netlify&logoColor=white" alt="Netlify Edge Functions" />
</p>

A unified monorepo and automated publishing platform hosting **44 client demo projects & prototypes** (**43** published through the **Unified Demo Hub** at `https://demo.milanwebportal.com/<slug>/`: **29** zero-build standalone HTML/CSS/JS sites and **14** pre-built legacy Vite/React demos, plus **1** standalone interactive greeting app `Rodjendan`). Every client demo is art-directed, mobile-first, and focused on conversion rather than generic templates.

> **"If you can't wow them with a demo, you won't win the contract."**  
> One repository, one Netlify deployment, instant subfolder publishing, automated expiry guard, and a PIN-protected internal dashboard.

## Unified Demo Hub Architecture (`demo.milanwebportal.com`)

Instead of managing dozens of separate Netlify sites, every client demo deploys from this single repository (`main`) into the unified Netlify project `mwp-demos` (`https://demo.milanwebportal.com`):

- **Central Registry (`demos-registry.json`):** Single source of truth for all `43` published demos (`slug`, `client`, `created`, `updated`, `expires`, `type`, `spaSlugs`, and case-insensitive `excludedFolders`).
- **Fast Static Assembler (`scripts/assemble-demos.mjs`):** Runs on Netlify build (`~1s` with `NPM_FLAGS="--dry-run"`), copies all `29` plain HTML demos and `14` pre-built `legacy-builds/`, injects `<meta name="robots" content="noindex, nofollow">` and `/mwp-demo-guard.js`, and generates the `/demo/` overview dashboard (`public-demos/`).
- **Centralized Demo Guard (`mwp-demo-guard.js`):**
  - Renders a pinned top bar (`Besplatan demo za <Klijent> | Aktivan do <DD.MM.YYYY.>`) with a direct **`Piši za izmene`** WhatsApp CTA and automatic fixed/sticky navbar offset adjustment.
  - Automatically displays a branded Milan Web Portal expiry lock screen after the 10-day window (bypassable on `localhost`, `file:`, or via `?preview=1`, testable via `?test_expired=1`).
  - Silently records demo opens via Supabase RPC (`public.demo_views`) for live sales follow-up tracking, with persistent owner-device exclusion (`mwp_ignore_views` set via `?preview=1` or `?ignore_views=1`, resettable via `?ignore_views=0`).
- **PIN-Protected Internal Hub (`/demo`):** Protected server-side by a Netlify Edge Function (`netlify/edge-functions/demo-hub-auth.ts`) with constant-time PIN verification (`DEMO_HUB_PIN`), signed HMAC-SHA256 `HttpOnly` session cookies (30 days), `no-store` caching, and a sortable/filterable client dashboard (`scripts/demo-hub-template.html`).
- **Routing, SEO Isolation & Custom 404 (`netlify.toml`, `404.html`, `robots.txt`):** Root `/` redirects (`302`) to `https://milanwebportal.com/demo`, SPA rewrites handle legacy React routers (`duomo`, `elena-vance`, `pravi-spoj`), `X-Robots-Tag: noindex, nofollow` + `Disallow: /` keep client drafts out of search engines, and unmatched paths render a branded `404.html`.
- **Automated Hub Verification (`scripts/verify-hub.mjs`):** Zero-dependency integrity checker (`npm test`) validating registry schemas, slug uniqueness, case-insensitive exclusions, legacy builds, `netlify.toml` SPA rules, UTF-8 without BOM, guard injection, and assembled output.

## Strategic Portfolio Showcase (44 Projects)

Each project was built with a specific client goal in mind: proving that a bespoke digital presence can be delivered fast and engineered for conversion.

| Project                     | Hub Type        | Client Niche               | Strategic Focus                                                 |
| :-------------------------- | :-------------- | :------------------------- | :-------------------------------------------------------------- |
| **Restoranvizija**          | Legacy (Vite)   | Fine Dining / Fusion       | Visual storytelling & premium reservation UX.                   |
| **Vegeterija**              | Legacy (Vite)   | Health & Lifestyle         | Fresh, vibrant aesthetics with lightning-fast load times.       |
| **Chicolata mazz**          | Legacy (Vite)   | Luxury Artisanal           | High-end product showcase with glassmorphism & fluid motion.    |
| **Grilli**                  | Legacy (Vite)   | Classic Steakhouse         | Dark, mood-driven design that triggers immediate appetite.      |
| **Kafana Prijepolje**       | Legacy (Vite)   | Cultural / Ethnic          | Blending traditional hospitality with modern web accessibility. |
| **Eco Coolers Pro**         | Legacy (Vite)   | B2B / Industrial           | Clean, professional layout focused on lead generation & specs.  |
| **Elena Vance**             | Legacy (Vite)   | Personal Branding          | Editorial typography and minimalist portfolio flow.             |
| **Duomo**                   | Legacy (Vite)   | Fast-Casual Italian        | Mobile-first interactive menus for on-the-go conversion.        |
| **Donji Grad**              | Legacy (Vite)   | Urban Social / Cafe        | Scroll-triggered lifestyle animations that build brand vibe.    |
| **Cosak**                   | Legacy (Vite)   | Local Bistro / Bar         | Hyper-optimized one-tap information access.                     |
| **Kafanica Kod Dede**       | Legacy (Vite)   | Rustic / Traditional       | Custom illustrative elements for unique brand identity.         |
| **Kararavan International** | Legacy (Vite)   | Logistics / Travel         | Complex data routing handled with elegant, simple UI.           |
| **Pravi Spoj**              | Legacy (Vite)   | Modern Networking          | High-friction form optimization using Zod & TanStack.           |
| **Pozivnice.mj**            | Legacy (Vite)   | Event & Wedding Stationery | Interactive RSVP flows & luxury digital invitations.            |
| **The Cups Cafeteria**      | HTML / CSS / JS | Specialty Coffee Roaster   | Artisanal brand storytelling & dynamic coffee menus.            |
| **Midorijama House**        | HTML / CSS / JS | Architecture & Hospitality | Zen minimalist aesthetic, high-res visual gallery.              |
| **Igraonica Uzivancija**    | HTML / CSS / JS | Kids Playcenter & Venue    | Vibrant, family-friendly layout & reservation inquiries.        |
| **Frizerski salon**         | HTML / CSS / JS | Luxury Men's Grooming      | Dark aesthetic, transparent pricing & instant WhatsApp booking. |
| **Slatka Mala Kafanica**    | HTML / CSS / JS | Traditional Serbian Tavern | Warm rustic charm, interactive menu & table reservations.       |
| **Valore Interiors**        | HTML / CSS / JS | Bespoke Interior & Joinery | High-end dark minimalism, category portfolio & mobile leads.    |
| **Tim Plast**               | HTML / CSS / JS | PEHD Tanks & Reservoirs    | Interactive tank & septic volume configurator, WhatsApp & email leads. |
| **MB Shop**                 | HTML / CSS / JS | Boutique Gift & Kids Shop  | Clean catalog layout, Eugen chocolates & instant WhatsApp order. |
| **Ora Books**               | HTML / CSS / JS | Publishing & Bookbinding   | Editorial elegance, live publishing cost calculator, sample excerpts & author consultation booking. |
| **Ana Drobnjak**            | HTML / CSS / JS | Nutrition & Dietetics      | Personalized nutrition plans, interactive client onboarding & 48h plan turnaround. |
| **DM Professional**         | HTML / CSS / JS | Accounting & Finance       | Specialized bookkeeping for construction firms & SMEs, direct lead inquiries. |
| **Keramičar Miša**          | HTML / CSS / JS | Tile & Ceramic Craft       | Bathroom & terrace tiling portfolio, one-tap Viber/WhatsApp call and inquiry. |
| **Kickpoint.rs**            | HTML / CSS / JS | Streetwear & Sneakers      | Top trending sneaker drops in Serbia, cash on delivery & 48h home delivery. |
| **DI PLANS**                | HTML / CSS / JS | Construction Engineering   | Engineering & technical consulting, property inspection & documentation audits. |
| **3D Stolarski Šabloni**    | HTML / CSS / JS | Carpentry & 3D Tools       | Custom 3D-printed templates for carpenters, quick ordering & precision tools. |
| **SILA Beauty Studio**      | HTML / CSS / JS | Aesthetic & Body Treatments | Doctor-supervised EMS, cavitation, lymphatic drainage & IV therapy with consultation booking. |
| **Prevent Plus Q**          | HTML / CSS / JS | Workplace Health & Safety  | B2B OSH compliance, risk assessment documentation & direct consultation scheduling in Belgrade. |
| **Klima Centar Valjevo**    | HTML / CSS / JS | HVAC & Heat Pumps          | AC and heat pump sales, installation, servicing, pricing overview & one-tap inquiry in Valjevo. |
| **Protect Center**          | HTML / CSS / JS | Technical Inspections & OSH | Workplace safety, electrical & environmental testing with instant quote flow in Užice. |
| **Studio S**                | HTML / CSS / JS | Illuminated Signs & Print  | Custom neon/LED signage, vehicle wraps, large-format print & gallery showcase in Niš. |
| **Krstić Parketi**          | HTML / CSS / JS | Parquet & Wood Flooring    | Parquet installation, sanding, polishing & lacquering with instant WhatsApp inquiry. |
| **A. Jovanov obrada kamena**| HTML / CSS / JS | Stone Masonry & Marble     | Custom monuments, granite countertops & staircases with direct phone and email inquiry. |
| **Lakić Ekspert Auto Centar**| HTML / CSS / JS| Vehicle Inspection & Insurance | Technical inspection, vehicle registration, insurance & appointment booking in Sombor. |
| **Trgovina Ilić**           | HTML / CSS / JS | Local Grocery & Delicatessen | Weekly deals catalog, fresh produce & bakery highlights, opening hours & directions in Užice. |
| **Kamenorezačka radnja Čarapani** | HTML / CSS / JS | Stone Masonry & Monuments | Granite monuments, stone cutting, lettering & direct phone inquiry in Kamenare, Kruševac. |
| **Granit Crnoglavac**       | HTML / CSS / JS | Marble & Granite Craft     | Custom stone, marble and granite processing, memorial catalog & direct consultation in Vrnjačka Banja. |
| **SZR Bradeks**             | HTML / CSS / JS | Concrete Fencing & Production | Reinforced concrete fence models, interactive gallery, production specs & installation in Pančevo. |
| **Preventiva 012**          | HTML / CSS / JS | OSH, Fire Safety & ADR     | Licensed workplace safety, fire protection, environmental compliance, MUP permit gallery & B2B quotes in Požarevac. |
| **Dental Desire**           | HTML / CSS / JS | Dental & Anti-Aging Clinic | Painless dentistry, implantology, prosthetics, non-invasive aesthetic treatments & appointment booking in Surčin. |
| **Rodjendan** *(excluded)*  | Standalone App  | Interactive Greeting       | Interactive birthday card with microphone candle blowing, realistic flame & fireworks. |

## Developer Workflow

### 1. Assemble & Verify Unified Demo Hub (No `npm install` Required)

Both `assemble-demos.mjs` and `verify-hub.mjs` use pure Node.js built-ins:

```bash
npm run assemble   # Builds public-demos/ + /demo/ overview hub
npm test           # Runs scripts/verify-hub.mjs integrity audit
```

### 2. Preview Locally

Serve the assembled hub or an individual standalone HTML demo locally:

```bash
npx serve "public-demos"
# or directly open a single standalone demo folder:
npx serve "bradeks"
```

### 3. Legacy Vite / React Workspaces (Only if Rebuilding a Legacy Demo)

All `14` legacy Vite demos are pre-built inside `legacy-builds/<slug>/` for fast Netlify deploys. Only install dependencies if you need to edit and rebuild one of those older workspaces:

```bash
npm install
cd "Restoranvizija"
npm run dev
```

---

## The Story & Support

Hi! I am Milan, a 20-year-old student and web developer from Serbia. I created this collection of production-grade client prototypes to demonstrate what is possible when tailored design meets sub-second web performance.

If these prototypes inspire your projects or save you development time and you want to support my late-night coding sessions, you can buy me a coffee!

[Support my work via PayPal](https://paypal.me/milanwebportal)

Every donation means a lot and helps me maintain and build new open-source projects. Thank you!

---

<p align="center">Made by <b>Milan Web Portal</b></p>
