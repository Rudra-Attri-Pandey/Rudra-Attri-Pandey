# Rudra Attri Pandey | VoidReformer

**I build practical AI products that turn repetitive work into simpler workflows.**

Independent builder exploring AI applications, lightweight infrastructure and reliable agents. From idea to deployed prototype, I focus on useful software, transparent limitations and accessible tools.

[![Try the apps](https://img.shields.io/badge/Try_the_apps-2563EB?style=for-the-badge&logo=vercel)](#live-apps)
[![Explore and star repos](https://img.shields.io/badge/Explore_%26_star_repos-181717?style=for-the-badge&logo=github)](https://github.com/Rudra-Attri-Pandey?tab=repositories)
[![Contact](https://img.shields.io/badge/Contact-0891B2?style=for-the-badge&logo=github)](https://github.com/Rudra-Attri-Pandey/unstuck/discussions)

**11 deployed app blueprints · 8 use cases · 1 flagship agent reliability project**

## Flagship: Unstuck

**Agents that don't quit on you.**

[Unstuck](https://github.com/Rudra-Attri-Pandey/unstuck) is a lightweight, standard-library Python project exploring four common agent failures: rate limits, growing context, repetitive loops and broken file edits. It provides retry handling, memory condensation, loop detection and file recovery.

[![Tests](https://github.com/Rudra-Attri-Pandey/unstuck/actions/workflows/tests.yml/badge.svg)](https://github.com/Rudra-Attri-Pandey/unstuck/actions/workflows/tests.yml)
[![GitHub stars](https://img.shields.io/github/stars/Rudra-Attri-Pandey/unstuck?style=social)](https://github.com/Rudra-Attri-Pandey/unstuck)

![Unstuck demo](https://raw.githubusercontent.com/Rudra-Attri-Pandey/unstuck/main/assets/demo.svg)

[Explore Unstuck](https://github.com/Rudra-Attri-Pandey/unstuck) · [Share feedback](https://github.com/Rudra-Attri-Pandey/unstuck/issues)

## Live apps

Explore the demos, inspect the implementation and star the projects you find useful.

### Sales & CRM

| Application | What it does | Try it |
| --- | --- | --- |
| **[SetFlow AI](https://github.com/Rudra-Attri-Pandey/setflow-ai)** | Qualify inbound leads and book meetings through chat. | [Live app](https://01aiappointmentsetter.vercel.app) |
| **[LeadFlow 360 AI](https://github.com/Rudra-Attri-Pandey/leadflow-360-ai)** | Score leads and manage WhatsApp sales pipelines. | [Live app](https://05leadflow360ai.vercel.app) |
| **[Nexis Insights](https://github.com/Rudra-Attri-Pandey/nexis-insights)** | Turn customer feedback into sentiment, themes and price intelligence. | [Live app](https://02productfeedbackanalyzer.vercel.app) |

### Career

| Application | What it does | Try it |
| --- | --- | --- |
| **[TailorFit AI](https://github.com/Rudra-Attri-Pandey/tailorfit-ai)** | Tailor resumes to job descriptions and generate cover letters. | [Live app](https://03resumetailortool.vercel.app) |

### Documents & developer productivity

| Application | What it does | Try it |
| --- | --- | --- |
| **[DocuForge AI](https://github.com/Rudra-Attri-Pandey/auto-docs-generator)** | Generate code documentation, tests and Mermaid diagrams. | [Live app](https://04autodocsgenerator.vercel.app) |

### Video & audio

| Application | What it does | Try it |
| --- | --- | --- |
| **[Shorts Creator](https://github.com/Rudra-Attri-Pandey/ai-shorts-creator)** | Find promising clip moments and export captions. | [Live app](https://ai-shorts-creator-three.vercel.app) |
| **[YouTube Decoder](https://github.com/Rudra-Attri-Pandey/youtube-decoder)** | Extract transcripts and structured insights. | [Live app](https://youtube-decoder.vercel.app) |

### Health & wellness

| Application | What it does | Try it |
| --- | --- | --- |
| **[LogIt AI](https://github.com/Rudra-Attri-Pandey/logit-ai)** | Log habits, sleep and mood through natural language. | [Live app](https://logit-ai-rho.vercel.app) |

### Finance

| Application | What it does | Try it |
| --- | --- | --- |
| **[SubSlash](https://github.com/Rudra-Attri-Pandey/subslash)** | Identify recurring subscriptions and find cancellation guides. | [Live app](https://subslash-two.vercel.app) |

### Operations

| Application | What it does | Try it |
| --- | --- | --- |
| **[GuestPass QR](https://github.com/Rudra-Attri-Pandey/guestpass-qr)** | Create QR visitor passes and manage check-ins. | [Live app](https://guestpass-qr.vercel.app) |

### Social media

| Application | What it does | Try it |
| --- | --- | --- |
| **[Post Generator](https://github.com/Rudra-Attri-Pandey/all-in-post-generator)** | Turn one brief into platform-specific social captions. | [Live app](https://all-in-post-generator.vercel.app) |

These are experimental application blueprints. AI availability and persistence depend on deployment configuration. Use sample data rather than sensitive personal, financial or health information.

**Product Hunt:** [TailorFit](https://www.producthunt.com/products/tailorfit-ai-resume-ats-optimizer) · [SetFlow](https://www.producthunt.com/products/setflow-ai) · [Nexis Insights](https://www.producthunt.com/products/nexis-insights) · [DocuForge](https://www.producthunt.com/products/docuforge-ai).

**Parked on purpose:** [EventRadar](https://github.com/Rudra-Attri-Pandey/eventradar) — an experiment not currently promoted.

## How it's built

**11 apps. One independent builder. A zero-cost infrastructure target.** The fleet is deployed on Vercel Hobby, with Express.js handling APIs and application logic inside serverless functions. No dedicated servers to maintain, no Redis cluster to provision, and no always-on database required for the baseline architecture.

The key architectural choice is **SQLite compiled to WebAssembly through sql.js**. Where used, SQL runs directly inside the application process rather than over a network connection to a managed database. Other apps use lightweight JSON storage. Temporary serverless storage is ephemeral by design; workloads that require durable records need a separate persistence strategy.

For intelligence, selected apps use **NVIDIA Nemotron 3 Ultra 550B**, while others support alternative providers or keyless fallback modes. The aim is to keep AI integration modular, avoid unnecessary infrastructure, and make each application useful without pretending every feature needs a large language model.

**The constraint is the architecture: if it can't be free and stateless, it doesn't go into the default stack.** Every dependency has to earn its place. Free-tier limits and optional external persistence are explicit trade-offs, not hidden costs. Build lean, deploy simply, and add complexity only when the problem genuinely demands it.

## Right now

- Hardening **Unstuck** through failure recovery, evaluation and more dependable agent workflows.
- Documenting the architectural decisions behind the application fleet, including SQLite WASM on serverless.
- Improving reproducibility, tests and contributor documentation.

## Beyond software

- **[NeuroSign HMI](https://github.com/Rudra-Attri-Pandey/NeuroSign-HMI)** — edge-native multimodal assistive communication and environment control, using Arduino and Flask.
- **[Thermos](https://github.com/Rudra-Attri-Pandey/Thermos)** — hyperlocal urban heat intelligence and navigation, exploring FortyGuard data and NVIDIA NIM.

## Let's build better tools

Found a useful project? **Star its repository**, try the demo or open an issue with feedback. Well-scoped contributions and technical discussions are welcome.

[![Star repositories](https://img.shields.io/badge/Star_repositories-181717?style=for-the-badge&logo=github)](https://github.com/Rudra-Attri-Pandey?tab=repositories)
[![Try live apps](https://img.shields.io/badge/Try_live_apps-2563EB?style=for-the-badge&logo=vercel)](#live-apps)
[![Get in touch](https://img.shields.io/badge/Get_in_touch-0891B2?style=for-the-badge&logo=github)](https://github.com/Rudra-Attri-Pandey/unstuck/discussions)

---

**VOID REFORMER** — Explore. Engineer. Evolve.
