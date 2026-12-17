# Nginx - HTTPS Server Configuration

This page describes how to configure Nginx to serve HTTPS using the certificate
issued by the lab's Intermediate CA.

The Nginx server runs on the `server` VM, which acts as the Endentity.

## 1. Prerequisites

Before configuring Nginx, ensure that:

- The server private key has been generated locally.
- The server CSR has been signed by the Intermediate CA.
- The signed server certificate has been transferred back to the Server.
- The Intermediate CA certificate is available on the Server.
- The Root CA certificate is available for local verification.

The example server IP is:

```text
192.168.57.30
```

Replace it if your network configuration differs.

## 2. Install Nginx

**Machine: `server`**

Install Nginx:

```bash
sudo apk add nginx
```

Check the installed version:

```bash
nginx -v
```

## 3. Prepare the TLS Files

Create the Nginx SSL directory:

```bash
sudo mkdir -p /etc/nginx/ssl
```

The server needs:

- `endentity.key` - server private key.
- `fullchain.crt` - server certificate followed by the Intermediate CA
  certificate.

The private key must remain on the Server.

Copy the generated server private key into the Nginx SSL directory:

```bash
sudo cp /root/pki/private/endentity.key /etc/nginx/ssl/endentity.key
```

Create the full certificate chain:

```bash
cat /root/pki/certs/endentity.crt \
    /root/pki/certs/intermediate-ca.crt \
    | sudo tee /etc/nginx/ssl/fullchain.crt > /dev/null
```

Set permissions:

```bash
sudo chown root:nginx /etc/nginx/ssl/endentity.key && \
    sudo chmod 640 /etc/nginx/ssl/endentity.key && \
    sudo chmod 644 /etc/nginx/ssl/fullchain.crt
```

**Important:** The full chain contains the server certificate and Intermediate
CA certificate. Do not append the Root CA certificate.

## 4. Nginx Configuration

The repository contains the demo configuration files:

```text
demo/nginx/
├── nginx.conf
├── pki-demo.conf
├── default.conf
└── index.html
```

These files provide the Nginx configuration and demonstration web page.

The HTTPS virtual host uses:

| Setting | Value |
|---|---|
| Listen port | `443` |
| Server name | `192.168.57.30` |
| Certificate | `/etc/nginx/ssl/fullchain.crt` |
| Private key | `/etc/nginx/ssl/endentity.key` |
| Web root | `/var/www/pki-demo` |
| Index | `index.html` |

Review the repository configurations before installing them.

## 5. Install the Demo Configuration

Create the web root:

```bash
sudo mkdir -p /var/www/pki-demo
```

Copy the demonstration page:

```bash
sudo cp demo/nginx/index.html /var/www/pki-demo/index.html
```

Install the Nginx configuration files according to the layout used by the VM:

```bash
sudo cp demo/nginx/pki-demo.conf /etc/nginx/http.d/pki-demo.conf
```

Keep the existing default HTTP configuration unless the lab setup explicitly
requires changing it.

## 6. Validate and Start Nginx

Test the configuration:

```bash
sudo nginx -t
```

Start Nginx:

```bash
sudo rc-service nginx restart
```

Check the service:

```bash
sudo rc-service nginx status
```

If the configuration test succeeds, Nginx should be able to serve the HTTPS
virtual host.

**Note:** The generated server private key is encrypted. Nginx may request its
passphrase when starting or reloading. This is an operational limitation to
account for during the demo.

## 7. Test HTTPS Locally

From the Server:

```bash
curl -k https://192.168.57.30/
```

This checks that HTTPS is being served, but `-k` disables certificate
verification. It is not a trust-validation test.

## 8. Validate from the Client

**Machine: `client`**

First, try connecting without explicitly providing the Root CA certificate:

```bash
curl https://192.168.57.30/
```

If the Root CA is not installed in the system trust store, the request is
expected to fail because the issuer is not trusted.

Now provide the Root CA certificate:

```bash
curl --cacert /tmp/root-ca.crt https://192.168.57.30/
```

The request should succeed if the certificate chain and IP identity are valid.

## 9. Verify with OpenSSL

Run:

```bash
openssl s_client -connect 192.168.57.30:443 \
    -CAfile /tmp/root-ca.crt -verify_ip 192.168.57.30
```

Expected result:

```text
Verification: OK
Verify return code: 0 (ok)
```

This confirms that the Client can validate the server certificate against the
Root CA and that the certificate identity matches the requested IP.

## 10. Important Trust Considerations

- The server sends the server certificate and Intermediate CA certificate.
- The Root CA certificate is kept as the Client's trust anchor.
- The Client validates the certificate chain.
- The Client also validates the server identity against the requested IP.
- `curl -k` is only a connectivity check; it does not prove certificate trust.
- A certificate issued by a trusted CA can still fail validation if its SAN does
  not match the requested hostname or IP.

## 11. Troubleshooting

| Symptom | Possible cause |
|---|---|
| Nginx config test fails | Invalid configuration or wrong file path |
| Nginx cannot read the private key | Incorrect ownership or permissions |
| Nginx asks for a passphrase | The server private key is encrypted |
| Client reports an issuer error | Root CA is not trusted |
| Client reports an IP mismatch | Requested IP differs from the SAN |
| HTTPS works with `-k` only | Connectivity works, validation fails |

## 12. Repository Configuration Files

The configuration files used in this demonstration are maintained in:

- `demo/nginx/nginx.conf`
- `demo/nginx/pki-demo.conf`
- `demo/nginx/default.conf`
- `demo/nginx/index.html`

---
