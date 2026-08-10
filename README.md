# Tommy Ong

Software engineer in Chicago. I design, ship, and operate production software end to end, with a focus on applied AI: LLM pipelines with real guardrails, RAG with measurable evaluation, and agents that hold up outside a demo.

By day I work at Oracle Health on production clinical systems (SQL at scale, HIPAA environments, multi-facility integrations). Outside of that I run [Tomtoro](https://github.com/thetomtoro), my own software studio, where I shipped five AI products in the first half of 2026:

- **[RedProwler](https://github.com/thetomtoro/RedProwler)** ([live](https://redprowler.com)) - Reddit lead discovery. Two-phase scoring: a keyword pre-filter controls API cost, then Claude scores semantic relevance behind strict JSON validation, clamping, retries, and a deterministic fallback.
- **[AdPulse](https://github.com/thetomtoro/AdPulse)** ([dashboard](https://dashboard-eosin-iota-70.vercel.app) / [API docs](https://adpulse-production-3916.up.railway.app/docs)) - Real-time ad bidding API serving bids under 50ms at p99, with a declarative AI agent for campaign management and 85 passing tests.
- **[DeskPilot](https://github.com/thetomtoro/DeskPilot)** - AI helpdesk agent: intent classification, ChromaDB retrieval with LLM reranking, confidence-gated escalation, and a 30-case golden-dataset eval framework with calibration and hallucination metrics.
- **[WaveClip](https://github.com/thetomtoro/WaveClip)** ([live](https://waveclip-nine.vercel.app)) - Song to short-form video: Whisper.cpp word-level transcription, Remotion rendering, BullMQ job queue.
- **[claude-mobile-agent](https://github.com/thetomtoro/claude-mobile-agent)** - Claude Code from your phone over Tailscale, as an installable PWA with push notifications.

Two pieces of that work are extracted as standalone open source:

- **[reddit-leads-mcp](https://github.com/thetomtoro/reddit-leads-mcp)** - MCP server exposing the RedProwler search-and-score pipeline to Claude and other MCP clients.
- **[llm-evalgate](https://github.com/thetomtoro/llm-evalgate)** - golden-dataset evals and CI quality gates for LLM pipelines: correctness, retrieval precision/recall, confidence calibration, hallucination rate.

Some writing on how these systems are built:

- [Cutting LLM costs roughly in half with a lexical pre-filter](writing/two-phase-llm-scoring.md)
- [Designing LLM pipelines that fail gracefully](writing/llm-pipelines-that-fail-gracefully.md)
- [Holding sub-50ms p99 in a Node bidding API](writing/sub-50ms-bidding-api.md)

Longer-running work: I have operated the Bucketry Minecraft network since 2020 (90+ plugins, MySQL, monitoring, a live community that notices downtime), sell commercial Java plugins, and have shipped 18+ iOS apps to the App Store.

TypeScript, Python, Java, Swift. Reach me at thetomtoro@gmail.com or [LinkedIn](https://www.linkedin.com/in/ongthomas).
