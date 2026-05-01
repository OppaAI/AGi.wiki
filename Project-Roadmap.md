# AGi — Project Roadmap
 
---
 
## Phase 1 — Chatbot with Memory
 
| Milestone | Description | Status |
|---|---|---|
| M1 | Chatbot + Working Memory (WMC) + Episodic Memory (EMC) | ✅ Complete |
| M1.5 | Memory bridges + Agentic tool validation | 🟢 In Progress |
| M1.6 | EEE — Emergency and Exception Event module (HRS) | ⬜ Planned |
| M1.X | Side Quests — Voice, Messaging, Web UI | ⬜ Planned |
| M2a | EMC maturity — forgetting + importance scoring | ⬜ Planned |
| M2b | Semantic Memory (SMC) basics — distillation + structure | ⬜ Planned |
| M2c | SMC maturity — graph structure + anchoring + decay | ⬜ Planned |
| M3 | Procedural Memory (PMC) | ⬜ Planned |
 
---
 
### M1 — Chatbot + WMC + EMC
**Goal:** Grace can remember across sessions.
 
- [x] PMT lifecycle with hybrid chunk/slot eviction (Miller's Law 7±2)
- [x] Async embedding worker via BAAI/bge-base-en-v1.5
- [x] Semantic search with RRF fusion (semantic + lexical dual-path)
- [x] SQLite WAL episodic storage — no expiry, 1TB NVMe
- [x] Conflict/versioning columns in EMC schema (prep for M2b): `conflict`, `superseded_by`, `valid_from`, `valid_until`
- [x] Importance columns in EMC schema (prep for M2a): `memory_strength`, `last_recalled_at`, `recall_count`, `novelty_score`
- [x] Register user turn before LLM stream — amnesia fix (`cnc.py`)
- [x] Double user message guard in WMC `_induced_pmt` (`wmc.py`)
- [x] Schema versioning in MSB — `schema_meta` table (`msb.py`)
- [x] Binding stream `maxlen` cap — OOM guard (`emc.py`)
- [x] Trivial PMT length filter at WMC→EMC eviction boundary (`mcc.py`)
---
 
### M1.5 — Memory Bridges + Agentic Tool Validation
**Goal:** Close the gaps M2a assumes exist. Validate agentic pipeline before M2a depends on it.
 
#### Memory Bridges
- [ ] Anchor vector PMT filtering via embeddinggemma — semantic trivial PMT discard at eviction boundary (replaces M1 length filter)
- [ ] Session-end WMC flush to EMC on shutdown — gated on content length threshold
- [ ] Basic user profile store — personal facts always injected into context (lightweight SMC precursor)
- [ ] Anti-hallucination grounding instruction in GRACE system prompt — only reference injected memories
- [ ] Recall tuning validation — verify `RECALL_DEPTH`, `RECALL_SURFACE_LIMIT`, `RELEVANCE_THRESHOLD` under real usage
- [ ] Episodic scaffold — `EpisodicScaffold` class in `emc.py` owning RECALL_RESERVE trimming and chronological sequencing before context injection
- [ ] Chunk budget enforcement — `ChunkEstimator` in `msb.py` shared across WMC, EMC, MCC; enforces `RECALL_RESERVE` and `CORTICAL_CAPACITY`
- [ ] Tokenizer-accurate chunk counting — `ChunkEstimator` loads real model tokenizer; graceful fallback to char-division if unavailable
#### Agentic Tools
- [ ] Weather current + forecast — MSC GeoMet (Environment and Climate Change Canada, no API key)
- [ ] Weather history — MSC GeoMet historical data
- [ ] Moon phase + moonrise/moonset — `ephem` local calculation (on-device, no API, no network dependency)
- [ ] Aurora forecast — NOAA SWPC Kp index (`services.swpc.noaa.gov`, free, no key)
- [ ] Verify tool results flow correctly through MCC memory pipeline
- [ ] Validate tool call latency on Jetson Orin Nano
#### Stability
- [ ] WMC unit tests — dual-guard eviction logic
- [ ] EMC unit tests — RRF recall correctness with known episodes
- [ ] Manual integration test suite — document pass criteria for M2a entry
---
 
### M1.6 — EEE — Emergency and Exception Event module
**Goal:** Structured event logging across all CNS cortices — replaces raw logger handles.

- [ ] EEE module in HRS — severity-tiered structured event records
- [ ] Persistent event log — written to disk, queryable
- [ ] Drop-in replacement for logger handle passed to CNC, MCC, WMC, EMC, MSB
- [ ] Ring buffer of recent events — feeds Web UI monitoring panel (M1.X-d)
- [ ] Emergency handling — graceful degradation and shutdown triggers on critical events 
---
 
### M1.X — Side Quests
**Goal:** Fun capabilities between memory milestones. No fixed order — pick up when ready. M1.X closes when M2a opens.
 
#### M1.X-a — TTS Robot
- [ ] Evaluate Piper vs Kokoro for on-device CPU streaming quality
- [ ] Piper CPU streaming on Jetson — proven, lightweight
- [ ] Kokoro evaluation — newer model, potentially higher quality
- [ ] Selected TTS engine integrated into Grace's response pipeline
#### M1.X-b — ASR
- [ ] FasterWhisper on-device speech to text
- [ ] Microphone input pipeline into CNC
- [ ] VAD (voice activity detection) to gate transcription
#### M1.X-c — Messaging
- [ ] Telegram integration — bot API, proven from previous projects
- [ ] Discord integration — bot API
- [ ] Gmail integration — send + receive
- [ ] Unified messaging interface into CNC neural input
#### M1.X-d — Web UI + TTS Web
- [ ] Sophisticated monitoring web UI — cognitive state, memory panels, inner monologue, controls
- [ ] Real-time memory visualization — WMC occupancy, EMC stats, active recall
- [ ] Browser TTS audio playback — streams Grace's voice to web client
- [ ] Robot controls and sensor feeds in UI
---
 
### M2a — EMC Maturity
**Goal:** Grace knows what matters and forgets what doesn't.
 
- [ ] Decision: keep async embedding per-segment or move to 11pm batch (based on M1 data)
- [ ] 3-dimension importance scoring:
    - Dimension 1 — SMC similarity (personal fact anchoring)
    - Dimension 2 — novelty score via embeddinggemma (novel = important, duplicate = expendable)
    - Dimension 3 — content signals (length, questions, named entities, significance markers)
- [ ] Ebbinghaus forgetting curve: `R = e^(−t/S)`, S set by importance score, +1 on each recall
- [ ] Duplicate/similarity clustering — cosine > 0.85 = merge candidates
- [ ] Daily reflection (11pm) — fast sweep:
    - Calculate R for all episodes
    - Cluster and merge duplicates → distil to SMC
    - Delete low importance + high decay episodes
- [ ] Weekly assessment (Sunday) — deep sweep via Cosmos:
    - Full importance scoring across all EMC
    - Resolve pending conflicts
    - Generate memory health report for OppaAI review
- [ ] Memory dumps to `~/.aurora/memory_dumps/daily/` and `weekly/`
- [ ] Evaluate anchor vector PMT filtering accuracy — upgrade to fine-tuned Qwen3 0.6B if insufficient
---
 
### M2b — SMC Basics
**Goal:** Grace builds structured knowledge from episodic experience.
 
- [ ] SMC structure decision — flat key-value vs triples vs graph
- [ ] Distillation pipeline — EMC episodes → Cosmos → SMC facts
- [ ] 11pm nightly reflection — novel vs routine day detection
- [ ] Recursive summary update: `Mi = LLM(Hi, Mi-1)`
- [ ] SMC fact update — when facts change, old fact versioned not deleted
- [ ] Conflict detection during conversation — GRACE asks to clarify
- [ ] `_pending_conflict` flag in MCC for turn-spanning conflict state
- [ ] Memory versioning — `valid_from`, `valid_until`, `superseded_by`
- [ ] SMC feeds back into WMC context injection via MCC
---
 
### M2c — SMC Maturity
**Goal:** Grace has a structured, anchored, queryable knowledge graph.
 
- [ ] SMC as knowledge graph — entities + relationships + triples
- [ ] SMC anchors EMC importance scoring (personal facts never decay)
- [ ] SMC fact decay — do facts ever expire? policy decision
- [ ] Cross-layer search — query spans WMC + EMC + SMC simultaneously
- [ ] Dynamic WMC capacity via HRS reading VCS vitals
- [ ] Fine-tuned Qwen3 0.6B memory gating classifier if embeddinggemma insufficient
---
 
### M3 — Procedural Memory (PMC)
**Goal:** Grace can learn and execute skills.
 
- [ ] YAML-based skill storage
- [ ] Skill ingestion pipeline
- [ ] Sandboxed skill execution
- [ ] PMC + SMC interaction design
---
 
## Phase 2 — Voice
 
| Milestone | Description | Status |
|---|---|---|
| M4 | TTS on robot — Piper / Kokoro CPU streaming | → M1.X-a |
| M5 | TTS in web GUI — browser audio playback | → M1.X-d |
 
### M4 — TTS on Robot
→ Promoted to M1.X-a. See Side Quests.
 
### M5 — TTS in Web GUI
→ Promoted to M1.X-d. See Side Quests.
 
---
 
## Phase 3 — Multimodal + Knowledge
 
| Milestone | Description | Status |
|---|---|---|
| M6 | Image input — camera + Cosmos vision | ⬜ Planned |
| M7 | ASR — on-device speech to text | → M1.X-b |
| M8 | Knowledge ingestion — RAG + PDF/docs | ⬜ Planned |
| M9 | Agentic web search + crawling | ⬜ Planned |
| M10 | Messaging — Telegram, Discord, Gmail | → M1.X-c |
 
### M6 — Image Input + Visuospatial Memory
- [ ] OAK-D frames → Cosmos Vision → text description → visuospatial PMT
- [ ] WMC visuospatial sketchpad slot (Cowan 4±1)
- [ ] Episodic buffer integrating phonological + visuospatial PMTs
### M7 — ASR
→ Promoted to M1.X-b. See Side Quests.
 
### M8 — Knowledge Ingestion (RAG)
- [ ] Passive RAG — PDF/doc → embeddinggemma → SMC directly
- [ ] Conflict report UI for ingested knowledge
- [ ] Ingestion conflict resolution workflow
### M9 — Agentic Web Search
- [ ] AIVA LLM as web agent
- [ ] Active RAG — search → summarise → SMC
- [ ] Multiple search combining semantic + keyword + SQL
### M10 — Messaging
→ Promoted to M1.X-c. Updated scope: Telegram, Discord, Gmail (Slack removed). See Side Quests.
 
---
 
## Phase 4 — Hardware + Autonomy
 
| Milestone | Description | Status |
|---|---|---|
| M11 | Motors + LiDAR + OAK-D integration | ⬜ Planned |
| M12 | Navigation + SLAM | ⬜ Planned |
| M13 | Agentic mission execution | ⬜ Planned |
 
### M11 — Motors + Sensors
- [ ] LiDAR → text description → visuospatial PMT
- [ ] OAK-D depth + object detection integration
- [ ] Sensor fusion into episodic buffer
### M12 — Navigation + SLAM
- [ ] Nav2 + Isaac ROS
- [ ] Spatial memory in SMC — home layout, familiar routes
### M13 — Agentic Mission Execution
- [ ] Mission planning via PMC skills
- [ ] Igniter node for ordered startup and health checks
---
 
## Phase 5 — Deep Learning
 
| Milestone | Description | Status |
|---|---|---|
| M14 | Graph-RAG — SMC as knowledge graph | ⬜ Planned |
| M15 | LoRA fine-tuning — permanent learning | ⬜ Planned |
| M16 | Test-time training — self-evolution | ⬜ Planned |
 
### M14 — Graph-RAG
- [ ] SMC as full knowledge graph — entities + relationships
- [ ] Tree-based hierarchical search (HAT) for large SMC
- [ ] Multiple search strategies combined
### M15 — LoRA Fine-tuning
- [ ] Bake frequently accessed SMC knowledge into Cosmos weights
- [ ] GRACE learns permanently, not just retrieves
### M16 — Test-Time Training
- [ ] Adapt Cosmos weights during inference from new context
- [ ] Self-evolution milestone
---
 
## Cognitive Development Phases
 
| Phase | Capability | Milestone |
|---|---|---|
| Phase 1 — Memory | "I can remember" | M1 WMC + EMC |
| Phase 2 — Salience | "I know what matters" | M2a EMC maturity |
| Phase 3 — Cognition | "I have inner state" | M2b SMC + reflection |
| Phase 4 — Consciousness | "I continuously exist" | M5+ global workspace |