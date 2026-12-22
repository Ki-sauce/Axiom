# Neuro-Symbolic Knowledge Graph Report

- **Generated (UTC):** `2026-12-22T00:29:22Z`
- **Model:** `Qwen/Qwen2.5-7B-Instruct` | **Similarity Threshold:** `0.9`
- **Graph Size:** `24` concepts, `15` Lean 4-verified claims, `9` claim links

## 1. Corpus & Pipeline Summary

| Paper ID | Title | Verified Claims |
|---|---|---:|
| [2612.30879](https://arxiv.org/pdf/2612.30879.pdf) | Machine-Checked Polynomial Formal Verification: Tighter Adder Bounds with AI-Written Lean Proofs | 5 |
| [2607.27259](https://arxiv.org/pdf/2607.27259.pdf) | CircuitProver: Agentic Lean 4 Theorem Proving with Reusable Circuit Proof Library | 4 |
| [2611.36857](https://arxiv.org/pdf/2611.36857.pdf) | Agentic Theorem Proving with Speculated IRs for Large-Scale RTL | 4 |
| [2612.05654](https://arxiv.org/pdf/2612.05654.pdf) | TensorLean: Formal Verification of Production GPU Kernels | 2 |

**Pipeline Run Stats:** `seed_hydrated=10`, `processed_new=20`, `duplicate_triple=0`, `no_claim=15`, `ungrounded_or_invalid=0`, `lean_rejected=0`, `conflicts_or_cycles=0`, `lean_calls=3`, `ingested=5`

## 2. Cross-Paper Shared Concepts

| Concept | Papers | Claims | Degree |
|---|---|---:|---:|
| `Verification_Time` | 2607.27259, 2612.30879 | 4 | 4 |
| `Scalability` | 2611.36857, 2612.05654 | 2 | 2 |

### Near-Miss Cross-Paper Pairs (`0.80 <= sim < threshold`)

| Cosine Sim | Concept A | Concept B |
|---:|---|---|
| 0.862 | `Polynomial_Verification_Cost` (2612.30879) | `Verification_Time` (2607.27259, 2612.30879) |
| 0.861 | `Scalability` (2611.36857, 2612.05654) | `verification_scalability` (2612.05654) |
| 0.860 | `Symbolic_Simulation_Time_Cost` (2612.30879) | `Verification_Time` (2607.27259, 2612.30879) |
| 0.849 | `Verification_Time` (2607.27259, 2612.30879) | `verification_scalability` (2612.05654) |
| 0.846 | `Peak_Live_Nodes_Memory` (2612.30879) | `Proof_Time` (2611.36857) |
| 0.845 | `Reusable_Theorem_Library` (2607.27259) | `automated_invariant_inference` (2612.05654) |
| 0.842 | `Proof_Time` (2611.36857) | `Symbolic_Simulation_Time_Cost` (2612.30879) |
| 0.842 | `Module_Hierarchy_Preservation` (2611.36857) | `Reusable_Theorem_Library` (2607.27259) |
| 0.835 | `Runtime` (2611.36857) | `Scalability` (2611.36857, 2612.05654) |
| 0.833 | `O_n4_BDD_Bound` (2612.30879) | `Proof_Time` (2611.36857) |

## 3. Tightest Bound Frontiers (`TIGHTENS`)

- **Frontier:** `Constant_Carry_In` -> `Polynomial_Verification_Cost` -> `Verification_Time`
  - **Conditions:** CoSA with n=2k
  - **Summary:** Using a constant carry-in in the CoSA tightens the polynomial verification cost to a lower order compared to previous bounds.
- **Frontier:** `Formalization` -> `Upper_Bounds`
  - **Conditions:** Kogge-Stone and Ladner-Fischer networks
  - **Summary:** The formalization yields tighter upper bounds of O(n3) instead of O(n4) for Kogge-Stone and Ladner-Fischer networks.
- **Frontier:** `Kogge_Stone_and_Ladner_Fischer_networks` -> `O_n4_BDD_Bound`
  - **Conditions:** Kogge-Stone and Ladner-Fischer networks
  - **Summary:** The formalization in Lean 4 yields tighter upper bounds of O(n3) instead of O(n4) for the Kogge-Stone and Ladner-Fischer networks.

## 4. Multi-Hop Monotonic Chains

_No multi-hop monotonic chains (length >= 2) found._

## 5. Explicit Contradictions & Regime-Dependent Sign Flips

_No explicit `CONTRADICTS` claims stored._

## 6. Verified Claims Catalog

### 2612.30879 — Machine-Checked Polynomial Formal Verification: Tighter Adder Bounds with AI-Written Lean Proofs

- **`Constant_Carry_In` --[`TIGHTENS`]--> `Polynomial_Verification_Cost`** (`2612_30879_011382fe5e5f`)
  - **Conditions:** CoSA with n=2k
  - **Summary:** Using a constant carry-in in the CoSA tightens the polynomial verification cost to a lower order compared to previous bounds.
  - **Evidence:** "For the CoSA with n= 2k, every internal signal is the sum or the carry of a bit range with a constant carry-in, so Section V-A gives its size."
- **`Polynomial_Verification_Cost` --[`TIGHTENS`]--> `Verification_Time`** (`2612_30879_07d882f8de47`)
  - **Conditions:** Ripple_Carry_Adder, Conditional_Sum_Adder, Carry_Lookahead_Adder
  - **Summary:** Proving polynomial verification cost for adders tightens the upper bound on verification time.
  - **Evidence:** "we prove exact BDD sizes, functional correctness and polynomial verification cost for the Ripple Carry Adder (RCA), the Conditional Sum Adder (CoSA) and the Carry Lookahead Adder (CLA) over any prefix network, for every width"
- **`Kogge_Stone_and_Ladner_Fischer_networks` --[`TIGHTENS`]--> `O_n4_BDD_Bound`** (`2612_30879_563866675b74`)
  - **Conditions:** Kogge-Stone and Ladner-Fischer networks
  - **Summary:** The formalization in Lean 4 yields tighter upper bounds of O(n3) instead of O(n4) for the Kogge-Stone and Ladner-Fischer networks.
  - **Evidence:** "We show tighter upper bounds for several adders, e.g., O(n3) instead of O(n4) for the Kogge-Stone and Ladner- Fischer networks"
- **`Symbolic_Simulation_Time_Cost` --[`MONOTONIC_POS`]--> `Peak_Live_Nodes_Memory`** (`2612_30879_6038f2b7266b`)
  - **Conditions:** Circuit symbolic simulation using BDD ITE operations
  - **Summary:** Since each step of an ITE call creates at most one node, the memory measured by the peak number of live nodes is bounded by the time cost.
  - **Evidence:** "Since each step of an ITE call creates at most one node, the memory is bounded by the time."
- **`Formalization` --[`TIGHTENS`]--> `Upper_Bounds`** (`2612_30879_983bbf0bf8e5`)
  - **Conditions:** Kogge-Stone and Ladner-Fischer networks
  - **Summary:** The formalization yields tighter upper bounds of O(n3) instead of O(n4) for Kogge-Stone and Ladner-Fischer networks.
  - **Evidence:** "The formalization yields tighter upper bounds, O(n3) instead of O(n4) for the Kogge-Stone and Ladner-Fischer networks"

### 2607.27259 — CircuitProver: Agentic Lean 4 Theorem Proving with Reusable Circuit Proof Library

- **`CircuitProver` --[`MONOTONIC_NEG`]--> `Verification_Time`** (`2607_27259_0ca2ba63d057`)
  - **Conditions:** General_Scope
  - **Summary:** CircuitProver reduces the verification time compared to the vanilla agent.
  - **Evidence:** "Compared with the vanilla agent, it reduces the average number of proof rounds by 50.0%, verification time by 23.2%, and proof LoC by 16.3%."
- **`Combinational_Design` --[`REQUIRES`]--> `Single_Cycle_Proof`** (`2607_27259_34ecbbf048e9`)
  - **Conditions:** General_Scope
  - **Summary:** For combinational designs, the proof planning process requires focusing on proving the correctness of the underlying computation within one cycle.
  - **Evidence:** "For combinational designs, which do not involve state evolution across cycles, the agent focuses on proving the correctness of the underlying computation within one cycle."
- **`Reusable_Theorem_Library` --[`MONOTONIC_NEG`]--> `Verification_Time`** (`2607_27259_58fd7921c200`)
  - **Conditions:** four processor-level modules
  - **Summary:** Using a reusable theorem library reduces verification time for processor-level modules.
  - **Evidence:** "CircuitProver reduces aggregate verification time...relative to the vanilla agent"
- **`Accumulated_Proof_Knowledge` --[`MONOTONIC_NEG`]--> `Verification_Time`** (`2607_27259_cb3d564c8c73`)
  - **Conditions:** related verification tasks
  - **Summary:** Accumulated proof knowledge reduces verification time by 23.2% across related verification tasks.
  - **Evidence:** "Ablation studies show that accumulated proof knowledge reduces redundant proof construction across related verification tasks, reducing proof length by 16.3% and verification time by 23.2%."

### 2611.36857 — Agentic Theorem Proving with Speculated IRs for Large-Scale RTL

- **`Speculated_IRs` --[`MONOTONIC_NEG`]--> `Runtime`** (`2611_36857_19a56f5be3fc`)
  - **Conditions:** arithmetic_units
  - **Summary:** Speculated IRs reduce runtime by up to 47.6% on arithmetic units.
  - **Evidence:** "Speculated IRs cut runtime by up to 47.6% on arithmetic units and enable full proofs for fma and PicoRV32."
- **`Module_Hierarchy_Preservation` --[`MONOTONIC_NEG`]--> `Proof_Time`** (`2611_36857_2497930a47c4`)
  - **Conditions:** flattened fmul RTL
  - **Summary:** Preserving module hierarchy reduces proof time compared to flattening the RTL.
  - **Evidence:** "While it still compiles, proof time increases from 7h 58m to 13h 20m."
- **`Module_Hierarchy_Preservation` --[`REQUIRES`]--> `Definition_Reuse`** (`2611_36857_94a1aded89cb`)
  - **Conditions:** General_Scope
  - **Summary:** Preserving module hierarchy in the RTL-to-Lean compiler requires definition reuse to support sharing of definitions across module instances.
  - **Evidence:** "This allows module instances to share definitions, avoiding the code growth caused by fully expanding each instance."
- **`TheoremV` --[`MONOTONIC_POS`]--> `Scalability`** (`2611_36857_d895da0bd223`)
  - **Conditions:** fmul, fdiv, fma, and CMAC
  - **Summary:** TheoremV surpasses HEC in scalability for verifying complex arithmetic benchmarks.
  - **Evidence:** "TheoremV avoids circuit unrolling by combining algebraic abstraction and inductive reasoning in Lean 4, closing endto-end proofs for fmul, fdiv, fma, and CMAC in 6h 48m to 29h 39m across all inputs."

### 2612.05654 — TensorLean: Formal Verification of Production GPU Kernels

- **`automated_invariant_inference` --[`MONOTONIC_POS`]--> `verification_scalability`** (`2612_05654_7f686651c3f7`)
  - **Conditions:** production kernels with symbolic bounds and data-dependent loops
  - **Summary:** Automated invariant inference and user-provided assertion hints scale verification of production kernels.
  - **Evidence:** "To scale this sound reasoning to production kernels, TEN- SORLEAN supports automated invariant inference and userprovided assertion hints."
- **`TENSORLEAN_Auto_Invariant_Inference` --[`MONOTONIC_POS`]--> `Scalability`** (`2612_05654_83c12de2cdf0`)
  - **Conditions:** FlashAttention-2, -3, and -4, DeepSeek DeepGEMM, and LinkedIn Liger Kernel
  - **Summary:** Automatically inferring tile-loop invariants and decomposing proof goals via user-provided assertion hints improves scalability for verifying GPU kernels.
  - **Evidence:** "For scalability, TENSORLEAN further automatically infers tile-loop invariants and decomposes proof goals via user-provided assertion hints."
