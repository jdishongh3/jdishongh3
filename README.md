# Jacob William Dishongh (`@jdishongh3`)

**Principal AI Security Architect • Adversarial Systems Researcher • Technical Author**  
Texas, USA • The University of Texas at Austin (Economics & Government)  
**Portfolio & Reference Architecture:** [https://jdishongh3.github.io/trajectory-gap/](https://jdishongh3.github.io/trajectory-gap/)

---

## Core Engineering & Research Domains

- **Agentic AI, MCP & Developer CLI Security:** Two-Room Pydantic Airlocks, Four-Plane Agent Separation, cryptographic MCP tool-manifest SHA-256 pinning, and parameter-bound Commit Ladders.
- **Statistical Multi-Turn Red Teaming (`TCR@N`):** Quantifying multi-turn Trajectory Compromise Rates, RAG/context taint propagation, and epistemic drift with 95% Wilson confidence bounds.
- **Mobile & Endpoint Artifact Forensics:** Hardened mobile posture verification (iOS Lockdown Mode, MVT STIX2 sweeps, SQLite/plist/TCC telemetry, and USB/wireless pairing-surface parity).
- **High-Throughput Python Data & GTM Signal Engineering:** 32-thread `ProcessPoolExecutor` geospatial ETL across 254 Texas counties and schema-validated B2B event pipelines.

---

## Published Books

- ***The Trajectory Gap: Hostile Context, Agent Boundaries, and the New Doctrine of Enterprise AI Security*** (149 pp., ISBN `979-8-1541-3749-9`)
- ***The Quiet Advantage*** (Systems thinking, deep focus, and three-bucket AI workflow architecture)

---

## Flagship Repositories (8-Layer Vertical Security Architecture: Bare-Metal Silicon → Purple-Team QA)

- **[jdishongh3/sigil-asm](https://github.com/jdishongh3/sigil-asm)** *(Layer 0 • Bare-Metal Silicon • 100% x86-64 Assembly)* — `21.1 KB` statically linked, zero-libc, zero-heap constant-time cryptographic microkernel implementing **RFC 8439 AEAD `ChaCha20-Poly1305`** (`2,448 MB/s` Poly1305 @ `1.54 cyc/B`), **FIPS 180-4 SHA-256**, **HMAC-SHA256**, **HKDF-SHA256**, raw-syscall `mlock`/`prctl` RAM vault hardening (`15/15`), 0-branch opcode CI auditing, and a hardware **`rdtsc` Dudect side-channel timing auditor** (`12/12` official NIST/RFC vectors passing). **[Launch x86-64 Opcode & AEAD Lab →](https://jdishongh3.github.io/sigil-asm/explorer.html)** | **[ELF & rdtsc Report →](https://jdishongh3.github.io/sigil-asm/report.html)**
- **[jdishongh3/agentcage](https://github.com/jdishongh3/agentcage)** *(Layer 1 • Linux Kernel • Go)* — Zero-dependency `3.2 MB` unprivileged Linux kernel sandbox enforcing **Landlock LSM (ABI v1–v10)**, hand-assembled classic **`seccomp-BPF`** bytecode (`41` insns), Linux namespaces, `RLIMIT`s & credential scrubbing (`~4 ms` cold start, `9/9` live kernel breakout probes contained). **[Launch Interactive seccomp-BPF Explorer →](https://jdishongh3.github.io/agentcage/bpf-explorer.html)** | **[9-Probe Kernel Report →](https://jdishongh3.github.io/agentcage/report.html)**
- **[jdishongh3/ironvm-c](https://github.com/jdishongh3/ironvm-c)** *(Layer 2 • In-Process DIFT Sandbox VM • 100% Pure C11)* — Zero-dependency `55 KB` hardened C11 bytecode VM executing fixed-width 64-bit RISC `IronISA` at **`130 MIPS`** (`7.75 ns/insn`) with byte-level **explicit, S-Box pointer-lookup & implicit-flow (`pc_taint`)** Dynamic Information-Flow Tracking, wrap-safe SFI, deterministic gas metering, **`4.64 µs` atomic snapshot rollback**, and **10/10 breakout attacks defeated** (GCC & Clang ASan+UBSan clean). **[Launch Interactive IronVM Studio →](https://jdishongh3.github.io/ironvm-c/studio.html)** | **[10-Attack Chaos Report →](https://jdishongh3.github.io/ironvm-c/report.html)**
- **[jdishongh3/mcp-lattice](https://github.com/jdishongh3/mcp-lattice)** *(Layer 3 • Protocol Wire • Python)* — Zero-dependency runtime **Dual-Lattice Information-Flow Control (IFC)**, cryptographic MCP manifest rug-pull quarantine, 7-channel secret exfiltration firewall, and SHA-256 hash-chained forensic proxy for live `stdio` MCP servers (`~38 µs`/call). **[Live Interactive Forensic Report →](https://jdishongh3.github.io/mcp-lattice/demo-report.html)**
- **[jdishongh3/capchain](https://github.com/jdishongh3/capchain)** *(Layer 4 • Swarm Cryptography • Python + Web Crypto)* — Zero-dependency **NDSS HMAC-SHA256 Macaroons + Third-Party HITL Discharges**, anti-taint-laundering multi-agent delegation, and **RFC 6962 Binary Merkle Selective-Disclosure Receipts** (`~17.8 µs` attenuate, `8/8` chaos attacks defeated). **[Launch Live Web Crypto Playground →](https://jdishongh3.github.io/capchain/playground.html)** | **[8-Attack Chaos Report →](https://jdishongh3.github.io/capchain/report.html)**
- **[jdishongh3/flowproof](https://github.com/jdishongh3/flowproof)** *(Layer 5 • Formal Verification • Python)* — Zero-dependency **Bounded Model Checker**, multi-turn attack-path synthesizer ($\Phi_1\dots\Phi_6$), exact Branch-and-Bound **Minimum Hitting-Set remediation solver**, SARIF 2.1.0 PR gate, and automated `mcp-lattice` policy synthesizer with closed-loop SHA-256 Proof Certificates (`~0.50 ms`). **[Launch Live Model-Checker Studio →](https://jdishongh3.github.io/flowproof/studio.html)** | **[5-Server Audit Report →](https://jdishongh3.github.io/flowproof/report.html)**
- **[jdishongh3/trajectory-gap](https://github.com/jdishongh3/trajectory-gap)** *(Layer 6 • TrajectoryGate v0.3.0 Open-Core • Python/Pydantic v2)* — Deterministic `mcp.lock` SHA-256 supply-chain lockfiles & GitHub Action (`uses: jdishongh3/trajectory-gap@v0.3.0`), live JSON-RPC 2.0 MCP `tools/list` introspector & inline stdio rug-pull proxy (`mcp_proxy.py`), Two-Room Pydantic v2 Airlocks, CSP/CSRF-hardened Out-of-Band `TIER_3` Commit Authority Console with single-use HMAC tokens, hash-chained Memory Plane Rollback Vault (`memory_vault.py`), deduplicated 100-server Official MCP Registry auditor, and `TCR@N` harness for *The Trajectory Gap* (**ISBN `979-8-1541-3749-9`**). **[Launch Interactive 10-Slide Deck →](https://jdishongh3.github.io/trajectory-gap/deck.html)** | **[N=100 MCP Registry Audit →](https://github.com/jdishongh3/trajectory-gap/blob/main/reports/MCP_REGISTRY_AUDIT.md)**
- **[jdishongh3/purpletrace](https://github.com/jdishongh3/purpletrace)** *(Layer 7 • Purple-Team Detection & QA • Go)* — Zero-dependency `3.1 MB` unified **MITRE ATT&CK × MITRE ATLAS** stateful sliding-window correlation engine (`~992k events/sec`, `1.0 µs/event`), exact **Wilson 95% CI** coverage & blind-spot blueprint analyzer (`T1048`, `AML.T0048`), cross-plane kill-chain defense-in-depth validator (`3/3` chains × `3` layers), and **5-Perturbation Rule Robustness QA** (`12/12` Grade A). **[Launch Interactive ATT&CK × ATLAS Heatmap Lab →](https://jdishongh3.github.io/purpletrace/heatmap.html)** | **[CLI Executive Scorecard →](https://jdishongh3.github.io/purpletrace/report.html)**
