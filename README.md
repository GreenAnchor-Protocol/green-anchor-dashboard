# GreenAnchor Dashboard 📊 🚀

An enterprise-grade, server-side rendered (SSR) interface for the GreenAnchor Protocol. Built with Next.js to provide a seamless, high-performance experience for Real-World Asset (RWA) management on Stellar.

## 🏗️ Tech Stack
- **Framework:** Next.js 15 (App Router)
- **Styling:** Tailwind CSS + Shadcn/ui (Enterprise-ready components)
- **State & Data:** TanStack Query + Server Actions
- **Wallet Integration:** `@stellar/freighter-api` + Stellar SDK
- **Authentication:** NextAuth.js + SEP-10 (Stellar Web Authentication)

## 🌟 Key Features
- **Server-Side Rendering (SSR):** Instant loading of ESG portfolio data and real-time Stellar DEX prices.
- **Secure Wallet Auth:** Implementation of **SEP-10** via Next.js middleware to ensure session security without storing private keys.
- **Dynamic Impact Maps:** Visualizing carbon credit sources using `react-leaflet` and Tailwind-styled map overlays.
- **On-Chain Retirement:** Integrated Soroban contract interaction for "burning" assets and generating "Proof of Green" certificates.
- **Optimized Assets:** Using Next.js `Image` and `Font` optimization for a premium, institutional-grade look.

## 📂 Project Structure
```text
├── app/              # Next.js App Router (Pages & Server Actions)
├── components/       # Shadcn UI & Custom ESG Components
├── hooks/            # Custom Stellar & Wallet hooks
├── lib/              # Stellar SDK & Soroban client configs
├── public/           # Static assets (Certificates & Icons)
└── styles/           # Tailwind global configurations


🚀 Getting Started
Clone & Install:

Bash
git clone [https://github.com/GreenAnchor-Protocol/green-anchor-dashboard.git](https://github.com/GreenAnchor-Protocol/green-anchor-dashboard.git)
cd green-anchor-dashboard
npm install
Environment Setup:
Create a .env.local file:

Code snippet
NEXT_PUBLIC_HORIZON_URL=[https://horizon-testnet.stellar.org](https://horizon-testnet.stellar.org)
NEXT_PUBLIC_NETWORK_PASSPHRASE="Test SDF Network ; September 2015"
API_SECRET_KEY=your_internal_nestjs_key
Run Development Server:

Bash
npm run dev
