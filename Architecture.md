# PKI Architecture

## 1. Overview

The lab uses a hierarchical Public Key Infrastructure (PKI) composed of a Root
Certificate Authority, an Intermediate Certificate Authority, and an end-entity
TLS server.

The Client trusts the Root CA certificate. This trust allows it to validate
certificates issued by the Intermediate CA, provided the certificate chain and
server identity are valid.

## 2. PKI Hierarchy

![PKI hierarchy](https://raw.githubusercontent.com/<OWNER>/<REPO>/<BRANCH>/docs/images/pki-hierarchy.png)

```text
             Root CA
                |
                | Signs
                v
         Intermediate CA
                |
                | Signs
                v
          Server Certificate
                |
                | Validated by
                v
              Client
```

### Root CA

The Root CA is the trust anchor of the PKI.

Responsibilities:

- Generate its private key.
- Generate its self-signed Root CA certificate.
- Validate the Intermediate CA CSR.
- Sign the Intermediate CA CSR.
- Keep its private key protected and offline outside the signing ceremony.

The Root CA certificate has `CA:TRUE` and a path length constraint allowing one
subordinate CA.

### Intermediate CA

The Intermediate CA is authorized by the Root CA to issue certificates.

Responsibilities:

- Generate its own private key.
- Generate its CSR.
- Receive the signed Intermediate CA certificate.
- Verify its certificate chain against the Root CA.
- Validate and sign end-entity CSRs.
- Maintain its own CA database.

The Intermediate CA certificate has `CA:TRUE` and `pathlen:0`, meaning it cannot
issue certificates to another subordinate CA.

### Endentity - TLS Server

The Endentity is the TLS server in this demonstration.

Responsibilities:

- Generate its own private key.
- Generate a CSR containing its subject and IP Subject Alternative Name.
- Send the CSR to the Intermediate CA.
- Receive the signed server certificate.
- Install the certificate and private key for Nginx.

The server certificate has `CA:FALSE` and is intended for TLS server
authentication.

### Client

The Client acts as the relying party.

Responsibilities:

- Trust the Root CA certificate.
- Connect to the HTTPS server.
- Validate the server certificate chain.
- Validate the server identity against the requested IP address.

## 3. Virtual Machine Responsibilities

| VM | PKI Role | Private Key |
|---|---|---|
| `root-ca` | Root CA | Root CA private key |
| `intermediate-ca` | Intermediate CA | Intermediate CA private key |
| `server` | Endentity | Server private key |
| `client` | Client | No CA or server private key required |

Each private key is generated and retained on its respective machine.

## 4. Certificate Issuance Workflow

![Certificate issuance workflow](https://raw.githubusercontent.com/<OWNER>/<REPO>/<BRANCH>/docs/images/certificate-workflow.png)

### Root CA -> Intermediate CA

1. The Intermediate CA generates its private key and CSR.
2. The CSR is transferred to the Root CA.
3. The Root CA validates the CSR signature.
4. The Root CA signs the CSR.
5. The signed Intermediate CA certificate is transferred back.
6. The Intermediate CA verifies its certificate chain against the Root CA.

### Intermediate CA -> Endentity

1. The Endentity generates its private key and CSR.
2. The CSR is transferred to the Intermediate CA.
3. The Intermediate CA validates the CSR signature.
4. The Intermediate CA signs the CSR using its server certificate profile.
5. The signed server certificate is transferred back to the Endentity.
6. The Endentity installs the certificate for its HTTPS service.

## 5. Trust Chain

The resulting certificate chain is:

```text
Root CA certificate
       |
       v
Intermediate CA certificate
       |
       v
Server certificate
```

The Client needs to trust the Root CA certificate. The server presents its own
certificate and the Intermediate CA certificate during TLS negotiation.

The Root CA certificate is not sent by the server.

## 6. Important Certificate Properties

| Certificate | CA | Intended usage |
|---|---|---|
| Root CA | `CA:TRUE`, pathlen:1 | Certificate signing and CRL signing |
| Intermediate CA | `CA:TRUE`, pathlen:0 | Certificate signing and CRL signing |
| Server | `CA:FALSE` | TLS server authentication |

The server certificate includes:

- Subject Alternative Name (IP address).
- Key Usage appropriate for the server certificate profile.
- Extended Key Usage: `serverAuth`.

## 7. Security Design

The lab demonstrates several important PKI practices:

- **Private-key separation:** Private keys are generated and retained locally.
- **Offline Root CA:** The Root CA is not used for routine end-entity issuance.
- **CSR validation:** The issuing CA verifies the CSR signature before signing.
- **Certificate profiles:** CA and end-entity certificates receive different
  extensions.
- **Chain validation:** The certificate chain is checked against the Root CA
  trust anchor.
- **Identity validation:** The Client verifies that the certificate SAN matches
  the server IP.

## 8. Project Implementation

The Python CLI `pki.py` orchestrates local PKI operations using OpenSSL.

Useful commands:

```bash
sudo ./pki.py show
sudo ./pki.py verify
sudo ./pki.py root --help
sudo ./pki.py intermediate --help
sudo ./pki.py endentity --help
```

`show` displays the environment and generated-file information. `verify`
performs validation checks.

---
