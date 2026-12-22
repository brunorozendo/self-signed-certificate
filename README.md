# self signed certificate

Self-signed certificate for local development or intranet

I tried to keep the extensions as faithful as possible, instead of using *.pem indiscriminately.



 - *.pkcs8 = key 
 - *.cnf &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= some file with  key/value properties
 - *.csr   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= certificate signing request
 - *.crt   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= certificate
 - *.jks   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;= type of TrustStore
 - *.p12   &nbsp;&nbsp;&nbsp;&nbsp;= type of keystore

Keys are **ECDSA P-384**: accepted by browsers, Java, Node and nginx, and the interim curve Mozilla
recommends over P-256 while the web moves to post-quantum cryptography
([Mozilla, December 2026](https://blog.mozilla.org/en/mozilla/post-quantum-transition/)).
Not Ed25519: browsers refuse Ed25519 server certificates (Chromium: `ERR_SSL_VERSION_OR_CIPHER_MISMATCH`;
Firefox closed its support request as WONTFIX).

### Step 1 - Create CA
###### it generate: key, self signed certificate
```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 -out ca/ca.pkcs8
openssl req -x509 -new -nodes -key ca/ca.pkcs8 -days 3650 -config ca/certificate_signing_request.cnf -out ca/ca.crt
```

The CA is **name-constrained** (`nameConstraints` in [ca/certificate_signing_request.cnf](ca/certificate_signing_request.cnf)):
it can only sign certificates for `localhost`, `*.local.dev` and the short names used below.
Your machine trusts this CA, so without that line anyone holding `ca/ca.pkcs8` could make a certificate
your browser accepts for **any** site, your bank included. Keep `ca/ca.pkcs8` private anyway,
and add a name to the constraint before you use it in a `509_v3.cnf`.

### Step 2 create certificates

The app certificates last 825 days: macOS/iOS reject server certificates valid for longer,
or without `extendedKeyUsage = serverAuth` (set in each `509_v3.cnf`).

#### Step 2.1 - Application 1: Java
###### it generate: key, signed request, certificate, keystore, TrustStore

```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 -out java/java.pkcs8
openssl req -new -key java/java.pkcs8 -out java/java.csr -config java/certificate_signing_request.cnf
openssl x509 -req -in java/java.csr -CA ca/ca.crt -CAkey ca/ca.pkcs8  -out java/springboot.crt -days 825 -extfile java/509_v3.cnf
openssl pkcs12 -export -in java/springboot.crt -inkey java/java.pkcs8 -name java.brunorozendo.com -out java/java.p12
keytool -importkeystore  -destkeystore java/java.jks -srckeystore java/java.p12 -srcstoretype PKCS12
```

#### Step 2.2 - Application 2: Node/React/Angular
###### it generate: key, signed request, certificate

```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 -out node/node.pkcs8
openssl req -new -key node/node.pkcs8 -out node/node.csr -config node/certificate_signing_request.cnf
openssl x509 -req -in node/node.csr -CA ca/ca.crt -CAkey ca/ca.pkcs8  -out node/react.crt -days 825 -extfile node/509_v3.cnf
```

#### Step 2.3 - Application 3: Nginx
###### it generate: key, signed request, certificate

```bash
openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 -out nginx/nginx.pkcs8
openssl req -new -key nginx/nginx.pkcs8 -out nginx/nginx.csr -config nginx/certificate_signing_request.cnf
openssl x509 -req -in nginx/nginx.csr -CA ca/ca.crt -CAkey ca/ca.pkcs8  -out nginx/nginx.crt -days 825 -extfile nginx/509_v3.cnf
```

Check that everything chains to the CA:

```bash
openssl verify -CAfile ca/ca.crt java/springboot.crt node/react.crt nginx/nginx.crt
```

### Step 3 - install the CA on the machine

Only the CA: the app certificates are trusted through it.

#### Example MacOS 

```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ca/ca.crt
```


** After install go to keystore e make sure the CA is marked as trusted

![alt text](./img/mac_not_trusted.png)
![alt text](./img/mac_trusted.png)


#### Example Linux Fedora

```bash
sudo cp ca/ca.crt  /etc/pki/ca-trust/source/anchors/brunorozendo_ca.pem
sudo update-ca-trust
```



### Step 4: Running

#### Step 4.1 - Java/Springboot

the are two options for spring boot

#### Step 4.1.1 - Java/Spring boot option 1
```yaml
server:
  port: 8443
  ssl:
    certificate: classpath:springboot.crt
    certificate-private-key: classpath:java.pkcs8
```

#### Step 4.1.2 - Java/Spring boot option 2
```yaml
server:
  port: 8443
  ssl:
    key-store: classpath:java.jks
    key-store-password: adm123
    key-alias: java.brunorozendo.com
```

#### Step 4.2 - Node/React/Angular

```json
"scripts": {
   "start": "HTTPS=true SSL_CRT_FILE=./react.crt SSL_KEY_FILE=./node.pkcs8 react-scripts start",
}
```

#### Step 4.3 - Nginx with docker

```bash
docker run --name my-custom-nginx-with-https \
   -v ./nginx/nginx.crt:/etc/ssl/nginx.crt:ro \
   -v ./nginx/nginx.pkcs8:/etc/ssl/nginx.pkcs8:ro \
   -v ./nginx/nginx.conf:/etc/nginx/conf.d/https.conf:ro \
   -p 3000:443 \
   nginx
```
