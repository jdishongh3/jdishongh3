<p align="center">
  <img src="assets/trajectorygate-emblem.svg" width="84" height="84" alt="TrajectoryGate Lab monochrome shield emblem"/>
</p>

# Jacob Dishongh
**Principal / Staff AI Runtime Security & Verification Architect**  
*Deterministic Agent Containment • Kernel & IPC Sandboxing • Cryptographic Auditability • Adversarial Forensics*

[![TrajectoryGate Lab](https://img.shields.io/badge/TrajectoryGate_Lab-Open_Architecture-0f172a.svg)](https://jdishongh3.github.io/trajectory-gap/)
[![Live Security Lab](https://img.shields.io/badge/Web_Crypto-Security_Lab-38bdf8.svg)](https://jdishongh3.github.io/trajectory-gap/lab.html)
[![Architecture Dossier](https://img.shields.io/badge/Technical-Architecture_Dossier-0ea5e9.svg)](https://jdishongh3.github.io/trajectory-gap/deck.html)
[![Public Portfolio](https://img.shields.io/badge/Public_Repos-34_Open_Source-10b981.svg)](https://github.com/jdishongh3?tab=repositories)
[![Monograph ISBN](https://img.shields.io/badge/Book_ISBN-979--8--1541--3749--9-f59e0b.svg)](https://github.com/jdishongh3/trajectory-gap)

---

### Architectural Focus
I design and harden production control planes for tool-using AI systems where prompt-level guardrails are insufficient—enforcing privilege separation, provenance-typed context compaction, adversarial boundary falsification, formal verification, and tamper-evident WORM audit trails across the OS, IPC, cryptographic, and cloud-governance boundaries.

My background bridges **a decade of regulated adversarial investigations, systemic fraud attribution, and executive crisis playbook design** with **frontier AI security engineering**:
- **Independent Vulnerability Research:** Submitted triaged AI security vulnerability and alignment-boundary findings (including external security reports to Google).
- **Published Technical Doctrine:** Author of *The Trajectory Gap* (ISBN `979-8-1541-3749-9`), a practitioner guide for IT leadership and red teams on multi-turn trajectory drift, provenance laundering, and deterministic execution gates.
- **Pragmatic Risk Underwriting:** Built around paved roads and blast-radius pricing—matching sub-millisecond in-process telemetry to low-risk copilots while reserving 3-plane UDS, OCI `seccomp-bpf` / Landlock sandboxing, and WORM cryptographic ledgers for high-consequence mutating agents.

---

### Featured Reference Architectures ([TrajectoryGate Lab](https://jdishongh3.github.io/trajectory-gap/))

1. **[`compaction-guard` — 3-Plane UDS Agent Security Runtime](https://github.com/jdishongh3/compaction-guard)** *(Apache-2.0 • `v1.0.1` • `ruff` + `mypy --strict` + Hypothesis)*  
   Privilege-separated async runtime isolating HMAC/policy custody (`compaction-sidecar` on `policy.sock`), single-use `DispatchLease`-gated execution (`compaction-executor` on `control.sock`), and keyless streaming workers (`agent-worker`) under OCI `seccomp-bpf` (`ENOSYS` on `clone3`/`io_uring_*`), `O(1)` `IncrementalTaintCache`, `fsync` hash-chained ledgers with torn-tail `ftruncate` crash recovery, `k-of-n` SoD quorum tokens, AWS KMS + S3 Object-Lock `COMPLIANCE` WORM Terraform templates, **16/16** differential red-team vectors, and 50-cycle P99 latency budgets (`benchmarks/perf_budgets.json`).
2. **[`verievolve` — Deterministic Evolutionary Verification Sieve](https://github.com/jdishongh3/verievolve)** *(Apache-2.0 • `v1.1.0` • `ruff` + `mypy` + Ubuntu/Windows CI)*  
   Treats generative models as untrusted proposal engines gated behind AST static safety rules (`VE000`–`VE014`), rootless container / isolated `python -I` subprocess sandboxes, baseline-as-oracle differential verification, interleaved `AB / BA` paired statistical & PEP 669 bytecode evaluators, 3D MAP-Elites diversity search, **18/18** adversarial red-team checks (`RT01`–`RT18`), and SLSA v1.0 / SARIF v2.1.0 provenance.
3. **[`trajectory-gap` — *The Trajectory Gap* Reference Engine, Forensic Briefs & Threat Models](https://github.com/jdishongh3/trajectory-gap)** *(MIT • `v1.0.0` • 69 Core + CompactionGuard Tests + Hypothesis)*  
   Companion architecture to *The Trajectory Gap* (ISBN `979-8-1541-3749-9`): NIST P-256 SLSA v1.0 attested `mcp.lock`, CycloneDX 1.6 AI-BOM, OASIS SARIF 2.1.0 CI action, Two-Room Pydantic Airlocks, `2-of-N` FIDO2/WebAuthn Passkey Commit Authority, Memory Plane Rollback Vault, empirical `N = 100` Official MCP Registry audit, and sanitized forensic post-mortem brief [`TG-FB-2026-01`](https://github.com/jdishongh3/trajectory-gap/blob/main/docs/forensic-briefs/TG-FB-2026-01.md) covering markout, execution-drag, and evidentiary chain-of-custody diagnostics.

---

### Adversarial Auditing, Boundary Falsification & Biomimetic Verification (7 Engines)

Extending TrajectoryGate Lab from runtime containment into active adversarial falsification, micro-surface auditing, and mathematical verification dynamics:

| Repository | Stack & License | Core Capabilities |
| :--- | :--- | :--- |
| [`boundary-falsification-harness`](https://github.com/jdishongh3/boundary-falsification-harness) | Python • Apache-2.0 | Adversarial LLM context-compaction benchmark, HMAC-ratcheted RFC 6962 Merkle active/tombstone sidecar, `FencedToolGateway`, and OASIS SARIF 2.1.0 CI gates |
| [`angelfish-nigripes-swarm`](https://github.com/jdishongh3/angelfish-nigripes-swarm) | Python • Apache-2.0 | Hierarchical 61-Nature-System & 12-Doctrine Multi-Turing code auditing swarm (*Pomacanthus* × *Felis nigripes*) with 37 VeriEvolve-certified kernels and OASIS SARIF 2.1.0 |
| [`panthera-auditor`](https://github.com/jdishongh3/panthera-auditor) | Python • Apache-2.0 | AI agent & host runtime topology mapper, two-account canary scanner, W3C CSP Level 3 sandbox evaluator, credential-safe HAR/JSONL sanitizer, and SARIF 2.1.0 gate |
| [`black-footed-hunter`](https://github.com/jdishongh3/black-footed-hunter) | Python • MIT | Zero-dependency micro-surface auditing suite pairing *Felis nigripes* AST falsification with DGR mutagenic homing and Viral Programmed Ribosomal Frameshifting (`-1/+1` PRF) |
| [`outer-ridge-suite`](https://github.com/jdishongh3/outer-ridge-suite) | Python • MIT | Zero-search Negative-Space Impossibility-Manifold Carver, two-stage felid BVAM reaction-diffusion engine, and UCSD Inverted Turing / context-cage diagnostics |
| [`turing-triad-engine`](https://github.com/jdishongh3/turing-triad-engine) | Python • Apache-2.0 | Three-regime biomimetic distributed architecture engine: Pufferfish Graph-Laplacian meshes, Cone Snail 1D wave-quenched causal ledgers, and Jaguar rosette enclaves |
| [`coarea-weingarten-akf-scms`](https://github.com/jdishongh3/coarea-weingarten-akf-scms) | Python • MIT | Zero-dependency `O(n)` Coarea-Weingarten Fiber-Ridge Dynamics (3-Probe Fast-AKF-SCMS) & Projective Szilard-Kapitza Wave Ratchets (CD-STIRAP + Union-Find Kitaev QEC) |

---

### Leadership & Engagement Scope
- **Primary Focus — Principal / Staff W-2 Roles (Remote or Texas):** Available for senior IC or architectural leadership roles owning AI runtime security, agentic sandboxing, and trust infrastructure. All public TrajectoryGate Lab reference repositories are maintained under clean permissive open-architecture boundaries (**Apache-2.0 / MIT**, [`GOVERNANCE_AND_IP.md`](https://github.com/jdishongh3/compaction-guard/blob/main/GOVERNANCE_AND_IP.md)) for straightforward **`Exhibit A` prior-inventions onboarding**.
- **Advisory & Strategic Technology Inquiries:** Select architecture reviews, technical advisory engagements, or strategic technology/licensing inquiries regarding TrajectoryGate Lab modules are welcome via direct outreach on GitHub or LinkedIn.

---

<details>
<summary><strong>Deep-Dive Systems Portfolio — Complete 34-Repository Security, Cryptography &amp; Verification Stack</strong></summary>

**Live Portfolio Architecture (34 Public Repositories • 0 Archived):** **33** permissive engineering repositories (**27 MIT**, **6 Apache-2.0**) across 10+ languages—Python (16), x86-64 Assembly (5), Go (3), C11 (2), C++20 (2), Rust (1), Zig (1), Java 21/25 (1), Lean 4 (1), and COBOL/ABAP (1)—plus **1** profile index repository. Combining the **3** featured TrajectoryGate Lab architectures and **7** adversarial verification & biomimetic engines above with the **23** vertical security stack repositories below (unified alongside `trajectory-gap` in the 24-repository [`aegis-omni`](https://github.com/jdishongh3/aegis-omni) control plane) plus [`jdishongh3`](https://github.com/jdishongh3/jdishongh3) accounts for all **34** live repositories.

#### Unified Control Plane & Kernel/VM Sandboxing (6)

| Repository | Stack & License | Core Capabilities |
| :--- | :--- | :--- |
| [`aegis-omni`](https://github.com/jdishongh3/aegis-omni) | Python / C11 • MIT | Unified 6-workspace PyQt6 enterprise AI security console with hardened C11 core & OpenSSL 3.6.5 ML-DSA-65 Merkle receipts |
| [`agentcage`](https://github.com/jdishongh3/agentcage) | Go • MIT | Zero-dependency Linux kernel sandbox (Landlock LSM + hand-assembled `seccomp-BPF` + namespaces + env scrub) for AI agents & MCP servers |
| [`ironvm-c`](https://github.com/jdishongh3/ironvm-c) | C11 • MIT | Zero-dependency 130 MIPS bytecode sandbox VM with 3-channel DIFT, wrap-safe SFI, gas metering, and microsecond rollback |
| [`anvil-asm`](https://github.com/jdishongh3/anvil-asm) | x86-64 Assembly • MIT | Zero-libc W^X native machine-code JIT compiler with `SYS_getrandom` constant blinding, `PROT_NONE` guard pages, fault recovery & `seccomp-BPF` cage |
| [`razor-asm`](https://github.com/jdishongh3/razor-asm) | x86-64 Assembly • MIT | Zero-libc ELF64 hardening auditor, 256-bit AVX2 ROP-gadget scanner, unprivileged `ptrace(2)` syscall firewall & DR0/DR7 hardware breakpoints |
| [`sentinel-linux`](https://github.com/jdishongh3/sentinel-linux) | Python / C++20 • MIT | Real-time Linux kernel defense workstation: C++20 ELF64 hardening auditor, live `/proc` forensics, and RFC 6962 Merkle FIM in PyQt6 |

#### Wire Firewalls, Protocol IFC, Delegation & Detection (7)

| Repository | Stack & License | Core Capabilities |
| :--- | :--- | :--- |
| [`laminar-cpp`](https://github.com/jdishongh3/laminar-cpp) | C++20 • MIT | `O(n)` Thompson→DFA ReDoS-proof firewall, Copy-on-Divergence 5-lane chunk-invariant streaming inspection & lock-free SPSC pipeline |
| [`bytewarden-java`](https://github.com/jdishongh3/bytewarden-java) | Java 21/25 • MIT | Zero-dependency JVMS §4 bytecode parser, Virtual-Thread BFS gadget-chain prover, `0xACED` wire firewall & zero-ASM `-javaagent` RASP |
| [`mcp-lattice`](https://github.com/jdishongh3/mcp-lattice) | Python • MIT | Zero-dependency runtime Dual-Lattice Information-Flow Control (IFC), cryptographic MCP manifest attestation & 7-channel exfiltration firewall |
| [`capchain`](https://github.com/jdishongh3/capchain) | Python • MIT | Zero-dependency cryptographic capability attenuation (HMAC Macaroons + 3P discharges), anti-taint-laundering delegation & RFC 6962 Merkle receipts |
| [`flowproof`](https://github.com/jdishongh3/flowproof) | Python • MIT | Zero-dependency Bounded Model Checker, multi-turn attack-path synthesizer, Exact Min-Cut remediation solver & SARIF 2.1.0 PR gate |
| [`purpletrace`](https://github.com/jdishongh3/purpletrace) | Go • MIT | Zero-dependency Purple-Team engine: MITRE ATT&CK × ATLAS stateful correlation, Wilson 95% CI coverage, blind-spot blueprints & Rule QA |
| [`mainframe-aegis`](https://github.com/jdishongh3/mainframe-aegis) | COBOL / ABAP • MIT | Zero-trust cryptographic airlock, SAP SOX SoD taint lattice, from-scratch FIPS 180-4 SHA-256/HMAC-SHA256, EBCDIC CP037 guard & COMP-3 ledger |

#### Formal Proofs, Zero-Knowledge, FHE & Post-Quantum Cryptography (10)

| Repository | Stack & License | Core Capabilities |
| :--- | :--- | :--- |
| [`proofgate-lean`](https://github.com/jdishongh3/proofgate-lean) | Lean 4 • MIT | Mechanized formal security proofs (57 kernel-checked theorems, `0 sorry`, `0` custom axioms) & CompCert-style verified optimizing AI policy compiler |
| [`zk-trajectory`](https://github.com/jdishongh3/zk-trajectory) | Rust (`wasm32`) • MIT | Zero-dependency pure safe Rust post-quantum `zk-STARK` prover & verifier over Goldilocks `Fp`/`Fp2` + FRI for private AI agent compliance proofs |
| [`blindgate-fhe`](https://github.com/jdishongh3/blindgate-fhe) | Zig (`wasm32`) • MIT | Zero-dependency pure Zig post-quantum TFHE Fully Homomorphic Encryption (Programmable Bootstrapping) blind AI agent policy firewall |
| [`cerberus-pq`](https://github.com/jdishongh3/cerberus-pq) | C11 / AVX2 • MIT | Zero-dependency 3-of-5 Threshold Post-Quantum MPC for NIST FIPS 204 ML-DSA-65 & FIPS 203 ML-KEM-768 with Identifiable Byzantine Abort & OpenSSL 3.6.5 proofs |
| [`trinity-pqc`](https://github.com/jdishongh3/trinity-pqc) | C++20 • MIT | Zero-dependency NIST PQ Trinity (FIPS 203 ML-KEM-768, FIPS 204 ML-DSA-65, FIPS 205 SLH-DSA-128f), native PQ X.509v3 PKI, PQ-TLS 1.3 & OpenSSL 3.6.5 interop |
| [`quorum-pq`](https://github.com/jdishongh3/quorum-pq) | Go • MIT | Zero-dependency FIPS 202/203 ML-KEM-768, IETF X-Wing, XMSS/WOTS+, GF(256) Shamir VSS & `3f+1` PQ-BFT verified bit-exact vs Go `crypto/mlkem` & OpenSSL 3.6.5 |
| [`vanguard-pq`](https://github.com/jdishongh3/vanguard-pq) | Python / Rust • MIT | Post-Quantum Purple-Team Linux PyQt6 workstation: zero-dep Rust FIPS 203 ML-KEM-768 + FIPS 205 SLH-DSA-SHAKE-128f, ATT&CK × ATLAS × PQC-HNDL & CBOM |
| [`sigil-asm`](https://github.com/jdishongh3/sigil-asm) | x86-64 Assembly • MIT | Zero-libc constant-time RFC 8439 AEAD ChaCha20-Poly1305, SHA-256/HMAC/HKDF, `mlock` secret vault & hardware `rdtsc` Dudect audit |
| [`lattice-asm`](https://github.com/jdishongh3/lattice-asm) | x86-64 Assembly • MIT | Zero-libc NIST FIPS 203 ML-KEM-768 + FIPS 202 SHA3/SHAKE, 256-bit AVX2 Montgomery NTT, hardware `rdtsc` Dudect & live OpenSSL 3.6.5 interop |
| [`signet-pq-asm`](https://github.com/jdishongh3/signet-pq-asm) | x86-64 Assembly • MIT | Zero-libc NIST FIPS 204 ML-DSA-65 (Dilithium-3), 256-bit AVX2 32-bit Montgomery NTT, hardware `rdtsc` Dudect & live OpenSSL 3.6.5 interop |

#### Profile & Portfolio Index (1)

| Repository | Stack | Scope |
| :--- | :--- | :--- |
| [`jdishongh3`](https://github.com/jdishongh3/jdishongh3) | Markdown / SVG | GitHub profile README, TrajectoryGate Lab emblem, and live 34-repository portfolio index |

</details>
