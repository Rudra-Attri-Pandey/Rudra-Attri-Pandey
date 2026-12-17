# Rudra Attri Pandey

I build under **Void Reformer**, focusing on reliable AI agents and small web apps that automate practical workflows.

[View my portfolio](https://void-reformer-portfolio.vercel.app/) · [Explore all 11 apps](https://void-reformer-portfolio.vercel.app/apps)

## Flagship · Unstuck

[Unstuck](https://github.com/Rudra-Attri-Pandey/unstuck) is a standard-library Python toolkit for keeping agent runs predictable. It distinguishes stalled loops from productive repetition, enforces run budgets, pauses retries when a write may already have succeeded, and verifies completion before reporting success. It also keeps required task context through compaction and checks for intervening file edits before rollback.

[![Unstuck CI](https://github.com/Rudra-Attri-Pandey/unstuck/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Rudra-Attri-Pandey/unstuck/actions/workflows/tests.yml?query=branch%3Amain)

[Run the offline demo](https://github.com/Rudra-Attri-Pandey/unstuck#2-min-quick-start) · [Read the API](https://github.com/Rudra-Attri-Pandey/unstuck/blob/main/docs/API.md) · [Inspect the tests](https://github.com/Rudra-Attri-Pandey/unstuck/tree/main/tests) · [Report a reproducible failure](https://github.com/Rudra-Attri-Pandey/unstuck/issues/new)

## Selected applications

| Project | What it does | Try and verify |
| --- | --- | --- |
| [DocuForge AI](https://github.com/Rudra-Attri-Pandey/auto-docs-generator) | Generate code documentation, tests and Mermaid diagrams. | [Demo](https://04autodocsgenerator.vercel.app) · [CI](https://github.com/Rudra-Attri-Pandey/auto-docs-generator/actions/workflows/ci.yml?query=branch%3Amain) |
| [LeadFlow 360 AI](https://github.com/Rudra-Attri-Pandey/leadflow-360-ai) | Score leads and manage WhatsApp sales pipelines. | [Demo](https://05leadflow360ai.vercel.app) · [CI](https://github.com/Rudra-Attri-Pandey/leadflow-360-ai/actions/workflows/ci.yml?query=branch%3Amain) |
| [Nexis Insights](https://github.com/Rudra-Attri-Pandey/nexis-insights) | Turn customer feedback into sentiment, themes and price intelligence. | [Demo](https://02productfeedbackanalyzer.vercel.app) · [CI](https://github.com/Rudra-Attri-Pandey/nexis-insights/actions/workflows/ci.yml?query=branch%3Amain) |
| [SetFlow AI](https://github.com/Rudra-Attri-Pandey/setflow-ai) | Qualify inbound leads and book meetings through chat. | [Demo](https://01aiappointmentsetter.vercel.app) · [CI](https://github.com/Rudra-Attri-Pandey/setflow-ai/actions/workflows/ci.yml?query=branch%3Amain) |
| [TailorFit AI](https://github.com/Rudra-Attri-Pandey/tailorfit-ai) | Tailor resumes to job descriptions and generate cover letters. | [Demo](https://03resumetailortool.vercel.app) · [CI](https://github.com/Rudra-Attri-Pandey/tailorfit-ai/actions/workflows/ci.yml?query=branch%3Amain) |

<details>
<summary>More application demos</summary>

| Project | What it does | Try it |
| --- | --- | --- |
| [Shorts Creator](https://github.com/Rudra-Attri-Pandey/ai-shorts-creator) | Find promising clip moments and export captions. | [Demo](https://ai-shorts-creator-three.vercel.app) |
| [YouTube Decoder](https://github.com/Rudra-Attri-Pandey/youtube-decoder) | Extract transcripts and structured insights. | [Demo](https://youtube-decoder.vercel.app) |
| [LogIt AI](https://github.com/Rudra-Attri-Pandey/logit-ai) | Log habits, sleep and mood through natural language. | [Demo](https://logit-ai-rho.vercel.app) |
| [SubSlash](https://github.com/Rudra-Attri-Pandey/subslash) | Identify recurring subscriptions and find cancellation guides. | [Demo](https://subslash-two.vercel.app) |
| [GuestPass QR](https://github.com/Rudra-Attri-Pandey/guestpass-qr) | Create QR visitor passes and manage check-ins. | [Demo](https://guestpass-qr.vercel.app) |
| [Post Generator](https://github.com/Rudra-Attri-Pandey/all-in-post-generator) | Turn one brief into platform-specific social captions. | [Demo](https://all-in-post-generator.vercel.app) |

</details>

These deployments are prototypes. Use sample data in the public demos. AI features and storage depend on each deployment's configuration.

**Product Hunt:** [TailorFit](https://www.producthunt.com/products/tailorfit-ai-resume-ats-optimizer) · [SetFlow](https://www.producthunt.com/products/setflow-ai) · [Nexis Insights](https://www.producthunt.com/products/nexis-insights) · [DocuForge](https://www.producthunt.com/products/docuforge-ai).

## Engineering decisions

- **Keep agent recovery inspectable.** Unstuck uses explicit retry decisions and caller-defined checks. Its tests cover cancellation, loop detection, and rollback conflicts. [Read the API](https://github.com/Rudra-Attri-Pandey/unstuck/blob/main/docs/API.md)
- **Build for free-tier deployment.** The app portfolio uses Express on Vercel. Some apps run SQLite in-process through sql.js. Durable records need persistent storage beyond the function's temporary filesystem. [See DocuForge's implementation](https://github.com/Rudra-Attri-Pandey/auto-docs-generator)
- **Make work reproducible.** Start with the repository README, check the CI run, and use a small input to reproduce the behavior. [Browse repositories](https://github.com/Rudra-Attri-Pandey?tab=repositories)

## Hardware and applied experiments

- [NeuroSign HMI](https://github.com/Rudra-Attri-Pandey/NeuroSign-HMI) — explores assistive communication and environment control with Arduino and Flask.
- [Thermos](https://github.com/Rudra-Attri-Pandey/Thermos) — explores hyperlocal urban heat data and navigation.
- [EventRadar](https://github.com/Rudra-Attri-Pandey/eventradar) — paused experiment in nearby event discovery.

Working on agent reliability? Bring a failing example or a reproducible test to [Unstuck Issues](https://github.com/Rudra-Attri-Pandey/unstuck/issues).
