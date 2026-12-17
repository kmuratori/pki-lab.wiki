# PKI Lab - Complete Demo

This page describes the complete PKI demonstration, from Root CA creation to
successful HTTPS certificate validation by the Client.

The lab uses four Alpine Linux virtual machines:

- `root-ca`
- `intermediate-ca`
- `server`
- `client`

## 1. Prerequisites

Before starting, ensure that:

- All four VMs are installed and reachable.
- Static IP addresses are configured.
- Hostnames resolve correctly.
- SSH is available for manual file transfers.
- Python 3 and OpenSSL are installed.
- The project repository is available on the relevant VMs.

Check OpenSSL:

```bash
openssl version
```

Check the CLI:

```bash
sudo ./pki.py --help
```

## 2. Initialize the Root CA

**Machine: `root-ca`**

Initialize the Root CA workspace:

```bash
sudo ./pki.py root init
```

Generate the Root CA private key and self-signed certificate:

```bash
sudo ./pki.py root gencert
```

The private key is encrypted with a passphrase.

Inspect the result:

```bash
sudo ./pki.py show
```

Verify the Root CA:

```bash
sudo ./pki.py verify
```

Expected result: the Root CA certificate is present and its CA extensions are
correct.

![Root CA initialization](https://raw.githubusercontent.com/<OWNER>/<REPO>/<BRANCH>/docs/images/root-ca.png)

## 3. Initialize the Intermediate CA

**Machine: `intermediate-ca`**

Initialize the Intermediate CA:

```bash
sudo ./pki.py intermediate init
```

Generate its private key and CSR:

```bash
sudo ./pki.py intermediate gencsr
```

Inspect the generated files:

```bash
sudo ./pki.py show
```

Verify the CSR:

```bash
openssl req -in /root/pki/csr/intermediate-ca.csr -noout -verify -subject
```

Transfer the CSR to the Root CA manually.

Example:

```bash
scp /root/pki/csr/intermediate-ca.csr root@<ROOT_CA_IP>:/tmp/
```

## 4. Sign the Intermediate CA CSR

**Machine: `root-ca`**

Sign the Intermediate CA CSR:

```bash
sudo ./pki.py root sign /tmp/intermediate-ca.csr
```

The Root CA validates the CSR signature before issuing the certificate.

Transfer the signed Intermediate CA certificate back to the Intermediate CA.

Example:

```bash
scp /root/pki/certs/intermediate-ca.crt \
    root@<INTERMEDIATE_CA_IP>:/root/pki/certs/
```

Also ensure the Root CA certificate is available on the Intermediate CA:

```bash
scp /root/pki/certs/ca.crt root@<INTERMEDIATE_CA_IP>:/root/pki/certs/
```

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

The Intermediate CA certificate must chain back to the Root CA.

## 6. Initialize the Endentity

**Machine: `server`**

Initialize the Endentity:

```bash
sudo ./pki.py endentity init
```

Before generating the CSR, check the configured server IP address:

```bash
sudo ./pki.py show
```

Generate the server private key and CSR:

```bash
sudo ./pki.py endentity gencsr
```

The CSR includes the configured IP address as a Subject Alternative Name.

Inspect the CSR:

```bash
openssl req -in /root/pki/certs/endentity.csr -noout -verify -subject -text
```

Transfer the CSR to the Intermediate CA:

```bash
scp /root/pki/certs/endentity.csr root@<INTERMEDIATE_CA_IP>:/tmp/
```

## 7. Sign the Server CSR

**Machine: `intermediate-ca`**

Sign the server CSR:

```bash
sudo ./pki.py intermediate sign /tmp/endentity.csr
```

The Intermediate CA validates the CSR and issues a server certificate using the
server certificate profile.

Transfer the signed certificate back to the Server:

```bash
scp /root/pki/certs/endentity.crt root@<SERVER_IP>:/root/pki/certs/
```

Ensure the Root and Intermediate CA certificates are available on the Server for
chain installation and verification.

## 8. Verify the Server Certificate

**Machine: `server`**

Inspect the generated certificate:

```bash
sudo ./pki.py show
```

Verify the certificate chain:

```bash
sudo ./pki.py verify
```

The certificate should have:

- `CA:FALSE`
- `serverAuth` Extended Key Usage
- The expected IP Subject Alternative Name
- The Intermediate CA as issuer

## 9. Configure Nginx HTTPS

**Machine: `server`**

Install Nginx if it is not already installed:

```bash
sudo apk add nginx
```

Configure the server certificate, private key, and full certificate chain.

The full chain contains:

1. The server certificate.
2. The Intermediate CA certificate.

The Root CA certificate is not included in the server's full chain.

See **[Nginx](Nginx)** for the complete setup.

## 10. Configure the Client

**Machine: `client`**

Obtain the Root CA certificate through a trusted transfer from the Root CA:

```bash
scp root@<ROOT_CA_IP>:/root/pki/certs/ca.crt /tmp/root-ca.crt
```

The Client uses this certificate as its trust anchor.

Test HTTPS:

```bash
curl --cacert /tmp/root-ca.crt https://192.168.57.30/
```

The request should succeed if the chain and server identity are valid.

## 11. Validate the Certificate Directly

**Machine: `client`**

Verify the TLS connection and IP identity:

```bash
openssl s_client -connect 192.168.57.30:443 \
    -CAfile /tmp/root-ca.crt -verify_ip 192.168.57.30
```

Expected result:

```text
Verification: OK
Verify return code: 0 (ok)
```

A connection using an incorrect IP identity should fail identity verification.

## 12. Final Inspection

Run the environment inspection and verification commands on the relevant
machines:

```bash
sudo ./pki.py show
sudo ./pki.py verify
```

These commands provide an overview of the generated PKI files and validate the
configured PKI state.

## Demo Completion Checklist

- [ ] Root CA initialized and generated.
- [ ] Intermediate CA initialized and generated.
- [ ] Intermediate CSR signed by Root CA.
- [ ] Intermediate certificate installed and verified.
- [ ] Endentity initialized and CSR generated.
- [ ] Server CSR signed by Intermediate CA.
- [ ] Server certificate installed.
- [ ] Nginx configured for HTTPS.
- [ ] Client trusts the Root CA.
- [ ] HTTPS connection succeeds.
- [ ] Server certificate chain and IP identity validate successfully.

---
