# Storage Provider

## Overview

This repository provides a **storage capability abstraction** along with concrete infrastructure implementations. It is designed to be used as a **pluggable storage provider** in backend applications that require explicit architectural boundaries and infrastructure decoupling.

The repository follows a **ports and adapters** approach, exposing a stable storage contract while allowing multiple storage backends to be implemented and evolved independently.

This is a **personal repository**, used in both **professional and personal projects**. It is publicly available and may be freely used or adapted by others.

---

## Intent

The main goals of this repository are to:

- Define a **clear and explicit storage contract**
- Isolate infrastructure-specific concerns behind adapters
- Support multiple storage backends under a unified interface
- Keep application and domain layers independent from storage details
- Allow storage implementations to evolve without impacting consumers

The storage capability is treated as an **application-level concern**, not a framework feature.

---

## Architecture

The repository is structured around two primary concepts:

### Contracts (Ports)

Contracts define **what the application needs from storage**, without prescribing how it is implemented.

They include:

- Uploading data with metadata
- Downloading stored data
- Existence checks
- Removal operations
- Optional signed URL generation

These contracts are stable and intentionally minimal.

### Providers (Adapters)

Providers are **concrete implementations** of the storage contracts. They encapsulate all infrastructure-specific logic, SDK usage, credentials, and connection handling.

Current implementations include:

- AWS S3
- MongoDB GridFS

Additional providers may be added over time.

---

## Repository Structure

```text
storage-provider/
├─ contracts/
│  └─ storage.ts
│
├─ providers/
│  ├─ aws-s3/
│  └─ mongodb-gridfs/
│
└─ README.md
```

---

## Usage

This repository is intended to be consumed by:

- Application kernels or runtimes
- Backend services requiring explicit storage boundaries
- Systems following Hexagonal or Clean Architecture principles

Applications should depend only on the **storage contracts**, while selecting and wiring providers at the composition root.

---

## Design Principles

- Storage is a **capability**, not an implementation detail
- Infrastructure concerns must remain **isolated**
- Contracts should evolve slowly and deliberately
- Providers may change, break, or be replaced
- Explicit configuration is preferred over hidden defaults

---

## Non-Goals

This repository does not aim to:

- Provide a full-featured file management system
- Abstract every feature of underlying storage platforms
- Hide infrastructure complexity behind opaque APIs
- Act as a general-purpose storage framework

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
