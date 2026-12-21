# PKI Lab - Home

A practical Public Key Infrastructure (PKI) lab built with **OpenSSL**,
**Python**, and **Alpine Linux virtual machines**.

The project demonstrates how a hierarchical PKI is established, how certificate
signing works, and how a client validates an HTTPS server using a trusted Root
CA.

## Project Overview

This lab implements a three-level trust workflow:

- **Root CA:** The trust anchor. It issues the Intermediate CA certificate.
- **Intermediate CA:** Issues certificates to end entities, such as the TLS
  server.
- **Endentity:** Generates its own private key and CSR, then receives a signed
  server certificate.
- **Client:** Trusts the Root CA and verifies the server's certificate during
  HTTPS communication.

The PKI operations are orchestrated by `pki.py`, a Python CLI that uses OpenSSL
for cryptographic operations.

## Architecture

![PKI architecture](https://raw.githubusercontent.com/<OWNER>/<REPO>/<BRANCH>/docs/images/pki-architecture.png)

The diagram below shows how the four machines relate to each other: who signs
whom, and who trusts whom.

```mermaid
flowchart TD
    Root["Root CA<br/>(trust anchor)"]
    Inter["Intermediate CA"]
    Server["Server<br/>(Endentity + Nginx)"]
    Client["Client"]

    Root -->|"signs Intermediate CSR"| Inter
    Inter -->|"signs Server CSR"| Server
    Server -->|"HTTPS: server cert + Intermediate cert"| Client
    Root -.->|"Root CA cert is trusted by"| Client
```

- **Solid arrows** show certificate signing and the HTTPS connection.
- **Dotted arrow** shows trust: the Client only needs the Root CA certificate to
  validate the whole chain.

See **[Architecture](Architecture)** for the trust hierarchy, VM roles, and
certificate flow.

## Virtual Machines

| VM | Role | Responsibility |
|---|---|---|
| `root-ca` | Root CA | Creates the Root CA cert, signs the Intermediate CSR |
| `intermediate-ca` | Intermediate CA | Makes its CSR, signs end-entity CSRs |
| `server` | Endentity | Generates TLS key and CSR; hosts the HTTPS service |
| `client` | Client | Trusts the Root CA and validates the HTTPS server |

## Repository Structure

```text
pki-lab/
├── configs/
│   ├── root-ca/
│   ├── intermediate-ca/
│   └── endentity/
├── demo/
│   └── nginx/
│       ├── nginx.conf
│       ├── pki-demo.conf
│       ├── default.conf
│       └── index.html
├── pki.py
└── README.md
```

## Main Features

- Root CA initialization and certificate generation.
- Intermediate CA initialization and CSR generation.
- Certificate signing by the appropriate CA.
- Endentity key and CSR generation with an IP Subject Alternative Name.
- Environment and generated-file inspection using `show`.
- PKI integrity and certificate-chain checks using `verify`.
- HTTPS server configuration using Nginx.
- Client-side certificate and hostname/IP validation.

## Demo Lifecycle

The demonstration follows this order:

1. Initialize and generate the Root CA.
2. Initialize the Intermediate CA and generate its CSR.
3. Sign the Intermediate CA CSR using the Root CA.
4. Install and verify the Intermediate CA certificate.
5. Initialize the Endentity and generate its CSR.
6. Sign the server CSR using the Intermediate CA.
7. Install the server certificate and certificate chain.
8. Configure Nginx to serve HTTPS.
9. Configure the Client to trust the Root CA.
10. Test HTTPS and certificate validation.
11. Inspect the final PKI state using `show` and `verify`.

See **[Demo](Demo)** for the complete walkthrough.

## Documentation

- [Architecture](Architecture) - PKI hierarchy and VM responsibilities.
- [Demo](Demo) - Complete step-by-step implementation.
- [Nginx](Nginx) - HTTPS server configuration and client validation.

## Requirements

- VirtualBox
- Alpine Linux virtual machines
- OpenSSL
- Python 3
- SSH connectivity between the VMs
- Static IP configuration and hostname resolution
- Nginx on the server VM

## Security Principles Demonstrated

- The Root CA is kept offline except during the Intermediate CA signing
  ceremony.
- Each machine generates and retains its own private key.
- Private keys are not transferred between machines.
- CSRs are transferred to the appropriate CA for signing.
- The Root CA certificate acts as the trust anchor.
- The server sends its certificate and Intermediate CA certificate, not the Root
  CA certificate.
- Certificate validation includes signature, chain, validity, and identity
  checks.

## Project Status

This is a practical educational lab. The documentation and screenshots will be
refined while testing the final end-to-end setup.

---