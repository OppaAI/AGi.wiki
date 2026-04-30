# Milestone Roadmap
 
AuRoRA is built in phases, each adding a new cognitive capability. The project starts from first principles — chatbot with memory — and grows toward full autonomous robotics.
 
---
 
## Cognitive Development Arc
 
| Phase | Capability | Description |
|---|---|---|
| Phase 1 — Memory | *"I can remember"* | WMC + EMC — short-term and episodic memory |
| Phase 2 — Salience | *"I know what matters"* | EMC maturity + importance scoring + forgetting |
| Phase 3 — Cognition | *"I have inner state"* | SMC — semantic facts, reflection, knowledge graph |
| Phase 4 — Consciousness | *"I continuously exist"* | Global workspace, cross-layer search, persistent self |
 
---
 
## Phase 1 — Chatbot with Memory
 
| Milestone | Description | Status |
|---|---|---|
| M1 | Chatbot + Working Memory (WMC) + Episodic Memory (EMC) | 🟢 In Progress |
| M2a | EMC maturity — forgetting + importance scoring | ⬜ Planned |
| M2b | Semantic Memory (SMC) basics — distillation + structure | ⬜ Planned |
| M2c | SMC maturity — graph structure + anchoring + decay | ⬜ Planned |
| M3 | Procedural Memory (PMC) | ⬜ Planned |
 
### M1 — Chatbot + WMC + EMC
Core cognitive loop: user talks to GRACE, working memory holds the active conversation, episodic memory stores past turns for later recall.
 
- PMT lifecycle with hybrid chunk/slot eviction (Miller's Law 7±2)
- Async embedding worker via embeddinggemma on CPU
- Anchor vector relevance scoring — discard trivial PMTs before EMC binding
- Dual-path recall: semantic (cosine via sqlite-vec) + lexical (FTS5 porter-stem), fused via RRF
- SQLite WAL episodic storage — no expiry, 1TB NVMe
- EMC schema pre-wired for M2: `conflict`, `superseded_by`, `valid_from`, `valid_until`, `memory_strength`, `last_recalled_at`, `recall_count`, `novelty_score`
### M2a — EMC Maturity
GRACE learns what to remember and what to let go.
 
- 3-dimension importance scoring:
  - Dimension 1 — SMC similarity (personal fact anchoring)
  - Dimension 2 — novelty score (novel = important, duplicate = expendable)
  - Dimension 3 — content signals (length, questions, named entities, significance markers)
- Ebbinghaus forgetting curve: `R = e^(−t/S)`, S set by importance, +1 on each recall
- Duplicate clustering — cosine > 0.85 = merge candidates
- Daily reflection (11pm) — fast sweep: calculate R, cluster duplicates, delete low-importance episodes
- Weekly assessment (Sunday) — deep sweep via Cosmos: full importance scoring, conflict resolution, memory health report
- Memory dumps to `~/.aurora/memory_dumps/daily/` and `weekly/`
### M2b — Semantic Memory (SMC) Basics
GRACE moves from remembering *moments* to understanding *facts*.
 
- SMC structure decision — flat key-value vs triples vs graph
- Distillation pipeline — EMC episodes → Cosmos → SMC facts
- 11pm nightly reflection — novel vs routine day detection
- Recursive summary update: `Mi = LLM(Hi, Mi-1)`
- SMC fact versioning — old facts versioned, not deleted
- Conflict detection during conversation — GRACE asks to clarify
- `_pending_conflict` flag in MCC for turn-spanning conflict state
- SMC feeds back into WMC context injection via MCC
### M2c — SMC Maturity
Semantic memory becomes a structured knowledge graph.
 
- SMC as knowledge graph — entities + relationships + triples
- SMC anchors EMC importance scoring — personal facts never decay
- Cross-layer search — query spans WMC + EMC + SMC simultaneously
- Dynamic WMC capacity via HRS reading VCS vitals
- Fine-tuned Qwen3 0.6B memory gating classifier (if embeddinggemma insufficient)
### M3 — Procedural Memory (PMC)
GRACE learns *how to do things*, not just what she knows.
 
- YAML-based skill storage
- Skill ingestion pipeline
- Sandboxed skill execution
- PMC + SMC interaction design
---
 
## Phase 2 — Voice
 
| Milestone | Description | Status |
|---|---|---|
| M4 | TTS on robot — Piper CPU streaming | ⬜ Planned |
| M5 | TTS in web GUI — browser audio playback | ⬜ Planned |
 
---
 
## Phase 3 — Multimodal + Knowledge
 
| Milestone | Description | Status |
|---|---|---|
| M6 | Image input — camera + Cosmos vision | ⬜ Planned |
| M7 | ASR — on-device speech to text | ⬜ Planned |
| M8 | Knowledge ingestion — RAG + PDF/docs | ⬜ Planned |
| M9 | Agentic web search + crawling | ⬜ Planned |
| M10 | Messaging — Gmail, Slack, Telegram | ⬜ Planned |
 
### M6 — Image Input + Visuospatial Memory
- OAK-D frames → Cosmos Vision → text description → visuospatial PMT
- WMC visuospatial sketchpad slot (Cowan 4±1)
- Episodic buffer integrating phonological + visuospatial PMTs
### M8 — Knowledge Ingestion (RAG)
- Passive RAG — PDF/doc → embeddinggemma → SMC directly
- Conflict report UI for ingested knowledge
### M9 — Agentic Web Search
- AIVA LLM as web agent
- Active RAG — search → summarise → SMC
---
 
## Phase 4 — Hardware + Autonomy
 
| Milestone | Description | Status |
|---|---|---|
| M11 | Motors + LiDAR + OAK-D integration | ⬜ Planned |
| M12 | Navigation + SLAM | ⬜ Planned |
| M13 | Agentic mission execution | ⬜ Planned |
 
### M12 — Navigation + SLAM
- Nav2 + Isaac ROS
- Spatial memory in SMC — home layout, familiar routes
### M13 — Agentic Mission Execution
- Mission planning via PMC skills
- Igniter node for ordered startup and health checks
---
 
## Phase 5 — Deep Learning
 
| Milestone | Description | Status |
|---|---|---|
| M14 | Graph-RAG — SMC as knowledge graph | ⬜ Planned |
| M15 | LoRA fine-tuning — permanent learning | ⬜ Planned |
| M16 | Test-time training — self-evolution | ⬜ Planned |
 
### M15 — LoRA Fine-tuning
Bake frequently accessed SMC knowledge directly into Cosmos weights. GRACE learns permanently, not just retrieves.
 
### M16 — Test-Time Training
Adapt Cosmos weights during inference from new context. Self-evolution milestone.
 
---
 
## Design Principles
 
**Biological fidelity over engineering convenience.** Every architectural decision maps to a neuroscience analogue — PMTs mirror the phonological loop, theta rhythm gates encoding, RRF mirrors hippocampal convergence. The naming is intentional and consistent throughout the codebase.
 
**No expiry by default.** GRACE remembers everything on 1TB NVMe. Forgetting is a M2 feature, earned through importance scoring — not a default behaviour.
 
**MSB as shared substrate.** EMC, SMC, and PMC all run on top of MSB. Encoding models, vector math, SQLite ops, and RRF fusion are defined once and shared — not duplicated per cortex.
 
**CNC never touches memory directly.** All memory operations go through MCC. CNC calls three methods: `register_memory()`, `assemble_memory_context()`, `report_memory_stats()`.