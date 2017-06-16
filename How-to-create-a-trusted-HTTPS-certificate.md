Tested on Chrome on macOS. 

## Summary

1. Create an openssl config file, save it as `openssl-san.cnf`.

    ```
    [req]
    req_extensions = v3_req
    distinguished_name = req_distinguished_name
    prompt = no

    [ req_distinguished_name ]

    C = GB
    ST = SomeState
    L = SomeCity
    O = SomeOrg
    CN = mbp.local

    [ v3_req ]

    # Extensions to add to a certificate request

    basicConstraints = CA:FALSE
    keyUsage = nonRepudiation, digitalSignature, keyEncipherment
    subjectAltName = @alt_names

    [alt_names]
    DNS.1 = mbp.local
    ```

1. Create a private key

    `$ openssl genrsa -out private-key.pem 2048`

1. Create a Certificate Request
    * Must be SHA256 (Chrome)
    
    `$ openssl req -new -nodes -sha256 -key private-key.pem -out mbp.local-csr.pem -config openssl-san.cnf`

1. Create a self-signed certificate
    * Must be SHA256 (Chrome)
    * Must explicitly pass `-extfile` and `extensions` in order for the extensions to copy from the certificate request to the certificate. See [here](https://mta.openssl.org/pipermail/openssl-users/2016-January/002764.html).

    `$ openssl x509 -req -sha256 -in mbp.local-csr.pem -signkey private-key.pem -out mbp.local-cert.pem -extfile openssl-san.cnf -extensions v3_req`

1. Set macOS to always trust the certificate. 

    1. Open Keychain Assistant
    1. Import the certificate
    1. Open it and select "Always trust"

1. Launch lws

    ```
    $ lws --key private-key.pem --cert mbp.local-cert.pem
    Serving at https://mbp.local:7990, https://127.0.0.1:7990, https://192.168.0.100:7990
    ```
