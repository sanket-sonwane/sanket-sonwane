[![Sanket Sonwane — AI Engineer](assets/hero.svg)](https://sanket--sonwane.vercel.app)

Final-year Computer Engineering at SPPU, Pune. Three internships across applied AI research, industrial automation and 5G network security. Most of what I build sits where a probabilistic model meets state it isn't allowed to corrupt — which is why the work below is careful about who decides.

## Selected work

### 01 · Agentic Commerce Gateway
`Python` `FastAPI` `Razorpay` `Ed25519` `SQLite`
**[Live demo](https://agentic-commerce-gatewayy.vercel.app) · [Code](https://github.com/sanket-sonwane/agentic-commerce-gateway)**

A commerce layer that makes a normal merchant transactable by unknown AI buyers. Server-authoritative pricing, Ed25519-signed user intent, idempotent order finalization and a SHA-256 hash-chained audit trail. The model reasons about the purchase; it never touches the money. Runs a real Razorpay test-mode transaction end to end.

### 02 · Learning to Defer — Context-Aware CPU Scheduling
`Python` `eBPF` `libbpf` `Linux` `Parquet`
**[Code](https://github.com/sanket-sonwane/Learning-to-Defer-Module-1)**

The measurement layer for a scheduler that decides when *not* to run a process. Captures scheduler events through libbpf CO-RE and a ring buffer, collects `/proc` counters and PSI pressure series, and synchronizes them into 500 ms observation windows behind a PASS / QUARANTINE / FAIL QA gate. The model and the RUN/DEFER decision are deliberately a later module.

### 03 · Sara — Real-Time Voice Agent
`FastAPI` `WebRTC` `Sarvam ASR/TTS` `asyncio`
**[Code](https://github.com/sanket-sonwane/Sara-Portfolio-Voice-Agent)**

A browser voice agent that answers questions about my work and can be interrupted mid-sentence. Cascaded pipeline — WebRTC audio → VAD/endpointing → streaming ASR → fact lookup + LLM + tools → streaming TTS — with generation-scoped cancellation that kills stale tokens, tool results and audio the moment a new utterance arrives. The latency budget is written down in `docs/pipeline.md`.

### 04 · VisionMitra — Assistive Navigation
`React Native` `FastAPI` `YOLOv8` `MongoDB` `OSM/GTFS`
**[Code](https://github.com/sanket-sonwane/VisionMitra)**

An accessibility-first mobility assistant for visually impaired users. Real-time obstacle awareness from YOLOv8 with temporal smoothing and risk levels, voice and haptic guidance, segmented journey planning (walk → transit → walk) over OpenStreetMap and public-transport stops, and an SOS flow that attaches location to emergency messages.

## Also shipped

| Project | What it does | Stack | |
| --- | --- | --- | --- |
| **ClassNode** | Real-time quiz and classroom platform, 100+ weekly users | React · TypeScript · Supabase | [Live](https://class-node-quiz.vercel.app) · [Code](https://github.com/sanket-sonwane/ClassNode-Quiz) |
| **QAForge** | Multi-agent code audit console: API mapping, adversarial probes, narrative reports | LangGraph · FastAPI · Next.js 15 | [Code](https://github.com/sanket-sonwane/QA-Agent-) |
| **LexiGraph** | Legal-document review that cites or abstains, with evidence tiers | pgvector · FastAPI · Docker | [Code](https://github.com/sanket-sonwane/LexiGraph) |
| **Madhavbaug v2** | Clinic management with WhatsApp engagement and rule-based clinical alerts | FastAPI · Celery · PostgreSQL | [Code](https://github.com/sanket-sonwane/madhavbaug-v2) |
| **NemotronGuard** | Real-time SDN attack detection with Nemotron incident explanations | Ryu · Mininet · Nemotron | [Code](https://github.com/sanket-sonwane/NVIDIA-Nemotron-3-Contest) |
| **SŌL Café** | Scroll-driven café site where the light advances through one day | Next.js · TypeScript | [Live](https://sol-cafe-phi.vercel.app) · [Code](https://github.com/sanket-sonwane/SOL-cafe) |

## Experience & research

- **EPIC Technology Research** — *Agentic AI Engineer Intern* (May – Jul 2026). Built the Municipal Asset Intelligence Copilot: intent-aware query routing, hybrid RAG over PostgreSQL/pgvector, and on-prem LLM orchestration across millions of asset records.
- **ARAI — Automotive Research Association of India** — *Python Developer Intern* (Dec 2025 – Feb 2026). Automated the ZEISS INSPECT photogrammetry workflow — marker association, validation and quality checks. **10 hours → 10 seconds** per run, a 99.94% reduction.
- **COEP Tech** — *Research Intern, Network Security & 5G* (May – Jul 2025). SDN rogue-node detection for 5G MEC in Mininet/Ryu: **98% accuracy, <3% CPU, <50 ms delay**. Paper under review at **AEUE (Q2)**.
- **NVIDIA Nemotron Workshop** — presented the AI-powered network-security work to NVIDIA engineers and industry teams.

## Stack

- **Languages** — Python · TypeScript · JavaScript · Java · C++ · SQL
- **AI / LLM** — LangGraph · LlamaIndex · RAG · hybrid retrieval · pgvector · Hugging Face · LoRA/QLoRA · YOLOv8
- **Backend** — FastAPI · Node.js · PostgreSQL · MongoDB · Redis · Supabase
- **Systems & infra** — Linux · eBPF/libbpf · Docker · Kubernetes · AWS · CI/CD

## Now

- Reading Linux kernel source and writing eBPF beyond the observation layer.
- Taking the Learning-to-Defer measurement layer toward a real RUN/DEFER decision.
- Going deeper on retrieval quality and evaluation — measuring RAG, not just shipping it.

## Connect

- **GitHub** — [@sanket-sonwane](https://github.com/sanket-sonwane)
- **LinkedIn** — [in/sanket--sonwane](https://www.linkedin.com/in/sanket--sonwane)
- **Email** — [sanketsonwane512@gmail.com](mailto:sanketsonwane512@gmail.com)
- **Portfolio** — [sanket--sonwane.vercel.app](https://sanket--sonwane.vercel.app)
