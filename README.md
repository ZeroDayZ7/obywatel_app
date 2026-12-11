<<<<<<< HEAD
> 🇬🇧 **English** | [🇵🇱 Polski](README.pl.md)
=======
# Obywatel Plus (Obywatel+)
>>>>>>> 9ec917d8a5868fc459d8b93dfeaf8de4f1fc8934

# Obywatel Plus (Obywatel+)

> **Status: Architectural Recalibration (v2 Paradigm Shift)**  
> The project is currently undergoing a core conceptual and architectural recalculation—evolving from a traditional e-government client into an **On-Demand Civic Operating System** built on **Liquid Democracy**, **Modular Sovereignty**, and a **Zero-Tribute (Pre-Paid vs. Subscription)** public service model.

An **open-source, multi-platform Civic OS** designed for sovereign digital identity, end-to-end encrypted communication, liquid vote delegation, and transparent, choice-driven public services.

---

## Core Paradigm: The Service State (Zero-Tribute Model)

Traditional governance relies on flat, mandatory tributes disconnected from actual service usage. **Obywatel+** reimagines the relationship between the citizen and the state around three foundational principles:

- **Shared Core Infrastructure** – Collective funding for non-negotiable public pillars (national defense, critical infrastructure, emergency response, and justice).
- **Liquid Democracy & Direct Mandate** – Continuous, revocable vote delegation on legislation and public policy—eliminating blind four-year political cycles.
- **Dual-Track Service Tariffs (Subscription vs. Pre-Paid)** – Citizens choose how they interact with non-core public services and utilities:
  - _Subscription Track (Full-Service):_ Automated, door-to-door convenience for a predictable recurring fee.
  - _Pre-Paid / Pay-As-You-Go Track (Zero-Debt Independence):_ No fixed bills or administrative debt—citizens pay only at the point of use (e.g., QR-tracked pre-paid utility bags/vouchers redeemed at drop-off points).
- **Annual Opt-In Declarations** – Explicit yearly allocation for ideological, cultural, or public media institutions rather than forced universal levies.

---

## Features

<<<<<<< HEAD
- **Digital Identity** – Cryptographically verified storage and presentation of official citizen documents.
- **E2EE Secure Messaging** – End-to-end encrypted peer-to-peer and citizen-to-office communication.
- **Liquid Governance & Declarations** – Real-time issue voting, liquid proxy delegation, and annual budget opt-in modules _(in redesign)_.
- **QR-Tracked Utility & Service Ledger** – Unified interface for managing pre-paid tokens, service subscriptions, and verifiable drop-offs _(planned)_.
- **Multi-Platform** – Native experience across Android, iOS, and Windows.
- **Zero-Trust Security** – Hardware-backed biometrics, PIN throttling, envelope encryption, and automated credential rotation.

---

## Tech Stack & Ecosystem

- **Client Application:** Flutter + Riverpod
- **Backend Microservices:** Go — _Repository:_ [services_obywatel_app](https://github.com/ZeroDayZ7/services_obywatel_app)
- **Official Enrollment Portal:** Angular — _Repository:_ [enrollment-app](https://github.com/ZeroDayZ7/enrollment-app)
- **Cryptography & Secrets Infrastructure:** Rust (`kms-platform` / `vhsm-daemon`)
- **Data Layer:** PostgreSQL, Redis, MySQL
- **Authentication & Identity:** JWT, SPIFFE/SPIRE mTLS workload identity, and Signal-based E2EE protocols
=======
- **Digital Identity** – Verify and store your official documents securely.
- **Secure Messaging** – Communicate with government offices safely.
- **Government Services** – Access applications, notifications, and public services in one place.
- **Multi-Platform** – Works on Android, iOS, and Windows.
- **Advanced Security** – PIN, biometrics, and encrypted storage.
- **Real-Time Notifications** – Stay up-to-date with official alerts.

## Tech Stack

- **Frontend:** Flutter + Riverpod
- **Backend:** GO - _Repository:_ [services_obywatel_app](https://github.com/ZeroDayZ7/services_obywatel_app)
- **Database:** MySQL, PostgreSQL
- **Authentication:** JWT + secure session management
- **State Management:** Riverpod

## Security Highlights
>>>>>>> 9ec917d8a5868fc459d8b93dfeaf8de4f1fc8934

---

<<<<<<< HEAD
## Security & KMS Platform Highlights

Backend infrastructure security is powered by a dedicated **KMS Platform** responsible for zero-trust secret management across all microservices:

- **Envelope Encryption:** Centralized Data Encryption Key (DEK) and Key Encryption Key (KEK) hierarchy isolating sensitive citizen PII and document payloads.
- **Sidecar Secret Injection:** Local Unix Domain Socket (UDS) sidecar caching (`secret-agent`) delivering short-lived secrets directly to services without disk exposure.
- **Dynamic Credential Rotation:** Automated, zero-downtime rotation of **PostgreSQL** database credentials and **Redis** ACL tokens across microservices.
- **Client-Side Hardening:** Encrypted local storage, PIN protection with attempt throttling, biometric authentication _(in progress)_, and immediate session invalidation on compromised devices.

---

=======
>>>>>>> 9ec917d8a5868fc459d8b93dfeaf8de4f1fc8934
## Architecture & Codebase Map

For a detailed breakdown of the application entry point, initialization sequence, lifecycle observers, and root widget tree, see the architecture guide:

- **[Architecture & Bootstrapping Overview](docs/INDEX.md)** — Step-by-step startup flow, service initialization, and security wrappers.

<p align="center">
  <img src="docs/media/github-banner.png" alt="Obywatel Plus Banner" width="100%">
</p>

<<<<<<< HEAD
---
=======
WIP
>>>>>>> 9ec917d8a5868fc459d8b93dfeaf8de4f1fc8934

## License

MIT License – see [LICENSE](LICENSE) for details.
