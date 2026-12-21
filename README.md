<p align="center">
  <img src="assets/trajectorygate-emblem.svg" width="84" height="84" alt="TrajectoryGate Lab monochrome shield emblem"/>
</p>

# Jacob Dishongh
**Principal / Staff AI Runtime Security & Verification Architect**  
*Deterministic Agent Containment • Kernel & IPC Sandboxing • Cryptographic Auditability • Adversarial Forensics*

[![TrajectoryGate Lab](https://img.shields.io/badge/TrajectoryGate_Lab-Open_Architecture-0f172a.svg)](https://jdishongh3.github.io/trajectory-gap/)
[![Live Security Lab](https://img.shields.io/badge/Web_Crypto-Security_Lab-38bdf8.svg)](https://jdishongh3.github.io/trajectory-gap/lab.html)
[![Architecture Dossier](https://img.shields.io/badge/Technical-Architecture_Dossier-0ea5e9.svg)](https://jdishongh3.github.io/trajectory-gap/deck.html)
[![CI Portfolio](https://img.shields.io/badge/Public_Repos-27_(26%2F26_CI_Green)-10b981.svg)](https://github.com/jdishongh3?tab=repositories)
[![Monograph ISBN](https://img.shields.io/badge/Book_ISBN-979--8--1541--3749--9-f59e0b.svg)](https://github.com/jdishongh3/trajectory-gap)

---

### Architectural Focus
I design and harden production control planes for tool-using AI systems where prompt-level guardrails are insufficient—enforcing privilege separation, provenance-typed context compaction, and tamper-evident WORM audit trails at the OS, IPC, and cloud-governance boundaries.

My background bridges **a decade of regulated adversarial investigations, systemic fraud attribution, and executive crisis playbook design** with **frontier AI security engineering**:
- **Independent Vulnerability Research:** Submitted triaged AI security vulnerability and alignment-boundary findings (including external security reports to Google).
- **Published Technical Doctrine:** Author of *The Trajectory Gap* (ISBN `979-8-1541-3749-9`), a practitioner guide for IT leadership and red teams on multi-turn trajectory drift, provenance laundering, and deterministic execution gates.
- **Pragmatic Risk Underwriting:** Built around paved roads and blast-radius pricing—matching sub-millisecond in-process telemetry to low-risk copilots while reserving 3-plane UDS, OCI `seccomp-bpf` / Landlock sandboxing, and WORM cryptographic ledgers for high-consequence mutating agents.

---

### Featured Reference Architectures ([TrajectoryGate Lab](https://jdishongh3.github.io/trajectory-gap/))

1. **[`compaction-guard` — 3-Plane UDS Agent Security Runtime](https://github.com/jdishongh3/compaction-guard)** *(Apache-2.0 • `v1.0.1` • `ruff` + `mypy --strict` + Hypothesis CI)*  
   Privilege-separated async runtime isolating HMAC/policy custody (`compaction-sidecar` on `policy.sock`), single-use `DispatchLease`-gated execution (`compaction-executor` on `control.sock`), and keyless streaming workers (`agent-worker`) under OCI `seccomp-bpf` (`ENOSYS` on `clone3`/`io_uring_*`), `O(1)` `IncrementalTaintCache`, `fsync` hash-chained ledgers with torn-tail `ftruncate` crash recovery, `k-of-n` SoD quorum tokens, AWS KMS + S3 Object-Lock `COMPLIANCE` WORM Terraform templates, **16/16** differential red-team vectors, and 50-cycle P99 latency budgets (`benchmarks/perf_budgets.json`).
2. **[`verievolve` — Deterministic Evolutionary Verification Sieve](https://github.com/jdishongh3/verievolve)** *(Apache-2.0 • `v1.0.0` • `ruff` + `mypy` + Ubuntu/Windows CI)*  
   Treats generative models as untrusted proposal engines gated behind AST static safety rules (`VE000`–`VE014`), rootless container / isolated `python -I` subprocess sandboxes, baseline-as-oracle differential verification, interleaved `AB / BA` paired statistical & PEP 669 bytecode evaluators, 3D MAP-Elites diversity search, **12/12** adversarial red-team checks, and SLSA v1.0 / SARIF v2.1.0 provenance.
3. **[`trajectory-gap` — *The Trajectory Gap* Reference Engine, Forensic Briefs & Threat Models](https://github.com/jdishongh3/trajectory-gap)** *(MIT • `v1.0.0` • 69/69 Core + CompactionGuard CI Tests)*  
   Companion architecture to *The Trajectory Gap* (ISBN `979-8-1541-3749-9`): NIST P-256 SLSA v1.0 attested `mcp.lock`, CycloneDX 1.6 AI-BOM, OASIS SARIF 2.1.0 CI action, Two-Room Pydantic Airlocks, `2-of-N` FIDO2/WebAuthn Passkey Commit Authority, Memory Plane Rollback Vault, empirical `N = 100` Official MCP Registry audit, and sanitized forensic post-mortem brief [`TG-FB-2026-01`](https://github.com/jdishongh3/trajectory-gap/blob/main/docs/forensic-briefs/TG-FB-2026-01.md) covering markout, execution-drag, and evidentiary chain-of-custody diagnostics.

---

### Leadership & Engagement Scope
- **Primary Focus — Principal / Staff W-2 Roles (Remote or Texas):** Available for senior IC or architectural leadership roles owning AI runtime security, agentic sandboxing, and trust infrastructure. All public TrajectoryGate Lab reference repositories are maintained under clean permissive open-architecture boundaries (**Apache-2.0 / MIT**, [`GOVERNANCE_AND_IP.md`](https://github.com/jdishongh3/compaction-guard/blob/main/GOVERNANCE_AND_IP.md)) for straightforward **`Exhibit A` prior-inventions onboarding**.
- **Advisory & Strategic Technology Inquiries:** Select architecture reviews, technical advisory engagements, or strategic technology/licensing inquiries regarding TrajectoryGate Lab modules are welcome via direct outreach on GitHub or LinkedIn.

---

<details>
<summary><strong>Deep-Dive Systems Portfolio — Complete 26-Repository Security & Verification Stack (26/26 CI Green)</strong></summary>

In addition to the three primary TrajectoryGate Lab architectures above, this GitHub profile maintains a complete 24-repository vertical security stack unified in [`aegis-omni`](https://github.com/jdishongh3/aegis-omni) spanning x86-64 Assembly, C11, C++20, Go, Rust, Zig, Java 21/25, Lean 4, Python, and ABAP/COBOL (every code repository ships passing CI, verified SPDX licensing, and `SECURITY.md`):

- **Unified Control Plane & Kernel/VM Sandboxing:** [`aegis-omni`](https://github.com/jdishongh3/aegis-omni) (C11 core + PyQt6 6-plane console) &bull; [`agentcage`](https://github.com/jdishongh3/agentcage) (Go Landlock LSM + hand-assembled `seccomp-BPF`) &bull; [`ironvm-c`](https://github.com/jdishongh3/ironvm-c) (C11 DIFT bytecode VM) &bull; [`anvil-asm`](https://github.com/jdishongh3/anvil-asm) (x86-64 W^X JIT + `seccomp-BPF`) &bull; [`razor-asm`](https://github.com/jdishongh3/razor-asm) (x86-64 ELF64/AVX2/`ptrace` firewall) &bull; [`sentinel-linux`](https://github.com/jdishongh3/sentinel-linux) (C++20 ELF64 + `/proc` + Merkle FIM workstation)
- **Wire Firewalls, Protocol IFC, Delegation & Detection:** [`laminar-cpp`](https://github.com/jdishongh3/laminar-cpp) (C++20 `O(n)` Thompson→DFA ReDoS-proof firewall) &bull; [`bytewarden-java`](https://github.com/jdishongh3/bytewarden-java) (Java 21/25 JVMS bytecode/deserialization RASP) &bull; [`mcp-lattice`](https://github.com/jdishongh3/mcp-lattice) (Dual-Lattice IFC MCP proxy) &bull; [`capchain`](https://github.com/jdishongh3/capchain) (HMAC Macaroons + RFC 6962 Merkle receipts) &bull; [`flowproof`](https://github.com/jdishongh3/flowproof) (Bounded Model Checker + Exact Min-Cut solver) &bull; [`purpletrace`](https://github.com/jdishongh3/purpletrace) (Go ATT&CK × ATLAS correlator) &bull; [`mainframe-aegis`](https://github.com/jdishongh3/mainframe-aegis) (Pure ABAP & COBOL cryptographic airlock)
- **Formal Proofs, Zero-Knowledge, FHE & Post-Quantum Cryptography:** [`proofgate-lean`](https://github.com/jdishongh3/proofgate-lean) (Lean 4 — 57 kernel-checked theorems, `0 sorry`) &bull; [`zk-trajectory`](https://github.com/jdishongh3/zk-trajectory) (Safe Rust + `wasm32` Goldilocks `zk-STARK` AIR) &bull; [`blindgate-fhe`](https://github.com/jdishongh3/blindgate-fhe) (Pure Zig + `wasm32` TFHE FHE policy firewall) &bull; [`cerberus-pq`](https://github.com/jdishongh3/cerberus-pq) (C11 AVX2 3-of-5 Threshold ML-DSA-65/ML-KEM-768 MPC) &bull; [`trinity-pqc`](https://github.com/jdishongh3/trinity-pqc) (C++20 FIPS 203/204/205 + PQ-TLS 1.3) &bull; [`quorum-pq`](https://github.com/jdishongh3/quorum-pq) (Go ML-KEM/X-Wing/XMSS + PQ-BFT) &bull; [`vanguard-pq`](https://github.com/jdishongh3/vanguard-pq) (Rust FFI + PyQt6 PQC CBOM workstation) &bull; [`sigil-asm`](https://github.com/jdishongh3/sigil-asm), [`lattice-asm`](https://github.com/jdishongh3/lattice-asm), [`signet-pq-asm`](https://github.com/jdishongh3/signet-pq-asm) (Bare-metal x86-64 AVX2 constant-time crypto with Dudect & OpenSSL 3.6.5 interop)

</details>
