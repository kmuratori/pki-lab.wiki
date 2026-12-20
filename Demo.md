# PKI Lab - Demo

This demo follows the complete PKI workflow, from Root CA creation
to a working HTTPS server.

The lab uses four Alpine Linux VMs:

- `root-ca`
- `intermediate-ca`
- `server`
- `client`

## 1. Initialize the machines

**On `root-ca`:**

```sh
sudo ./pki.py root init
sudo ./pki.py root gencert
sudo ./pki.py verify
```

**On `intermediate-ca`:**

```sh
sudo ./pki.py intermediate init
```

**On `server`:**

```sh
sudo ./pki.py endentity init
```

The client does not need a PKI role or initialization. It will only
trust the Root CA certificate.

## 2. Generate and sign the Intermediate CA certificate

**On `intermediate-ca`:**

Generate the Intermediate CA CSR and send it to the Root CA:

```sh
sudo ./pki.py intermediate gencsr -f -s root-ca
```

**On `root-ca`:**

Sign the received CSR and send the certificate back to the
Intermediate CA:

```sh
sudo ./pki.py root sign /root/pki/csr/intermediate-ca.csr -f -s intermediate-ca
```

**On `intermediate-ca`:**

Copy the Root CA certificate from `root-ca`:

```sh
sudo scp root-ca:/root/pki/certs/ca.crt /root/pki/certs/
```

Verify the Intermediate CA setup:

```sh
sudo ./pki.py verify
```

At this point, the Intermediate CA has its signed certificate and
the Root CA certificate needed to verify its chain.

## 3. Generate and sign the server certificate

**On `server`:**

Generate the server CSR and send it to the Intermediate CA:

```sh
sudo ./pki.py endentity gencsr -f -s intermediate-ca
```

**On `intermediate-ca`:**

Sign the received CSR and send the certificate back to `server`:

```sh
sudo ./pki.py intermediate sign /root/pki/csr/endentity.csr -f -s server
```

**On `server`:**

Copy the Root CA certificate:

```sh
sudo scp root-ca:/root/pki/certs/ca.crt /root/pki/certs/
```

Copy the Intermediate CA certificate:

```sh
sudo scp intermediate-ca:/root/pki/certs/intermediate-ca.crt /root/pki/certs/
```

Verify the server certificate and its chain:

```sh
sudo ./pki.py verify
```

The server now has its private key, signed certificate, and both CA
certificates required to build the certificate chain.

## 4. Prepare the TLS certificate files

**On `server`:**

Create the directory used by Nginx:

```sh
sudo mkdir -p /etc/nginx/ssl
```

Install the server private key with restricted permissions:

```sh
sudo install -o root -g nginx -m 640 /root/pki/private/endentity.key /etc/nginx/ssl/endentity.key
```

Combine the server certificate and Intermediate CA certificate into
the full chain file:

```sh
sudo cat /root/pki/certs/endentity.crt /root/pki/certs/intermediate-ca.crt | sudo tee /etc/nginx/ssl/fullchain.crt >/dev/null
```

Set the certificate file permissions:

```sh
sudo chmod 644 /etc/nginx/ssl/fullchain.crt
```

The order matters: the server certificate comes first, followed by
the Intermediate CA certificate. The Root CA certificate is not
included in the server's full chain; clients use it as their trust
anchor.

## 5. Configure and run the HTTPS server

**On `server`:**

- Configure Nginx to use:
  - `/etc/nginx/ssl/endentity.key`
  - `/etc/nginx/ssl/fullchain.crt`
- Enable the HTTPS virtual host.
- Restart Nginx:
```
sudo rc-service nginx restart
```
- Check that the HTTPS service is running.

Capture a screenshot showing the Nginx HTTPS configuration and service
status.

## 6. Configure client trust

**On `client`:**

Copy the Root CA certificate from `root-ca`:

```sh
sudo scp root-ca:/root/pki/certs/ca.crt /tmp/root-ca.crt
```

The client uses this certificate as its trust anchor. It does not need
the server's private key or a client certificate for this demo.

Test the HTTPS connection:

```sh
curl --cacert /tmp/root-ca.crt https://192.168.57.30/
```

Expected response:

```text
HTTPS is working!
```

Capture a screenshot showing the successful HTTPS request.

## 7. Screenshots checklist

1. Root CA initialized and Root CA certificate generated.
2. Intermediate CA CSR generated, signed, and returned.
3. Intermediate CA chain verified.
4. Server CSR generated, signed, and returned.
5. Server certificate and complete chain verified.
6. TLS certificate files prepared and Nginx HTTPS service running.
7. Client successfully accessing the HTTPS server.