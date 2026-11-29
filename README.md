<div align="center">

# Hi, I'm Queite Schneider Castiglioni 

*Production multi-agent AI systems, deterministic guardrails, end-to-end payments, and defense-in-depth cloud architecture.*

![Portfolio](https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=white)
![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)
![Gmail](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)

</div>

---

## About Me

I design, build, and harden complete software products — from **multi-agent generative AI** and **deterministic anti-hallucination layers** to **financial ledgers**, **PostgreSQL security**, and **Google Cloud infrastructure**.

My engineering approach is built on three principles:

- **Verification over blind trust:** AI fails probabilistically, so critical paths are enforced in code — deterministic validation, idempotent webhooks, Playwright E2E tests, and CI/CD on every delivery.
- **AI-native delivery with rigorous review:** Spec-driven workflows, adversarial reviews, and automated test suites to ship at a team's pace without sacrificing reliability.
- **End-to-end ownership:** AI, backend, frontend, database, payments, and cloud infrastructure under one roof — fewer hand-offs and cohesive system design.

---

## Production Highlights

### 📚 [LivrosAdv](https://livros.adv.br/) — Multi-Agent Legal Book Platform

> *Next.js · Google ADK · Gemini · Vertex AI Search · Pub/Sub · Supabase · Asaas · Playwright*

- **Multi-agent orchestration:** Migrated generation from chained prompts to **Google ADK**, coordinating specialized agents for chapter orchestration, writing, ABNT citations, source research, and citation correction.
- **Isolated RAG & grounding:** Per-book RAG (**Vertex AI Search + Supabase**) over a curated legal knowledge base, combined with **Google Search grounding** for case law.
- **LLM-free deterministic anti-hallucination:** Every citation is validated in code against authorized sources with two-way auditing and bounded self-correction — avoiding up to hundreds of redundant model calls.
- **Narrative governance & editing:** Cross-chapter memory, book-wide example planning, whole-book review, and chat-based editing with structured diffs.
- **Resilient workers & cost routing:** Persistent **Cloud Pub/Sub** workers with automatic recovery and cost-based model routing (Gemini Pro for writing, Flash for support tasks).
- **Checkout & layered security:** Creation wizard with 3D flipbook preview, native checkout with order ledger, entitlements, reconciliation, upgrades, automated refunds/chargebacks, **PostgreSQL RLS**, column privileges, `SECURITY DEFINER`, **OIDC**, and **Cloudflare Turnstile**.

### 🚀 [Jurídico Viral](https://juridicoviral.com.br/) — AI Social Media SaaS

> *React · Supabase (PostgreSQL, Auth, Edge Functions) · Firebase Hosting · Google Cloud · Gemini · Asaas · Meta Graph API*

- **Full platform migration:** Moved backend and hosting off Lovable to **Supabase**, **Firebase Hosting**, and **Google Cloud** with direct Gemini integration.
- **Agent orchestration & verification:** Redesigned briefing chat, planner, and structured content generator (scripts, captions, carousels, images) with a manageable prompt/agent catalogue and two-step fake-news verification with automatic correction.
- **AI cost control:** Per-user daily quotas across all Edge Functions, admin panel, model fallback, retries, and error telemetry.
- **Recurring billing & Meta integration:** Native recurring subscriptions (Pix/card via **Asaas**), validated webhooks, dunning, self-service upgrades/cancellations, price A/B testing, **Cloud Scheduler** cron jobs, and direct Instagram/Facebook publishing via **Meta Graph API** (including Meta **App Review**).

### 🌾 Critical Systems & Cloud Hardening

- **[TRAG](https://www.trag.agr.br/) (Parametric Crop Insurance) & Aircraft Maintenance:** Quoting platform with subsidy/per-hectare pricing, policy simulation, drought and excess-rain indemnity rules, field-by-field validated bulk imports, 40-year daily rainfall exports (CHIRPS), and server-side proposal PDFs with climate charts via **Puppeteer** (*TypeScript, GraphQL, Prisma, Jest, GKE*). Also built technical PDF reports for an aircraft maintenance system.
- **Infrastructure Monitoring & Hardening:** SEO & performance monitoring service (**GA4 Data API + PageSpeed Insights + Slack** alerts on **Cloud Run**); self-hosted **n8n** and **Postiz** on Google Cloud secured with **Cloud Armor (OWASP CRS)**, **IAP**, and mitigation of **17 CVEs**; database backup routines with real restore verification tests.

---

## Technical Stack & Core Capabilities


| Domain                   | Technologies & Practices                                                                                                                                                     |
| :------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Multi-Agent & GenAI**  | Google ADK, LangGraph, Gemini (Pro / Flash), Vertex AI Search, Isolated RAG, Google Search Grounding, Structured Outputs, Cloud Pub/Sub Workers                              |
| **AI Governance & Cost** | LLM-free Deterministic Validation, Cost-Based Model Routing, Per-Request/Agent Token Logging, Daily Quotas, Rate Limiting, Fallback & Telemetry                              |
| **Payments & Billing**   | Embedded/Hosted Checkout, Payment Links, Pix, Boleto/Invoices, Asaas, Order Ledger, Entitlements, Idempotent Webhooks, Reconciliation, Dunning, Refunds & Chargebacks        |
| **Security & Cloud**     | PostgreSQL RLS, Column-Level Privileges, `SECURITY DEFINER`, OIDC, Cloudflare Turnstile, Google Cloud Armor (OWASP CRS), IAP, CVE Hardening, Verified Backups/Restores       |
| **Full-Stack & DevOps**  | TypeScript, Next.js, React, GraphQL, Prisma, Supabase, Firebase Hosting, Vercel, Google Cloud (GKE, Cloud Run, Pub/Sub, Cloud Scheduler), Puppeteer, Jest, Playwright, CI/CD |
| **Integrations & Ops**   | Meta Graph API (App Review), GA4 Data API, PageSpeed Insights, Slack Alerts, n8n, Postiz                                                                                     |


---

## Education & Certifications

- **Graduate Program in Applied AI Engineering** — UNIPDS *(in progress)*
- **AWS Certified Cloud Practitioner**
- **Microsoft Certified: Security, Compliance, and Identity Fundamentals (SC-900)**
- **1st Place — DevOps Challenge** (Potência Tech)
- **Cybersecurity Training** (Hackers do Bem)

---

<div align="center">

![3D Contribution Graph](./profile-3d-contrib/profile-night-rainbow.svg)

</div>