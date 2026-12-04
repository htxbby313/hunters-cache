<div align="center">

  <img src="public/assets/logo-icon.png" alt="Hunter's Cache Logo" width="128" height="128" style="border-radius:24px; margin-bottom: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.25);" />

  # Hunter's Cache
  ### Nationwide Hunting Gear Resale &bull; GunTab Escrow Protection &bull; Verified FFL Dealer Network

  [![Live Platform](https://img.shields.io/badge/Platform-hunterscacheusa.com-2E4F24?style=for-the-badge&logo=google-chrome&logoColor=white)](https://hunterscacheusa.com)
  [![Production Deployment](https://img.shields.io/badge/Deployment-Netlify%20%7C%20Neon%20Postgres-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://hunterscacheusa.com)
  [![Escrow Protection](https://img.shields.io/badge/Escrow-GunTab%20Verified-10B981?style=for-the-badge&logo=shield&logoColor=white)](OPERATIONS.md)
  [![FFL Network](https://img.shields.io/badge/FFL%20Network-ATF%20Compliant-3B82F6?style=for-the-badge&logo=target&logoColor=white)](OPERATIONS.md)
  [![Ownership](https://img.shields.io/badge/Ownership-Privately%20Owned-E05A47?style=for-the-badge)](LICENSE)

  <p align="center">
    <strong>Experience Hunter's Cache live:</strong> <a href="https://hunterscacheusa.com"><strong>https://hunterscacheusa.com</strong></a> &bull; <a href="https://github.com/htxbby313/hunters-cache"><strong>GitHub Repository</strong></a>
  </p>

</div>

---

## 🧭 About Hunter's Cache

**Hunter's Cache** ([hunterscacheusa.com](https://hunterscacheusa.com)) is a premier nationwide hunting gear resale marketplace and regulated outdoor equipment exchange engineered specifically for hunters across every discipline, game species, season, and terrain.

Headquartered in Dallas, Texas, Hunter's Cache bridges the trust, compliance, and security divide in pre-owned hunting commerce. While generic peer-to-peer classifieds and social media groups are rife with payment scams, counterfeit optics, stolen goods, and illicit transfers, Hunter's Cache establishes an institutional-grade, legally compliant ecosystem. By uniting **GunTab escrow payment rails**, real-time **Federal Firearms License (FFL) dealer verification**, and an **evidence-based market price valuation engine**, the platform ensures that every transaction—from precision mountain optics and technical waterfowl apparel to regulated sporting arms—is authentic, protected, and fully compliant with federal and state regulations.

### The Hunter's Trust & Escrow Standard
Unlike unvetted peer-to-peer forums or classified boards that leave outdoor enthusiasts vulnerable to chargebacks and non-delivery, Hunter's Cache enforces strict operational integrity:
* **100% GunTab Escrow Protection:** Buyer funds remain secured in regulated escrow until the shipment is delivered and the buyer completes the inspection window, eliminating payment fraud and fraudulent chargebacks.
* **Zero Raw Financial Storage:** Hunter's Cache never receives, processes, or stores raw credit card or banking credentials; all transactions flow through regulated, bank-grade checkout infrastructure.
* **Mandatory ATF FFL Compliance:** All regulated sporting arms and receivers transfer exclusively through licensed FFL dealers with mandatory in-person Form 4473 and NICS background checks.
* **Evidence-Based Pricing Integrity:** Zero fabricated reviews, fake seed transactions, or artificial asking-price inflation; market pricing intelligence is strictly anchored to verifiable completed sales comparables.

---

## ⚡ Core Sections & Signature Capabilities

### 1. Interactive Nationwide Gear Marketplace & Field-Grounded Discovery
Hunting gear requirements vary drastically by quarry, season, and geography. Hunter's Cache features a specialized taxonomy engineered for hunters, categorizing gear across species, regional terrain, and field condition rather than generic consumer classifications.

<div align="center">
  <img src="docs/screenshots/homepage-viewport.png" alt="Hunter's Cache Marketplace Platform" width="100%" style="border-radius:12px; margin: 12px 0; border: 1px solid #2d3748; box-shadow: 0 8px 24px rgba(0,0,0,0.18);" />
  <p><em>Hunter's Cache production marketplace: Field-calibrated gear discovery organized by species, region, and verified condition.</em></p>
</div>

* **7 Core Hunting Disciplines:** Dedicated categories for Waterfowl, Big Game, Turkey, Upland Bird, Small Game & Varmint, Bowhunting, and Technical Apparel.
* **7 Regional Biome Filters:** Curated discovery for Northeast, Southeast, Midwest, West/Rockies, Southwest, Pacific NW, and Alaska hunting conditions.
* **Seasonal & Habitat Calibration:** Tailored for early-season archery hardwoods, flooded timber flyways, backcountry high-country tundra, and late-season winter blinds.
* **Standardized Condition Verification:** Transparent pre-owned grading (Brand New in Box, Like New, Field Tested, Well Cared For) backed by high-resolution documentation.

---

### 2. GunTab Escrow Checkout & End-to-End Buyer/Seller Protection
Payment fraud, fake tracking numbers, and chargeback disputes plague private outdoor transactions. Hunter's Cache integrates GunTab—the recognized gold standard in secure outdoor and firearm payments—to protect both buyers and sellers.

<div align="center">
  <table>
    <tr>
      <td width="50%" align="center">
        <img src="public/assets/hero-backcountry.jpg" alt="Backcountry & Big Game" width="100%" style="border-radius:10px; max-height:220px; object-fit:cover;" />
        <br /><strong>Western Backcountry & Big Game</strong>
      </td>
      <td width="50%" align="center">
        <img src="public/assets/hero-marsh.jpg" alt="Flooded Timber & Waterfowl" width="100%" style="border-radius:10px; max-height:220px; object-fit:cover;" />
        <br /><strong>Flooded Timber & Waterfowl</strong>
      </td>
    </tr>
  </table>
  <p><em>Species-specific gear curation engineered for harsh regional biomes and demanding wilderness pursuits.</em></p>
</div>

* **Inspection-Gated Disbursements:** Seller payouts are released only after the buyer receives and verifies the gear during the designated inspection window.
* **Regulated vs. Non-Regulated Separation:** Automated classification (`guntab_listing_type`) separating general apparel and camping gear from ammunition, magazines, suppressors, and firearms.
* **Inventory Reservation Integrity:** Listings are automatically locked upon invoice creation and return to active status only upon verified cancellation, expiration, or refund.
* **Transparent Marketplace Economics:** Sellers enjoy an introductory 0% fee on their first completed transaction, followed by a competitive 5% platform fee capped at $250.

---

### 3. Verified ATF FFL Dealer Network & Regulatory Transfer Engine
Federal and state firearms compliance requires absolute precision. Hunter's Cache embeds real-time Federal Firearms License (FFL) validation and geospatial dealer search to ensure zero unlawful or non-compliant transfers.

* **Geospatial Dealer Locator:** Integrated lookup API (`/api/ffl/nearby`) finding active, verified FFL holders within any U.S. ZIP code or geographic radius.
* **ATF License Status Verification:** Automated cross-referencing against active federal licensing databases prior to generating shipping labels.
* **Commercial Chain of Custody:** Regulated items ship strictly to confirmed commercial FFL business premises for in-person identification, Form 4473 execution, and background checks.
* **Zero Manual Override Policy:** Operational safeguards strictly prohibit manual FFL status overrides from emails or screenshots without authenticated provider confirmation.

---

### 4. Evidence-Based Market-Price Valuation & Fair Market Engine
Pre-owned hunting assets—from premium European glass (Swarovski, Zeiss) to technical mountaineering systems (KUIU, Sitka, Stone Glacier)—suffer from speculative asking-price manipulation. Hunter's Cache provides objective market clarity.

* **Completed-Sale Comparables:** The valuation engine requires at least three attributable, completed-sale data points (`market_comparables`) before displaying fair market estimates.
* **Anti-Gouging Intelligence:** Distinguishes between completed transaction prices and speculative asking prices, protecting hunters from inflated listings.
* **Data-Backed In-App Offers:** Prospective buyers can submit structured offers grounded in verifiable comparable sales directly through the encrypted messaging protocol.
* **True Depreciation Modeling:** Helps sportsmen accurately assess residual asset value across optics, bows, tree saddles, and apparel.

---

### 5. Sovereign Operational Infrastructure, Moderation & Audit Defense
Hunter's Cache is engineered with enterprise-grade operational controls, administrative safeguards, and audit ledgers to maintain marketplace compliance and user safety.

<div align="center">
  <img src="docs/screenshots/homepage-full-page.png" alt="Hunter's Cache Full Page Ecosystem" width="100%" style="border-radius:12px; margin: 12px 0; border: 1px solid #2d3748; box-shadow: 0 8px 24px rgba(0,0,0,0.22);" />
  <p><em>Full-page production ecosystem: Regional scouting guides, seller analytics dashboards, and encrypted buyer-seller messaging.</em></p>
</div>

* **Immutable Cryptographic Audit Events:** Every administrative action, listing reservation, account status change, and dispute is recorded in an immutable ledger (`audit_events`).
* **Encrypted Buyer–Seller Messaging:** Native conversation threads (`conversations`, `messages`) keep listing negotiations on-platform and preserve evidence for dispute resolution.
* **Proactive Safety & Fraud Moderation:** Automated priority queues for reporting suspicious listings, counterfeit equipment, off-platform payment solicitations, or stolen gear.
* **Restricted Operations Gating:** Operations endpoints and market data administration are secured with high-entropy administrative keys (`OPERATIONS_ADMIN_KEY`).

---

## 🔒 Proprietary Ownership & Intellectual Property

> ### ⚠️ PROPRIETARY NOTICE & ALL RIGHTS RESERVED
> **Hunter's Cache** ([https://hunterscacheusa.com](https://hunterscacheusa.com)), including all associated software code, platform web applications, escrow integration workflows, market-price valuation algorithms, FFL locator services, moderation architectures, operational policies, contracts, branding assets, logos, design systems, and database schemas, is **privately owned and proprietary software of Coleman & Co Holdings LLC dba Hunter's Cache**.
>
> **The license, intellectual property, source code, and proprietary rights to these systems belong exclusively to Tay Coleman / Coleman & Co Holdings LLC.**
>
> * **Strictly Proprietary Software:** This repository, software codebase, and all accompanying documentation are strictly confidential, trade-secret protected, and proprietary. No public license, open-source grant, or implied permission is granted to any party.
> * **Prohibited Uses:** Unauthorized copying, duplication, reproduction, distribution, sublicensing, modification, reverse engineering, decompilation, scraping, commercial exploitation, or incorporation into third-party services is strictly prohibited by law.
> * **AI & Machine Learning Restrictions:** Unauthorized use of this codebase, documentation, market data, or operational architectures to train, fine-tune, or benchmark external artificial intelligence or machine learning models without express prior written consent from Coleman & Co Holdings LLC is expressly prohibited.
> * **Trademarks & Brand Identity:** The *Hunter's Cache* name, logo, mark, trade dress, and the `hunterscacheusa.com` domain name are the exclusive intellectual property of Coleman & Co Holdings LLC.
> * **Regulatory Compliance Disclaimer:** Hunter's Cache operates as a technology platform facilitating lawful outdoor gear and regulated equipment commerce. Regulated firearms transfers are facilitated exclusively through licensed third-party Federal Firearms Licensees (FFLs) in strict compliance with federal, state, and local laws. Hunter's Cache does not manufacture, inventory, take physical possession of, or ship firearms.

For complete legal terms, refer to the [LICENSE](LICENSE) file in the root of this repository.

---

## 🛠️ Platform Architecture & Quick Start

Hunter's Cache is architected for speed, regulatory compliance, and resilience using a modern React frontend paired with a modular Express/Netlify serverless API.

### Tech Stack
* **Frontend:** React 19, Vite, Modern CSS Architecture, SVG Icon Sprite Engine.
* **API & Serverless Layer:** Node.js, Express, `serverless-http` Netlify Functions.
* **Database & Storage:** Neon Cloud PostgreSQL (Production) / SQLite with WAL mode (Local Development).
* **Payment & Escrow Rails:** GunTab REST API & Webhook Signature Verification.
* **Regulatory Compliance:** ATF Federal Firearms License (FFL) Geospatial Lookup API.
* **Authentication & Security:** JWT authentication, bcrypt password hashing, server-side secret isolation.

### Local Development Setup
Requirements: Node.js 22 or later and npm.

```powershell
# 1. Clone and enter the repository
git clone https://github.com/htxbby313/hunters-cache.git
cd hunters-cache

# 2. Install project dependencies
npm install

# 3. Start the Vite React client (http://localhost:5173)
npm run dev

# 4. In a separate terminal, launch the Express API server (http://localhost:3000)
npm run server
```

### Production Build & Diagnostics
```powershell
# Build the production frontend distribution bundle
npm run build

# Run ESLint code quality and hook rules validation
npm run lint

# Preview the compiled production build locally
npm run preview
```

### Production Deployment
Hunter's Cache is configured for seamless deployment on **Netlify** static edge hosting and serverless functions (`netlify.toml`), containerized environments (`Dockerfile`), and cloud PostgreSQL (`DATABASE_URL`).

---

## 🌐 Quick Links & Resources

* **Official Web Application:** [https://hunterscacheusa.com](https://hunterscacheusa.com)
* **GitHub Repository:** [https://github.com/htxbby313/hunters-cache](https://github.com/htxbby313/hunters-cache)
* **Operating Policies Manual:** [OPERATIONS.md](OPERATIONS.md)
* **Production Launch Checklist:** [LAUNCH_CHECKLIST.md](LAUNCH_CHECKLIST.md)
* **Proprietary License Agreement:** [LICENSE](LICENSE)

---

## 🏢 Business & Contact Details

* **Operating Entity:** Coleman & Co Holdings LLC dba Hunter's Cache
* **Founder & Managing Director:** Tay Coleman
* **Corporate Headquarters:** 539 W. Commerce St #2604, Dallas, TX 75208, United States
* **Customer Support & Inquiries:** [support@hunterscacheusa.com](mailto:support@hunterscacheusa.com)
* **FFL & Regulatory Compliance:** [compliance@hunterscacheusa.com](mailto:compliance@hunterscacheusa.com)
* **Executive & Legal Contact:** [legal@hunterscacheusa.com](mailto:legal@hunterscacheusa.com)

---

<div align="center">
  <sub>&copy; 2026 Coleman & Co Holdings LLC dba Hunter's Cache. All Rights Reserved. Built for hunters across game, season, and region.</sub>
</div>
