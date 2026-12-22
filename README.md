# AXIOM: Neuro-Symbolic Knowledge Graph with Lean 4 Structural Validation & Kùzu

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/10zZ4ZPzm7wx-2nHk5f3dlc34ZLkJvTVZ?usp=sharing)
[![Live Interactive Graph](https://img.shields.io/badge/Demo-Live%20Interactive%20Graph-38bdf8?style=flat)](https://Ki-sauce.github.io/Axiom/)
[![Lean 4](https://img.shields.io/badge/Symbolic%20Gate-Lean%204%20(.olean)-22c55e?style=flat)](https://lean-lang.org/)
[![Kùzu DB](https://img.shields.io/badge/Graph%20DB-K%C3%B9zu-f97316?style=flat)](https://kuzudb.com/)

A neuro-symbolic pipeline that extracts structured technical claims from arXiv PDFs, grounds them against source text via lexical and polarity checks, performs **machine-checked validation of graph consistency and structural invariants in Lean 4**, and persists/queries the resulting knowledge graph in **Kùzu**.

The core design principle is **separation of responsibilities**: neural models propose candidate claims and concept links, deterministic gates reject obvious extraction errors, Lean 4 validates graph-level structural and signed-path invariants against a precompiled `.olean` kernel, and Kùzu handles storage and cross-paper analytics.

---

## System Architecture

```mermaid
flowchart TB
    subgraph Ingestion ["1. Ingestion & Retrieval · CPU"]
        direction TB
        A["arXiv PDFs"] --> B["PyMuPDF + NFKC Chunker<br/>Abbrev-Aware Split · Noise/Code Filter"]
        B --> C["SciBERT Prototype Ranker<br/>Top-K Candidate Chunks"]
    end

    subgraph Neural ["2. Extraction & Grounding"]
        direction TB
        C --> D["LLM Extractor<br/>Local 4-bit Qwen or OpenAI-Compat HTTPS"]
        D --> E["raw_decode JSON Parser<br/>Stemmed Grounding & Polarity Gate"]
        E -- "Ungrounded / Polarity Flip" --> R1["Rejected + Telemetry"]
    end

    subgraph Resolution ["3. Auditable Entity Resolution"]
        direction TB
        E -- "Grounded" --> F["SciBERT Cosine Sim >= 0.90<br/>Exact / Stem Jaccard / LLM Confirm"]
        F --> L[("CONCEPT_MERGE_AUDIT_LOG")]
    end

    subgraph Symbolic ["4. Machine-Checked Graph Gate · Lean 4"]
        direction TB
        F --> G["Local Connected Component<br/>Scope-Compatible Edges"]
        G --> H["Precompiled KGVerify.olean<br/>Per-Paper Optimistic Batch"]
        H -- "Batch Fail" --> I["Sequential Isolation Fallback"]
        I -- "Cycle / Conflict" --> R2["Rejected"]
    end

    subgraph Storage ["5. Persistence & Artifacts"]
        direction TB
        H -- "Pass" --> K[("Kùzu Graph DB<br/>Concept · Claim · CLAIM_LINK")]
        I -- "Pass" --> K
        K --> M["Cross-Paper Analytics<br/>JSON + Markdown + Audit Log"]
        K --> N["PyVis Interactive HTML Graph"]
    end

    classDef stage fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#0f172a
    classDef store fill:#eff6ff,stroke:#3b82f6,stroke-width:1.5px,color:#1e3a8a
    classDef reject fill:#fef2f2,stroke:#ef4444,stroke-width:1.5px,color:#991b1b
    classDef artifact fill:#f0fdf4,stroke:#22c55e,stroke-width:1.5px,color:#166534

    class A,B,C,D,E,F,G,H,I stage
    class L,K store
    class R1,R2 reject
    class M,N artifact

```

### Pipeline Stages

| Stage | Component | Implementation Details |
|---|---|---|
| **1. Ingestion** | PyMuPDF + Chunker | Extracts from Abstract onward, truncates References/Appendices, applies `NFKC` Unicode normalization, rejoins hyphenated line wraps, and splits on abbreviation-aware sentence boundaries (`MIN_CHUNK_CHARS=450`, `MAX_CHUNK_CHARS=1100`, `OVERLAP_SENTENCES=2`). |
| **2. Noise Gate** | Heuristic Filter | Drops chunks with alphabetic ratio `< 0.58`, section roadmaps (`ROADMAP_RE`), formal-logic/diagram glyphs (`DIAGRAM_SYMBOL_RE`), C++/CUDA/Lean code listings (`CODE_SYNTAX_RE`), author blocks, or header-like capitalization. |
| **3. Ranking** | CPU SciBERT | Embeds chunks on CPU with `allenai/scibert_scivocab_uncased` (preserving GPU VRAM for local LLMs) and ranks by max cosine similarity against 5 claim prototypes (`+0.04` quantitative bonus for `%`/`×`/`O(...)`, `-0.05` caption penalty). |
| **4. Extraction** | Dual-Backend LLM | Supports local 4-bit NF4 HuggingFace models (`Qwen2.5-7B`/`14B-Instruct`, with a fail-fast CUDA guard) or a zero-dependency OpenAI-compatible `urllib.request` HTTPS client (`gemini/*`, `openai/*`, `groq/*`, `deepseek/*`, `openrouter/*`, `ollama/*`) with timeouts, exponential backoff, and user-configurable fallbacks. Parses JSON via `json.JSONDecoder().raw_decode()`. |
| **5. Grounding** | Lexical + Polarity Gate | Enforces verbatim/near-verbatim quote match (`>= 0.85` word overlap), discriminative stem coverage (`>= 50%` of concept stems in chunk, `>= 1` concept in quote), and deterministic verb-polarity checks (`INC_VERB_RE` / `DEC_VERB_RE`). |
| **6. Resolution** | Auditable Canonicalization | Matches against Kùzu + in-batch concepts via 768-dim SciBERT similarity (`SIMILARITY_THRESHOLD=0.90`). Fast-paths exact normalized matches and stem Jaccard `>= 0.75`; delegates borderline pairs to LLM confirmation and logs every decision (`raw_concept`, `candidate_concept`, `cosine_similarity`, `decision`, `method`, `rationale`) to `CONCEPT_MERGE_AUDIT_LOG`. |
| **7. Validation** | Precompiled Lean 4 | Compiles `KGVerify.lean` once into `KGVerify.olean`. Stages each paper's candidate updates into a single batched `.lean` file with optimistic sequential snapshots (`by decide`), falling back to sequential isolation only on conflict. |
| **8. Persistence** | Kùzu + Hydration | Stores `Concept` and `Claim` nodes with `HAS_SOURCE`, `HAS_TARGET`, and `CLAIM_LINK` edges. Uses deterministic SHA-1 claim IDs (`make_claim_id`) for idempotent JSON snapshot hydration and incremental chunk ingestion. |

---

## Symbolic Validation Layer (Lean 4)

> **Scope Boundary:** Lean 4 performs **machine-checked validation of graph consistency and structural invariants**. It certifies that the graph contains no forbidden cycles, self-loops, direct contradictions, or signed-path conflicts under the encoded rules. It does **not** formally prove that an extracted scientific claim is empirically true or that the LLM faithfully captured the author's semantic intent.

### 1. Per-Update Subgraph Checks (`by decide`)

For each candidate edge `(src, rel, dst)` under scope `cond`, the gate extracts the deduplicated connected component of scope-compatible edges (`N` nodes) and checks five theorems against `KGVerify.olean`:

| Theorem | Invariant Checked | Formal Mechanism |
|---|---|---|
| `well_formed_<id>` | Non-empty fields & no self-loops | `isWellFormedFields src dst cond summary quote = true` (`src != dst`) |
| `no_direct_contradiction_<id>` | Symmetric 1-hop `CONTRADICTS` exclusivity | Rejects `CONTRADICTS` in either direction if a non-contradictory edge exists between `(src, dst)` (and vice versa) |
| `acyclic_<id>` | Separate DAG acyclicity | Forward closure `relClosure` rejects cycles within `TIGHTENS` and cycles within `REQUIRES` |
| `transitive_monotonicity_<id>` | Signed path consistency | Computes backward monotonic ancestors (`backMonoClosure`) and forward signed reachability (`monoClosure` via `composeSign`), rejecting transitive sign conflicts (`A +> B +> C` vs. `A -> C`) and negative feedback cycles (`A +> B -> A`) while permitting positive feedback cycles (`A +> B +> A`) |
| `graph_update_valid_<id>` | Composite graph invariant | Conjunction of `cand.src != cand.dst`, `noDirectContra`, `acyclic`, and `monoOk` *(string field non-emptiness is checked separately by `well_formed_<id>`)* |

* **Fixpoint Fuel Bound:** Signed reachability runs with `fuel = max(4, 2 * N + 1)`. Since each of the `N` nodes in the local component can hold at most two signed states `(u, true)` and `(u, false)`, `2 * N + 1` steps guarantee fixpoint convergence even when cycles feed into longer paths.

### 2. Universal Compile-Time Meta-Theorems

In addition to per-update finite `by decide` checks, `KGVerify.lean` proves 7 universal properties over **all** inputs at `.olean` compile time:

* **Sign Algebra:** `composeSign_comm`, `composeSign_assoc`, `composeSign_true_right` (signed path composition forms a commutative associative monoid with `true` as identity).
* **Contradiction Symmetry:** `hasDirectContradiction_symm_endpoints` (endpoint order never affects direct contradiction detection).
* **Composite Gate Guarantees:** `isGraphUpdateValid_rejects_self_loop`, `isGraphUpdateValid_implies_no_direct_contradiction`, and `isGraphUpdateValid_implies_acyclic`.

### 3. Formal Kernel Unit Suite (11/11 Passing in 1 Lean Invocation)

A batched 11-case unit suite validates the kernel in ~1–2s on CPU:

| # | Test Case | Expected | Invariant Tested |
|---|---|---|---|
| 1 | `valid_transitive_monotonicity` | Pass | `A +> B -> C` agrees with `A -> C` |
| 2 | `direct_monotonic_conflict` | Reject | `A +> B` conflicts with `A -> B` |
| 3 | `3hop_transitive_monotonic_conflict` | Reject | `A +> B +> C` conflicts with `A -> C` |
| 4 | `negative_feedback_cycle` | Reject | `A +> B -> A` creates opposing self-sign |
| 5 | `positive_feedback_cycle_allowed` | Pass | `A +> B +> A` preserves consistent sign |
| 6 | `tightens_3hop_cycle` | Reject | `A -> B -> C -> A` in `TIGHTENS` |
| 7 | `requires_2hop_cycle` | Reject | `A -> B -> A` in `REQUIRES` |
| 8 | `direct_contradiction_clash` | Reject | `CONTRADICTS` against existing `REQUIRES` |
| 9 | `symmetric_contradiction_clash` | Reject | Reverse-direction `CONTRADICTS` vs. `MONOTONIC_POS` |
| 10 | `agreeing_contradicts_allowed` | Pass | Reinforcing `CONTRADICTS` on same pair |
| 11 | `self_loop_rejected` | Reject | `A -> A` rejected by `isWellFormedFields` |

---

## Relation Ontology & Scope Compatibility

Extraction is restricted to a 5-relation `typing.Literal` schema validated by Pydantic:

| Relation | Edge Color | Semantics |
|---|---|---|
| `MONOTONIC_POS` | Green (`#22c55e`) | Strictly increases the numerical value of `target_concept` |
| `MONOTONIC_NEG` | Orange (`#f97316`) | Strictly decreases the numerical value of `target_concept` |
| `TIGHTENS` | Blue (`#38bdf8`) | Tightens a mathematical/asymptotic bound or formal specification |
| `REQUIRES` | Slate (`#94a3b8`) | Precondition, structural assumption, or invariant dependency |
| `CONTRADICTS` | Red (`#ef4444`) | Explicit conflict, broken assumption, or soundness violation |

**Scope-Aware Validation:** `scopes_compatible` intersects stemmed tokens from `conditions` (treating `General_Scope` as compatible with all regimes). Opposing monotonic edges under genuinely disjoint workloads are preserved and surfaced by analytics as **regime-dependent sign flips** rather than false contradictions.

---

## Graph Schema & Analytics (Kùzu)

```text
(:Concept {name, emb: FLOAT[768]})
(:Claim   {id, paper_id, paper_title, relation, conditions, summary, evidence_quote})

(:Claim)-[:HAS_SOURCE]->(:Concept)
(:Claim)-[:HAS_TARGET]->(:Concept)
(:Claim)-[:CLAIM_LINK {link_type: "TIGHTENS" | "SHARES_CONCEPT"}]->(:Claim)
```

Post-ingestion queries report:
1. **Cross-Paper Shared Concepts & Near-Misses** (`[0.80, SIMILARITY_THRESHOLD)` cosine similarity).
2. **Tightest Bound Frontiers (`TIGHTENS`)** (`out_degree > 0`, `in_degree == 0`) with full refinement chains.
3. **Multi-Hop Monotonic Chains** (cycle-safe DFS, 2–5 hops, net path sign, cross-paper and scope flags).
4. **Explicit Contradictions, Regime-Dependent Sign Flips & Entity-Resolution Audit Log**.

---

## Operational Telemetry (4-Paper Prototype Run)

> *Note: The numbers below reflect operational telemetry from a 4-paper prototype run, not a human-labeled precision/recall benchmark.*

| Paper ID | Title | Accepted Claims |
|---|---|---:|
| [2612.30879](https://arxiv.org/pdf/2612.30879.pdf) | *Machine-Checked Polynomial Formal Verification: Tighter Adder Bounds with AI-Written Lean Proofs* | 5 |
| [2607.27259](https://arxiv.org/pdf/2607.27259.pdf) | *CircuitProver: Agentic Lean 4 Theorem Proving with Reusable Circuit Proof Library* | 4 |
| [2611.36857](https://arxiv.org/pdf/2611.36857.pdf) | *Agentic Theorem Proving with Speculated IRs for Large-Scale RTL* | 4 |
| [2612.05654](https://arxiv.org/pdf/2612.05654.pdf) | *TensorLean: Formal Verification of Production GPU Kernels* | 2 |

* **Unified Graph:** `24` canonical concepts, `15` validated claims, `9` `CLAIM_LINK` edges.
* **Incremental Expansion:** Hydrated `10` seed claims from JSON (`1` batched Lean call, `3.85s`), then processed `20` new unseen chunks (`5`/paper) → `5` accepted, `15` `no_claim`, `0` grounding/schema errors, `0` Lean rejections across `3` batched Lean calls.
* **Lean 4 Latency:** Precompiling `KGVerify.olean` + per-paper batching validated a full 48-chunk pass in **2.66s total Lean time** (`0.53s`, `0.70s`, `0.93s`, `0.50s` across 4 calls).
* **Cross-Paper Hubs:** `Verification_Time` (degree `4`, 2 papers) and `Scalability` (degree `2`, 2 papers).
* **Tightest Bound Frontiers (`3`):**
  * `Constant_Carry_In` → `Polynomial_Verification_Cost` → `Verification_Time` (`CoSA with n=2k`)
  * `Kogge_Stone_and_Ladner_Fischer_networks` → `O_n4_BDD_Bound` (`O(n^3)` vs. `O(n^4)`)
  * `Formalization` → `Upper_Bounds` (`O(n^3)` vs. `O(n^4)`)

---

## Quickstart

### 1. Hosted API Mode (CPU-Only — Recommended)
Runs end-to-end on a free CPU Colab runtime or laptop in under a minute. In **Cell 2**:
```python
LLM_BACKEND = "hosted"
HOSTED_MODEL = "gemini/gemini-3.5-flash-lite"  # Any OpenAI-compatible provider: gemini/*, openai/*, groq/*, deepseek/*, openrouter/*, ollama/*
HOSTED_FALLBACK_MODELS = []                    # Optional user-supplied fallback list
```
API keys resolve automatically via explicit config → environment variable → Colab Secrets → masked `getpass` prompt.

### 2. Local 4-Bit Quantized GPU Mode
In **Cell 2**:
```python
LLM_BACKEND = "local"
MODEL_ID = "Qwen/Qwen2.5-7B-Instruct"  # or "Qwen/Qwen2.5-14B-Instruct" on >=16GB VRAM
LOAD_IN_4BIT = True
```

### 3. Zero-Cost Snapshot Hydration
Upload `neuro_symbolic_kg_export.json` and set `NEW_CHUNKS_PER_PAPER = 0` to re-validate the snapshot in Lean 4, run Kùzu analytics, and regenerate `neuro_symbolic_kg_unified.html` with zero LLM calls.

---

## Engineering Trade-offs & Known Limitations

* **Removing In-Prompt Concept Anchoring:** Supplying previously extracted concepts to the extraction prompt caused forced-reuse collapse, where the model mapped unrelated chunks onto earlier concept names. Removing concept lists from extraction and handling all linking post-extraction eliminated grounding failures on the incremental pass (`0/20`).
* **Polarity Disambiguation & Ontology Expressiveness:** Defining `MONOTONIC_POS` strictly by numerical direction (removing *"or improves"*) plus verb sanity checks fixed sign inversions on metrics like `Verification_Time`. However, the 5-relation ontology still cannot distinguish non-monotonic relationships, parameter-range thresholds, statistical insignificance, or pure correlation.
* **Non-Transitive Scope Compatibility:** Treating `General_Scope` as compatible with every regime is a conservative over-approximation—it can couple two otherwise disjoint scoped edges if a universal claim bridges them, making edge-rejection behavior sensitive to insertion order.
* **Heuristic Entity Resolution:** A `0.90` SciBERT threshold + LLM confirmation is a heuristic, not an equivalence proof; casing/granularity variants (`Scalability` vs. `verification_scalability`, `sim=0.861`) and duplicate phrasings across chunks can remain unmerged. Every merge/keep-separate decision is recorded in `CONCEPT_MERGE_AUDIT_LOG` for inspection.
* **Evaluation Gap (Next Priority):** Operational telemetry demonstrates end-to-end execution, not extraction quality. The highest-leverage next step is a human-labeled 40–50 chunk benchmark comparing this pipeline against an LLM-only baseline on extraction precision/recall, polarity accuracy, and false-merge rate.

---

## Repository Contents

* `neuro_symbolic_kg.ipynb` — 9-cell end-to-end pipeline (Lean 4 `.olean` precompilation + meta-theorems, 11-case unit suite, JSON hydration, incremental ingestion, PyVis visualization, and analytics export).
* `neuro_symbolic_kg_export.json` — Verified graph snapshot, analytics, and `concept_merge_audit_log`.
* `neuro_symbolic_kg_report.md` — Generated Markdown report from the unified run.
* `docs/index.html` — Standalone interactive PyVis graph served via GitHub Pages.
