# M1 — Chatbot + Working Memory + Episodic Memory
 
**Phase:** 1 — Chatbot with Memory  
**Tag:** `v0.1.0-alpha`  
**Status:** ✅ Complete
 
---
 
## Goal
 
Grace can remember across sessions.
 
A conversation that happened yesterday surfaces naturally today. Personal details, shared experiences, and specific facts are recalled via semantic + lexical search and injected into the active context window before LLM inference.
 
---
 
## What Was Built
 
### Working Memory Cortex (WMC)
Short-term active conversation window. Mirrors Baddeley's phonological loop.
 
**Dual-guard eviction policy:**
- Guard 1 — Global chunk limit: evict when sustained chunks + incoming chunks exceed context ceiling
- Guard 2 — Miller's Law: evict when PMT slot count reaches 7±2
**PMT lifecycle:**
```
User turn → _induced_pmt (unpaired, pending AI response)
AI response → paired into complete PMT → filled into _pmt_slot
Slot full → oldest PMT evicted → returned to MCC → forwarded to EMC
```
 
**Key design decisions:**
- Single-threaded by design — protected by `CNC._busy` flag, no locks needed
- Chunk estimation via character count (`len / UNITS_PER_CHUNK + PMT_OVERHEAD`)
- PMTs stored as JSON pairs `{user, assistant}` — unpacked at recall time
---
 
### Episodic Memory Cortex (EMC)
Long-term episodic store. "I remember that specific moment."
 
**Storage:** SQLite WAL mode — `~/.agi/cns/engram_complex.db`  
**Capacity:** No expiry — 1TB NVMe
 
**Four tables:**
| Table | Purpose |
|---|---|
| `emc_storage` | Permanent episodic memory — all encoded episodes |
| `emc_vector` | sqlite-vec KNN index — semantic search |
| `emc_lexical` | FTS5 full-text index — lexical search |
| `emc_staging` | Crash-safe buffer — unencoded PMTs survive restarts |
 
**Encoding cycle (background thread):**
- Theta-rhythm driven — wakes on PMT arrival or 2s fallback interval
- Drains `_binding_stream` in batches of up to 32 episodes
- Deprioritized via `os.nice(19)` — never starves active cognition
- Crash recovery: unencoded episodes in `emc_staging` reloaded on startup
**Retrieval — Dual-path RRF:**
```
PATH 1 — Semantic: sqlite-vec L2 KNN on unit-normalized vectors
PATH 2 — Lexical:  FTS5 porter-stemmed search on episode content
 
FUSION: RRF score = 1/(60 + rank_semantic) + 1/(60 + rank_lexical)
        Normalized to 0.0–1.0 relevancy score
        Top 5 episodes surfaced per turn
```
 
**Schema columns (prep for M2a/M2b):**
- Importance: `memory_strength`, `last_recalled_at`, `recall_count`, `novelty_score`
- Versioning: `conflict`, `superseded_by`, `valid_from`, `valid_until`
---
 
### Memory Coordination Core (MCC)
Prefrontal cortex analogue. CNC never touches WMC or EMC directly.
 
**Responsibilities:**
- Registers turns into WMC
- Forwards evicted PMTs to EMC via thread pool (non-blocking)
- Assembles full memory context for LLM inference
- Owns cortical capacity budget
**Context assembly order:**
```
[EMC recalled episodes — system block]
[WMC sustained PMTs — chronological chat turns]
[Current user message]
```
 
---
 
### Memory Storage Bank (MSB)
Shared neural substrate for all memory cortices.
 
- `EncodingEngine` — sentence-transformers wrapper with LRU prime cache
- `EngramComplex` — all SQL operations for a memory cortex
- `EngramSchema` / `EngramTrace` — blueprint-driven schema generation
- `RecallCue` — semantic vector + raw text for dual-path recall
- RRF fusion — shared across EMC, SMC (M2), PMC (M3)
---
 
### Central Neural Core (CNC)
ROS2 node. The brain of GRACE.
 
- Subscribes: `/cns/neural_input`
- Publishes: `/gce/response` (streamed JSON chunks)
- Dedicated `asyncio` loop in background thread
- `MultiThreadedExecutor` for ROS2 + async coexistence
- `_busy` flag — one turn at a time
---
 
## Bug Fixes at Finalization
 
Five issues resolved before tagging M1:
 
| Issue | File | Fix |
|---|---|---|
| Amnesia on LLM stream failure | `cnc.py` | Moved `register_memory("user")` to top of `_handle()` |
| Double user message overwrites `_induced_pmt` | `wmc.py` | Added guard for already-populated induced PMT |
| No schema versioning | `msb.py` | Added `schema_meta` table with `schema_version` |
| Binding stream unbounded | `emc.py` | Added `maxlen` cap via `BINDING_STREAM_MAX` |
| Trivial PMTs stored in EMC | `mcc.py` | Added length-based pre-filter at eviction boundary |
 
---
 
## Acceptance Test
 
**Test date:** April 29–30, 2026  
**Model:** 12B quantized model via Ollama (PC)  
**Episodes accumulated:** ~71 across two sessions
 
**Verified:**
- Personal facts recalled correctly across session restart ✅
- Facts from different days combined correctly in single response ✅
- EMC encoding cycle draining cleanly (0 binding, 0 staged) ✅
- WMC dual-guard eviction firing correctly at capacity ✅
- ROS2 pipeline end-to-end stable ✅
  
**Known limitation:**
- LLM occasionally confabulates specific values (e.g. exact codes, numbers) when the correct episode is not ranked highly enough by RRF to enter the context window. Addressed in M1.5 via user profile store and anti-hallucination grounding instruction.
---
 
## Architecture Parameters (M1)
 
| Parameter | Value | Meaning |
|---|---|---|
| `CORTICAL_CAPACITY` | 8192 chunks | Total cognitive core capacity |
| `COGNITIVE_RESERVE` | 512 chunks | System prompt + personality |
| `RECALL_RESERVE` | 1024 chunks | EMC injection budget |
| `GLOBAL_CHUNK_LIMIT` | 6656 chunks | WMC active turns budget |
| `PMT_SLOT_LIMIT` | 7 | Miller's Law slot limit |
| `PMT_SLOT_BUFFER` | 2 | Miller's Law ±2 buffer |
| `RECALL_SURFACE_LIMIT` | 5 | Max episodes per turn |
| `RECALL_DEPTH` | 10 | Candidates per recall path |
| `RELEVANCE_THRESHOLD` | 0.25 | Minimum RRF score to surface |
| `RECALL_TIMEOUT` | 2.0s | Max wait before skipping recall |
| `THETA_INTERVAL` | 2.0s | Encoding cycle fallback interval |
| `THETA_BATCH_LIMIT` | 32 | Max episodes per encoding cycle |
 
---
 
## Known Limitations / Deferred to M1.5
 
- Trivial PMT filter is length-based only — semantic anchor vector scoring deferred to M1.5
- No user profile store — personal facts depend entirely on EMC recall ranking
- No session-end WMC flush — turns not yet evicted at shutdown are lost
- No anti-hallucination grounding in system prompt
- No agentic tool calls
- No unit tests — deferred to M1.5
---
 
## Files
 
| File | Layer | Description |
|---|---|---|
| `scs/cnc.py` | CNC | ROS2 node, async loop, LLM bridge |
| `scs/mcc.py` | MCC | Memory coordinator |
| `scs/wmc.py` | WMC | Working memory cortex |
| `scs/emc.py` | EMC | Episodic memory cortex |
| `scs/msb.py` | MSB | Shared storage substrate |
| `hrs/hrp.py` | HRS | All cognitive parameters |
 