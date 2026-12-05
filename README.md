<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.png">
  <img src="assets/header-light.png" alt="Kayke Quadros, Product Engineer and Forward Deployed Engineer. I take products from zero to production, close to the people who use them." width="100%">
</picture>

### Hi, I'm Kayke 👋

Product Engineer. I take products from idea to production as the only engineer, and I stay close to the people who use them. I work **AI-native**: I write the specs and architecture decisions, direct coding agents (Claude Code, Codex), review every change, and own testing, security and production.

### Results

- ⏱️ **Same-day turnaround.** A new clinic got stuck onboarding at 11 a.m. By 4 p.m., five scoped features were live.
- 🎙️ **Voice note to production overnight.** A therapist reported a bug in a WhatsApp voice note at 8 a.m. The fix, plus a new feature for two-child sessions, was live the next morning.
- 📈 **Daily use.** One clinic ran 106 sessions and 43 signed clinical notes through the product in 30 days. 7 clinics were active in a 21-day window, all on trial.
- 🤝 **One customer's request became a B2B product.** She wanted to use the reports with her own clients, under her own brand. The first white-label version shipped in a day, self-serve checkout within a week, and her follow-up requests within two weeks.
- 🛡️ **Privacy-first analytics.** PostHog with a schema-validated event catalog, a lint rule that blocks raw tracking calls, and no personal data. A pre-deploy check caught a scrubber bug that would have merged every user into one ID.
- 🔧 **Payments incident fixed in three layers.** Webhooks from other apps could pause the payment queue, and broken idempotency was dropping real retries. Fixed with mutation-checked tests.

### What I've shipped

| | |
|---|---|
| 🩺 **Clinical SaaS for therapy clinics** | PostgreSQL row-level security · append-only records · Ed25519-signed notes · database, files and API in São Paulo (LGPD) · 12,700+ automated tests in a pre-deploy gate · p95 92 ms at beta scale |
| 📱 **Consumer subscription app (web + Android)** | Stripe, Pix Automático and RevenueCat · PostHog funnels · 1,250+ tests |
| 📊 **B2B reporting product** | White-label PDF pipeline on headless Chromium · an audit that generated 7,776 PDFs closed a quota race condition |

> These products live in private repositories. Public examples are on the way.

### Stack

<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/TypeScript-21262D?style=for-the-badge&logo=typescript&logoColor=3178C6"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-EAEEF2?style=for-the-badge&logo=typescript&logoColor=3178C6&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/React-21262D?style=for-the-badge&logo=react&logoColor=61DAFB"><img alt="React" src="https://img.shields.io/badge/React-EAEEF2?style=for-the-badge&logo=react&logoColor=087EA4&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Next.js-21262D?style=for-the-badge&logo=nextdotjs&logoColor=white"><img alt="Next.js" src="https://img.shields.io/badge/Next.js-EAEEF2?style=for-the-badge&logo=nextdotjs&logoColor=000000&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/React_Native-21262D?style=for-the-badge&logo=react&logoColor=61DAFB"><img alt="React Native" src="https://img.shields.io/badge/React_Native-EAEEF2?style=for-the-badge&logo=react&logoColor=087EA4&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Expo-21262D?style=for-the-badge&logo=expo&logoColor=white"><img alt="Expo" src="https://img.shields.io/badge/Expo-EAEEF2?style=for-the-badge&logo=expo&logoColor=000020&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Node.js-21262D?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E"><img alt="Node.js" src="https://img.shields.io/badge/Node.js-EAEEF2?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Fastify-21262D?style=for-the-badge&logo=fastify&logoColor=white"><img alt="Fastify" src="https://img.shields.io/badge/Fastify-EAEEF2?style=for-the-badge&logo=fastify&logoColor=000000&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/PostgreSQL-21262D?style=for-the-badge&logo=postgresql&logoColor=4169E1"><img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-EAEEF2?style=for-the-badge&logo=postgresql&logoColor=4169E1&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/MongoDB-21262D?style=for-the-badge&logo=mongodb&logoColor=47A248"><img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-EAEEF2?style=for-the-badge&logo=mongodb&logoColor=47A248&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Drizzle-21262D?style=for-the-badge&logo=drizzle&logoColor=C5F74F"><img alt="Drizzle" src="https://img.shields.io/badge/Drizzle-EAEEF2?style=for-the-badge&logo=drizzle&logoColor=4D7C0F&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Zod-21262D?style=for-the-badge&logo=zod&logoColor=3E67B1"><img alt="Zod" src="https://img.shields.io/badge/Zod-EAEEF2?style=for-the-badge&logo=zod&logoColor=3E67B1&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Cloudflare-21262D?style=for-the-badge&logo=cloudflare&logoColor=F38020"><img alt="Cloudflare" src="https://img.shields.io/badge/Cloudflare-EAEEF2?style=for-the-badge&logo=cloudflare&logoColor=F38020&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/PostHog-21262D?style=for-the-badge&logo=posthog&logoColor=F9BD2B"><img alt="PostHog" src="https://img.shields.io/badge/PostHog-EAEEF2?style=for-the-badge&logo=posthog&logoColor=1D4AFF&labelColor=EAEEF2"></picture>
<picture><source media="(prefers-color-scheme: dark)" srcset="https://img.shields.io/badge/Stripe-21262D?style=for-the-badge&logo=stripe&logoColor=635BFF"><img alt="Stripe" src="https://img.shields.io/badge/Stripe-EAEEF2?style=for-the-badge&logo=stripe&logoColor=635BFF&labelColor=EAEEF2"></picture>

### Before software

Nine years leading digital production at a UFMG public science museum: interactive installations and fulldome films for 90,000+ visitors a year, shipped on fixed public launch dates.

### Let's talk

Open to **Product Engineer** and **Forward Deployed Engineer** roles. Remote from Brazil with flexible hours (US and EU overlap from 5 a.m. BRT), as a contractor through my own registered company or full-time. Open to relocation with sponsorship.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kaykequadros-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaykequadros/)
