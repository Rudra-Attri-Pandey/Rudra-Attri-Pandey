# VoidReformer

**I ship small AI products end-to-end — idea to deployed app, solo, no cloud bill.**

Eleven apps are live right now. All free to use, all open source. They run on serverless functions with no managed database behind them, which is why the entire fleet costs nothing to keep up.

[Live apps](#live-apps) · [How it's built](#how-its-built) · [Flagship](#flagship-unstuck) · [Hardware](#also-building-hardware)

## Live apps

| App | What it does | Try it |
| --- | --- | --- |
| **[SetFlow](https://github.com/Rudra-Attri-Pandey/setflow-ai)** | AI appointment setter — qualifies inbound leads and books meetings in chat | [Live](https://01aiappointmentsetter.vercel.app) |
| **[LeadFlow 360](https://github.com/Rudra-Attri-Pandey/leadflow-360-ai)** | Lead scoring and WhatsApp pipeline with a 128-dimension intent score | [Live](https://05leadflow360ai.vercel.app) |
| **[Nexis Insights](https://github.com/Rudra-Attri-Pandey/nexis-insights)** | Product feedback → sentiment, themes and price intelligence | [Live](https://02productfeedbackanalyzer.vercel.app) |
| **[TailorFit](https://github.com/Rudra-Attri-Pandey/tailorfit-ai)** | Rewrites a resume against a job post, ATS-first | [Live](https://03resumetailortool.vercel.app) |
| **[DocuForge](https://github.com/Rudra-Attri-Pandey/auto-docs-generator)** | Codebase documentation with generated Mermaid flowcharts | [Live](https://04autodocsgenerator.vercel.app) |
| **[Shorts Creator](https://github.com/Rudra-Attri-Pandey/ai-shorts-creator)** | Finds the viral moments inside long videos | [Live](https://ai-shorts-creator-three.vercel.app) |
| **[YouTube Decoder](https://github.com/Rudra-Attri-Pandey/youtube-decoder)** | Transcripts and structured insights, exportable as CSV, MD or JSON | [Live](https://youtube-decoder.vercel.app) |
| **[Post Generator](https://github.com/Rudra-Attri-Pandey/all-in-post-generator)** | One brief in, platform-native captions out | [Live](https://all-in-post-generator.vercel.app) |
| **[LogIt](https://github.com/Rudra-Attri-Pandey/logit-ai)** | Habits, sleep and workouts logged from plain language | [Live](https://logit-ai-rho.vercel.app) |
| **[SubSlash](https://github.com/Rudra-Attri-Pandey/subslash)** | Finds recurring charges in a statement and helps cancel them | [Live](https://subslash-two.vercel.app) |
| **[GuestPass QR](https://github.com/Rudra-Attri-Pandey/guestpass-qr)** | Visitor check-in with real QR passes and a JSON ledger | [Live](https://guestpass-qr.vercel.app) |

Four of these are on Product Hunt: [TailorFit](https://www.producthunt.com/products/tailorfit-ai-resume-ats-optimizer), [SetFlow](https://www.producthunt.com/products/setflow-ai), [Nexis Insights](https://www.producthunt.com/products/nexis-insights), [DocuForge](https://www.producthunt.com/products/docuforge-ai).

**Parked on purpose:** [EventRadar](https://github.com/Rudra-Attri-Pandey/eventradar) — built and deployed, not promoted. Shipping something is not the same as standing behind it.

## How it's built

- **One function per app on Vercel Hobby.** No containers, no orchestration, no idle spend.
- **No managed database.** Five apps run SQLite compiled to WebAssembly (sql.js) with the database file in /tmp; the rest keep a JSON ledger. Neither bills, and neither adds a cold-start TCP handshake.
- **NVIDIA Nemotron** for generation, streamed through the same serverless route.
- **Zero managed services.** Every dependency that would have charged monthly was replaced with something that compiles or runs in-process.

The constraint is the design: if a component can't be free and stateless, it doesn't go in.

## Flagship: Unstuck

[![tests](https://github.com/Rudra-Attri-Pandey/unstuck/actions/workflows/tests.yml/badge.svg)](https://github.com/Rudra-Attri-Pandey/unstuck)

Agents that don't quit. Unstuck handles the four ways an AI coding run dies — rate-limit blocks, memory blowups, endless loops, corrupted files — in stdlib-only Python with green CI.

![Unstuck demo: before gets stuck, after stays unstuck](https://raw.githubusercontent.com/Rudra-Attri-Pandey/unstuck/main/assets/demo.svg)

## Also building hardware

**[NeuroSign HMI](https://github.com/Rudra-Attri-Pandey/NeuroSign-HMI)** — an edge-native, multi-modal assistive communicator with smart environment control. Arduino + Flask, built for the Arduino Physical AI Challenge India 2026.

**[Thermos](https://github.com/Rudra-Attri-Pandey/Thermos)** — hyperlocal urban heat and navigation OS: agentic routing over FortyGuard heat data and NVIDIA NIM.

## Right now

- Writing up the decisions behind this fleet — starting with running SQLite in a serverless function and why I deleted a monitoring dependency that was wedging my own event loop.
- Improving Unstuck until long agent runs finish instead of stalling.

## Reach me

Open an issue on any repo, or start a [Discussion](https://github.com/Rudra-Attri-Pandey/unstuck/discussions). I reply to builders.

![Rudra's GitHub stats](https://github-readme-stats.vercel.app/api?username=Rudra-Attri-Pandey&show_icons=true&hide_border=true)
