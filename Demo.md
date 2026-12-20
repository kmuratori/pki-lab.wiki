# PKI Lab - Complete Demo

This page describes the complete PKI demonstration, from Root CA creation
to successful HTTPS certificate validation by the Client.

The lab uses four Alpine Linux virtual machines:

| Machine | Role | IP address |
|---|---|---|
| `root-ca` | Offline Root CA | `192.168.57.10` |
| `intermediate-ca` | Intermediate CA | `192.168.57.20` |
| `server` | TLS server / Endentity | `192.168.57.30` |
| `client` | TLS client | `192.168.57.40` |

## How the demo flows

The demo is organized so that it never waits on a missing file:

1. **Initialize all machines at the same time** (one terminal per VM).
2. **Generate the Root CA and both CSRs at the same time.** None of these
   steps depends on another machine's output.
3. From there, follow the certificate flow in order: Root CA signs the
   Intermediate CA, the Intermediate CA signs the server certificate, then
   Nginx and the Client.

```text
Phase 1  init everywhere ─────────────────────────────────  (parallel)
Phase 2  root key+cert │ intermediate key+CSR │ server key+CSR  (parallel)
Phase 3  Root CA signs the Intermediate CSR, distributes ca.crt
Phase 4  verify the Intermediate CA
Phase 5  Intermediate CA signs the server CSR, sends its certificate
Phase 6  verify the server certificate
Phase 7  Nginx            Phase 8-9  Client and direct validation
```

## 1. Prerequisites

Before starting, ensure that:

- All four VMs are installed and reachable.
- Static IP addresses are configured.
- `/etc/hosts` contains the hostname-to-IP mappings of all four machines.
- SSH login works between the VMs. The tool connects as `root`, so
  `PermitRootLogin` must allow it on the receiving machines. A password
  prompt is fine: each command shares one SSH connection and asks only once.
- Python 3 and OpenSSL are installed on the CA machines and the server.
- `curl` and OpenSSL are installed on the client.
- The project repository is available on `root-ca`, `intermediate-ca` and
  `server`.

Check OpenSSL:

```bash
openssl version
```

Check the CLI:

```bash
sudo ./pki.py --help
```

Useful options on any command:

- `-v` / `--verbose` shows the Python functions and the exact OpenSSL
  commands behind the operation.
- `-f` / `--force` replaces existing files when a step is repeated.
- `-s HOST` / `--send-to HOST` transfers the generated CSR or signed
  certificate to another lab machine (`root-ca`, `intermediate-ca`,
  `server` or `client`).

Each `init` also installs the SSH client configuration of the repository
(`configs/.ssh/config`) to `~/.ssh/config` and `/root/.ssh/config`, so the
lab hostnames resolve to the right address and login user.

Transfers need SSH access to the destination. Before any key is generated,
the tool checks the destination: it creates a missing destination directory
(owned by `root`, as `init` would) and an empty placeholder file, so connection
and permission problems appear immediately rather than after the passphrase
prompts. If the intended destination still cannot be used, the tool falls back
to `/tmp` and prints instructions for manual placement.

## 2. Initialize all machines

**Machines: `root-ca`, `intermediate-ca`, `server`** (at the same time)

Open one terminal per machine and run:

| Machine | Command |
|---|---|
| `root-ca` | `sudo ./pki.py root init` |
| `intermediate-ca` | `sudo ./pki.py intermediate init` |
| `server` | `sudo ./pki.py endentity init` |

The `client` needs no initialization.

Initializing every machine first means each one already has its
configuration and directories when the later `--send-to` transfers arrive.

On the **server**, set the address that goes into the certificate before
generating the CSR. Edit `/etc/pki-lab/endentity/role.conf` and set
`ip = 192.168.57.30` in the `[endentity]` section, then check it:

```bash
sudo ./pki.py show
```

Check the workspace on each machine:

```bash
sudo ./pki.py show
```

## 3. Generate the Root CA and both CSRs

**Machines: `root-ca`, `intermediate-ca`, `server`** (at the same time)

Each machine uses its own passphrase for its private key.

| Machine | Command | Result |
|---|---|---|
| `root-ca` | `sudo ./pki.py root gencert` | Encrypted Root CA key and self-signed certificate |
| `intermediate-ca` | `sudo ./pki.py intermediate gencsr --send-to root-ca` | Encrypted key and CSR, CSR sent to `root-ca:/root/pki/csr/` |
| `server` | `sudo ./pki.py endentity gencsr --send-to intermediate-ca` | Encrypted key and CSR with the IP SAN, CSR sent to `intermediate-ca:/root/pki/csr/` |

The CSR transfers only need the destination to be initialized (step 2).
They do not wait for the Root CA certificate.

Verify the Root CA (on `root-ca`):

```bash
sudo ./pki.py verify
```

Expected result: the Root CA certificate is present and its CA extensions
are correct.

![Root CA initialization](https://raw.githubusercontent.com/kmuratori/pki-lab/master/docs/images/root-ca.png)

Inspect the Intermediate CSR (on `intermediate-ca`):

```bash
openssl req -in /root/pki/csr/intermediate-ca.csr -noout -verify -subject
```

Inspect the server CSR (on `server`):

```bash
openssl req -in /root/pki/certs/endentity.csr -noout -verify -subject -text
```

The server CSR includes the configured IP address as a Subject Alternative
Name.

## 4. Sign the Intermediate CA CSR

**Machine: `root-ca`**

Sign the received Intermediate CA CSR and transfer the resulting
certificate back to the Intermediate CA:

```bash
sudo ./pki.py root sign /root/pki/csr/intermediate-ca.csr --send-to intermediate-ca
```

The Root CA validates the CSR signature before issuing the certificate.

Now distribute the Root CA certificate to the two machines that need it for
chain verification (the tool does not transfer it):

```bash
scp /root/pki/certs/ca.crt root@192.168.57.20:/root/pki/certs/
scp /root/pki/certs/ca.crt root@192.168.57.30:/root/pki/certs/
```

The Root CA is not needed again for the rest of the demo. Keep it offline
except when performing a signing ceremony.

## 5. Verify the Intermediate CA

**Machine: `intermediate-ca`**

Inspect the environment:

```bash
sudo ./pki.py show
```

Verify the Intermediate CA certificate and chain:

```bash
sudo ./pki.py verify
```

The Intermediate CA needs the Root CA certificate and its own certificate;
verification fails if either is missing. The Intermediate CA certificate
must chain back to the Root CA.

## 6. Sign the Server CSR

**Machine: `intermediate-ca`**

Sign the server CSR (received in step 3) and transfer the resulting
certificate to the server:

```bash
sudo ./pki.py intermediate sign /root/pki/csr/endentity.csr --send-to server
```

The Intermediate CA validates the CSR and issues a server certificate
using the server certificate profile.

The server also needs the Intermediate CA certificate to verify and to
build its full chain:

```bash
scp /root/pki/certs/intermediate-ca.crt root@192.168.57.30:/root/pki/certs/
```

## 7. Verify the Server Certificate

**Machine: `server`**

The server now holds all three certificates in `/root/pki/certs/`:
`ca.crt`, `intermediate-ca.crt` and `endentity.crt`.

Inspect the generated certificate:

```bash
sudo ./pki.py show
```

Verify the certificate chain:

```bash
sudo ./pki.py verify
```

The Endentity needs the Root CA certificate, the Intermediate CA
certificate and its own certificate; verification fails if one is missing.

The certificate should have:

- `CA:FALSE`
- `serverAuth` Extended Key Usage
- The expected IP Subject Alternative Name
- The Intermediate CA as issuer

## 8. Configure Nginx HTTPS

**Machine: `server`**

Install Nginx if it is not already installed:

```bash
sudo apk add nginx
```

Build the full chain, with the server certificate first:

```bash
sudo sh -c 'cat /root/pki/certs/endentity.crt /root/pki/certs/intermediate-ca.crt > /root/pki/certs/fullchain.crt'
```

The full chain contains:

1. The server certificate.
2. The Intermediate CA certificate.

The Root CA certificate is not included in the server's full chain.

Configure `ssl_certificate` (the full chain) and `ssl_certificate_key` (the
server private key). See **[Nginx](Nginx)** for the complete setup.

Note: the server private key is encrypted. Nginx cannot ask for the
passphrase when it is started as a service, so either provide it through
`ssl_password_file` (a root-only file) or start Nginx from a terminal that
can prompt for it.

## 9. Configure the Client

**Machine: `client`**

Obtain the Root CA certificate through a trusted transfer:

```bash
scp root@192.168.57.10:/root/pki/certs/ca.crt /tmp/root-ca.crt
```

The Client uses this certificate as its trust anchor.

Test HTTPS:

```bash
curl --cacert /tmp/root-ca.crt https://192.168.57.30/
```

The request should succeed if the certificate chain and server identity
are valid.

## 10. Validate the Certificate Directly

**Machine: `client`**

Verify the TLS connection and IP identity:

```bash
openssl s_client -connect 192.168.57.30:443 -CAfile /tmp/root-ca.crt -verify_ip 192.168.57.30
```

Expected result:

```text
Verification: OK
Verify return code: 0 (ok)
```

A connection using an incorrect IP identity should fail identity
verification.

## 11. Final Inspection

Run the environment inspection and verification commands on the
relevant machines:

```bash
sudo ./pki.py show
sudo ./pki.py verify
```

These commands provide an overview of the generated PKI files and
validate the configured PKI state.

## Demo Completion Checklist

- [ ] Root CA, Intermediate CA and Endentity initialized (at the same time).
- [ ] Root CA key and certificate generated.
- [ ] Intermediate CSR generated and transferred to the Root CA.
- [ ] Server CSR generated and transferred to the Intermediate CA.
- [ ] Intermediate CSR signed by the Root CA and certificate returned.
- [ ] Root CA certificate distributed to the Intermediate CA and the Server.
- [ ] Intermediate CA verified.
- [ ] Server CSR signed by the Intermediate CA and certificate returned.
- [ ] Intermediate CA certificate installed on the Server.
- [ ] Server certificate verified.
- [ ] Nginx configured for HTTPS with the full chain.
- [ ] Client trusts the Root CA.
- [ ] HTTPS connection succeeds.
- [ ] Server certificate chain and IP identity validate successfully.

---

**Security reminder:** Private keys remain on the machines that generate
them. Only CSRs and certificates are transferred between machines.
