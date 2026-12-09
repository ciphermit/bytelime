<div align="center">

# Bytelime Payments

**A self-hosted crypto payment gateway.**

Accept cryptocurrency payments while keeping payment processing and custody in separate security domains.

![Project status](https://img.shields.io/badge/status-early%20development-orange)
![Backend](https://img.shields.io/badge/backend-Rust%20%2B%20Axum-black?logo=rust)
![Frontend](https://img.shields.io/badge/frontend-React-149eca?logo=react)
![Website](https://img.shields.io/badge/website-Astro-bc52ee?logo=astro)
![Deployment](https://img.shields.io/badge/deployment-self--hosted-blue)

</div>

---

## Overview

**Bytelime Payments** is an early-stage project aimed at building a self-hosted cryptocurrency payment gateway.

The MVP is planned to support:

- **Bitcoin**;
- **EVM-compatible networks**;
- **TRON**;
- **Token payments** on supported networks.

A core architectural principle is the separation of payment processing from custody. The payment service handles merchant-facing business logic, while a separate custody service controls wallets and performs cryptographic operations. Payment processing must never store private keys, seed phrases, mnemonics, or other wallet secrets.

> **Project status:** early development. This README describes the intended direction and planned scope; it is not a claim that these capabilities are already implemented. Bytelime Payments is not ready for production use or real funds.


### Bytelime Payments

The payment service owns the payment and merchant business domain. Its responsibilities are expected to include:

- merchant-facing API;
- invoice and payment lifecycle management;
- the relationship between an invoice and its assigned wallet/address;
- payment status and confirmation state;
- merchant notifications and webhooks.

The payment service must not store or directly handle private keys, seed phrases, mnemonics, or other custody secrets.

### Bytelime Custody

The custody service owns wallet infrastructure and cryptographic operations. Its responsibilities are expected to include:

- wallet and address management;
- key generation and management;
- transaction construction and signing;
- transaction broadcasting and other wallet-related operations;
- future support for advanced signing architectures such as MPC, DKG, and TSS.

Custody must remain unaware of payment business logic. It must not know which merchant or invoice a wallet/address is associated with, and it must not depend on the Payment API, invoice model, or webhook system.

### Service boundary

| Concern | Bytelime Payments | Bytelime Custody |
|---|---:|---:|
| Merchant and invoice data | Owns | No access |
| Invoice-to-wallet association | Owns | Must not know |
| Payment statuses and webhooks | Owns | No responsibility |
| Wallets and addresses | Stores the business-facing association/reference | Owns wallet operations and records |
| Private keys and signing secrets | Must not store | Owns and protects |
| Blockchain transaction operations | Coordinates through the custody interface | Owns signing and wallet-related operations |

The services will communicate through an authenticated internal interface. Payment may request specific wallet or transaction operations from Custody, but payment identifiers and merchant business data should not be passed across that boundary unless a future, explicitly justified protocol requires it.

The exact service API, deployment topology, storage design, and responsibility for observing incoming blockchain transactions are still to be defined.

## Planned MVP scope

### Blockchain support

| Network family | Target support | Details |
|---|---|---|
| Bitcoin | Planned | Native BTC payments |
| EVM-compatible networks | Planned | Exact networks to be selected |
| TRON | Planned | Native TRX payments |
| Tokens | Planned | Token standards and supported assets to be defined per network |

The initial network list, token standards, confirmation policies, and asset configuration model have not been finalized yet.

## Technology stack

| Area | Technology |
|---|---|
| Backend | Rust, Axum |
| Web application | React |
| Website | Astro |

The detailed repository layout, database, message transport, blockchain RPC/indexing providers, and deployment tooling are not finalized.

## Roadmap

This is an initial, high-level roadmap. Items may change as the architecture and MVP requirements are refined.

- [ ] **Project foundation** — define service boundaries, repository structure, API conventions, configuration, logging, and deployment approach.
- [ ] **Payment core** — define merchant and invoice models, invoice lifecycle, payment states, and the Payment-to-Custody contract.
- [ ] **EVM support** — select initial EVM networks and implement native-asset payment flows.
- [ ] **TRON support** — implement and test the TRX payment flow.
- [ ] **Bitcoin support** — implement and test the BTC payment flow.
- [ ] **Token support** — define supported token standards and implement token payment flows for suported networks.
- [ ] **Payment notifications** — define webhook events, delivery guarantees, retries, and idempotency.
- [ ] **Self-hosting** — document configuration, deployment, upgrades, backups, and operational monitoring.
- [ ] **Production hardening** — security review, integration testing, failure recovery, and reconciliation procedures.
- [ ] **Advanced custody research** — evaluate MPC, DKG, and TSS. These capabilities may be developed in a separate project and are not part of the initial Payment service scope.
- [ ] **Custody integration** — implement the authenticated interface for requesting wallet and transaction operations without exposing custody secrets to Payment.
## Development status

Bytelime Payments is currently at the planning / initial development stage. The feature set, API, data model, and deployment process are not finalized.

Until the project has a documented release process and has undergone appropriate security review, do not use it to process production payments or store funds.

## License

Bytelime Payments is dual-licensed under either of the following licenses, at your option:

- [MIT License](LICENSE-MIT)
- [Apache License, Version 2.0](LICENSE-APACHE)

SPDX license expression: `MIT OR Apache-2.0`.

