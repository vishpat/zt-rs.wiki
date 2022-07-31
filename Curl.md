```
curl -X POST http://localhost:8080/auth/token -d '{"name": "bob"}' -H 'Content-Type: application/json' | base64 -d > secret.enc
openssl pkeyutl -decrypt -inkey ldap/private-key-bob.pem -in secret.enc
```