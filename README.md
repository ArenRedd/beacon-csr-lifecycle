<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/dots.svg?title=Beacon&subtitle=WhatsApp-Native+CSR+Lifecycle+Bridge&logo=whatsapp&mode=dark" />
    <img alt="Beacon — WhatsApp-Native CSR Lifecycle Bridge" src="https://shieldcn.dev/header/dots.svg?title=Beacon&subtitle=WhatsApp-Native+CSR+Lifecycle+Bridge&logo=whatsapp&mode=light" />
  </picture>
</p>

<p align="center">
  <a href="https://github.com/ArenRedd/beacon-csr-lifecycle/stargazers">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/stars/ArenRedd/beacon-csr-lifecycle.svg?variant=secondary&mode=dark" />
      <img alt="GitHub stars" src="https://shieldcn.dev/github/stars/ArenRedd/beacon-csr-lifecycle.svg?variant=secondary&mode=light" />
    </picture>
  </a>
  <a href="https://github.com/ArenRedd/beacon-csr-lifecycle/commits/main">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/last-commit/ArenRedd/beacon-csr-lifecycle.svg?variant=secondary&mode=dark" />
      <img alt="GitHub last commit" src="https://shieldcn.dev/github/last-commit/ArenRedd/beacon-csr-lifecycle.svg?variant=secondary&mode=light" />
    </picture>
  </a>
  <a href="https://nextjs.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/Next.js-16-zinc.svg?variant=secondary&logo=nextdotjs&mode=dark" />
      <img alt="Next.js 16" src="https://shieldcn.dev/badge/Next.js-16-zinc.svg?variant=secondary&logo=nextdotjs&mode=light" />
    </picture>
  </a>
  <a href="https://react.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/React-19-cyan.svg?variant=secondary&logo=react&mode=dark" />
      <img alt="React 19" src="https://shieldcn.dev/badge/React-19-cyan.svg?variant=secondary&logo=react&mode=light" />
    </picture>
  </a>
  <a href="https://www.typescriptlang.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/TypeScript-5-blue.svg?variant=secondary&logo=typescript&mode=dark" />
      <img alt="TypeScript 5" src="https://shieldcn.dev/badge/TypeScript-5-blue.svg?variant=secondary&logo=typescript&mode=light" />
    </picture>
  </a>
</p>

> **Turning messy field updates into audit-ready Section 135 compliance records.**

<p align="center">
  <img src="https://media2.giphy.com/media/13HgwGsXF0aiGY/giphy.gif" width="420" alt="Keeping calm while wrangling field updates" />
</p>

**Beacon** is a Next.js hackathon prototype (Wildcard Track — CSR Project Lifecycle Management) that captures scattered WhatsApp text, photo, and voice updates from CSR field partners at the source, structures them with per-field confidence scores, writes every change to a tamper-evident hash chain, and auto-drafts the statutory **CSR-2** annual report.

---

## Live Demo Walkthrough

<p align="center">
  <img src="docs/demo.gif" width="900" alt="Beacon CSR Lifecycle Bridge walkthrough" />
</p>

> **Interactive Architecture:** Click the diagram below to launch the [live interactive architecture explorer](https://arenredd.github.io/beacon-csr-lifecycle/architecture.html), or read [architecture.md](architecture.md).

<p align="center">
  <a href="https://arenredd.github.io/beacon-csr-lifecycle/architecture.html">
    <img src="docs/architecture-demo.gif" width="900" alt="Beacon interactive architecture diagram" />
  </a>
</p>

---

## Pages & Capabilities

| Route | Purpose |
| --- | --- |
| `/` | **Lifecycle Dashboard** — Portfolio overview, 7-stage progress strips, spend utilization, and pace-vs-plan risk flags (`On track` / `Diverging`) |
| `/intake` | **WhatsApp Intake** — Simulated text/photo/voice inbox, structured field extraction with confidence bars, human review/verify actions, and live simulator |
| `/audit` | **Audit Log** — Hash-chained block ledger (`SHA-256` / deterministic chain linkage) for Section 135 audit readiness |
| `/csr2` | **CSR-2 Draft** — Auto-drafted statutory CSR-2 report covering Sections A–E directly from verified lifecycle data |

---

## Tech Stack

- **Framework:** Next.js 16 (App Router, Turbopack)
- **UI & Motion:** React 19, TypeScript 5, Tailwind CSS v4, Framer Motion, Lucide React
- **State & Hashing:** Client-side lifecycle store (`lib/store.tsx`), Web Crypto `SHA-256` + block chain helpers (`lib/chain.ts`), simulated WhatsApp parser (`lib/parse.ts`), CSR-2 builder (`lib/crs2.ts`)

> **Note:** Intake messages, parsing confidence, and Twilio sandbox indicators are simulated client-side for hackathon demonstration (no live external database or Twilio/LLM API calls required).

---

## Quick Start

```bash
npm install
npm run dev      # http://localhost:3000
```

Verify lint:

```bash
npm run lint
```
