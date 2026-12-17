# Esper Project

**Open-source cryptographic media provenance, selective redaction, and physical-sensor attestation.**

**[Try the interactive showcase & offline browser verifier →](https://esper-project.github.io/EsperCam/)** *(runs real `esper-verify` & `esper-redact` in WebAssembly — no install required)**

Esper defines the deterministic `Esper v1` wire format and reference implementations in Rust and Swift so signed `.mp4` and `.jpg` captures remain verifiable offline while staying playable in standard decoders.

> **Status:** Experimental / Pre-Audit (`0.1.0`, wire format `Esper v1`). Core commitment trees, hybrid `P-256 + ML-DSA-65` signatures, lossless JPEG photo redaction, RFC 3161 CMS timestamp verification and Layer 1 physical telemetry are implemented and tested; Apple App Attest X.509 chain verification remains incomplete. Do not rely on `0.1.0` for legal proceedings or high-risk operational use yet.

### Flagship Repository

* **[EsperCam](https://github.com/esper-project/EsperCam)** — Rust core workspace (`crates/*`), standalone `esper` CLI verifier/redactor, normative RFC 8610 CDDL schemas, conformance test vectors, and native iOS SDK & camera app (`EsperKit`, `EsperCam`, `EsperLab`).

### Key Documentation

* [Architecture](https://github.com/esper-project/EsperCam/blob/main/docs/architecture.md) · [Verification Guide](https://github.com/esper-project/EsperCam/blob/main/docs/verification.md) · [Threat Model](https://github.com/esper-project/EsperCam/blob/main/docs/threat-model.md)
* Normative Schemas: [`esper-v1.cddl`](https://github.com/esper-project/EsperCam/blob/main/docs/format/cddl/esper-v1.cddl) · [`scorecard.cddl`](https://github.com/esper-project/EsperCam/blob/main/docs/format/cddl/scorecard.cddl)
* [Contributing](https://github.com/esper-project/EsperCam/blob/main/CONTRIBUTING.md) · [Security Policy](https://github.com/esper-project/EsperCam/blob/main/SECURITY.md)

### Security & License

* **Security vulnerabilities:** Do not open public issues. Report privately via [GitHub Security Advisories](https://github.com/esper-project/EsperCam/security/advisories/new).
* **License:** [Apache License, Version 2.0](https://github.com/esper-project/EsperCam/blob/main/LICENSE).
