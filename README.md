# Mneme — A Local‑First, Agentic AI Content Factory (Architecture Only)

> Public architecture, patterns, and results for Mneme. No source code in this repository.

Mneme is a production system that plans → implements → validates → fixes across creators:ß
E‑book, Audiobook, Images, Music, and Code. It runs primarily on local models and uses a
stable tool bridge (MCP) to turn “thinking” into “doing.”

- Local‑first for privacy, resilience, and predictable cost
- Specialized personas with LoRA lineages and rollbacks
- MCP tool bridge: filesystem, fetch, browser/puppeteer, pandoc, ComfyUI
- Unified scheduler, filesystem discipline, and recovery‑first operations

## Architecture at a Glance

![Architecture Diagram](docs/images/architecture-spine.svg)

Core spine:
- Router (roles): local_llm, research_llm, ponder_llm, image_llm
- Personas (LoRA): Casey (coder), Priya (architect), Zed (validator), Izzy (artist)
- MCP tools: consistent actions across modules
- Creator modules: E‑book, Audiobook, Image, Music, Code
- Ops: unified scheduler · WebSockets · checkpointed recovery

## System Patterns (Part 7)

- MCP as stable handshake between reasoning and action
- Unified scheduler with progress/health
- Filesystem discipline for traceable artifacts
- Recovery‑first: checkpoints, bounded retries, safe resume

Read the mini write-up: [spec/system-patterns.md](spec/system-patterns.md)

## Agentic Coding Loop (Part 6)

Plan → Implement → Validate → Fix. Small, verifiable steps:
- Atomic DevPlans with acceptance criteria
- Compact context DSL (token‑efficient)
- Validation gates (syntax/imports/tests), capped auto‑debug

Overview: [spec/agentic-coding-overview.md](spec/agentic-coding-overview.md)

## Results

- Reproducible runs via seeds + pinned versions
- Higher pass rates with acceptance criteria + compact context
- Operational hygiene (observability, checkpoints, recovery)

## Read the Series + Field Guide

- Part 1 — Architecture & Why Local: https://www.wellerdavis.com/blog/mneme/mneme-part-1-architecture-local-first
- Part 2 — Lessons → E-books: https://www.wellerdavis.com/blog/mneme/mneme-part-2-lessons-to-ebooks
- Part 3 — Audiobooks & Weller Davis: https://www.wellerdavis.com/blog/mneme/mneme-part-3-weller-davis-audiobooks
- Part 4 — Images at Scale (Fooocus → ComfyUI): https://www.wellerdavis.com/blog/mneme/mneme-part-4-comfyui-migration
- Part 5 — Music Creator (YuE): https://www.wellerdavis.com/blog/mneme/mneme-part-5-music-creator-yue
- Part 6 — Agentic Coding: https://www.wellerdavis.com/blog/mneme/mneme-part-6-code-creator-loop
- Part 7 — System Patterns: https://www.wellerdavis.com/blog/mneme/mneme-part-7-system-patterns
- Part 8 — The Bigger Vision: https://www.wellerdavis.com/blog/mneme/mneme-part-8-bigger-vision
- Architecture Field Guide (PDF): https://www.wellerdavis.com/blog/assets/pdf/Mneme%20Architecture%20Field%20Guide.pdf

## Discussions

Questions or evaluation context? Use **Discussions**.
Note: This repo contains no source code and does not accept code contributions.

## License

Documentation and media © Dave Wheeler. All Rights Reserved.
See [legal/NOTICE.md](legal/NOTICE.md) for usage terms.

> No source code is published in this repository. No license to use Mneme software is granted here.
