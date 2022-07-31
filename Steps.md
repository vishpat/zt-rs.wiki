## Start LDAP server
```
cd ldap
./server.sh
```

## Generate and add SSL certs to LDAP
```
./certs.sh
```

## Get the JWT token

```
curl -X POST http://localhost:8080/auth/token -d '{"name": "bob"}' -H 'Content-Type: application/json' | base64 -d > secret.enc
openssl pkeyutl -decrypt -inkey ldap/private-key-bob.pem -in secret.enc
```