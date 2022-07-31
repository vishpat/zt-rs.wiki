```
ldapsearch -H ldap://localhost:389 -D uid=jwt,ou=service,dc=openmicroscopy,dc=org -w secret -b dc=openmicroscopy,dc=org "(&(objectClass=groupOfNames)(member=uid=alice,ou=users,dc=openmicroscopy,dc=org))"
```