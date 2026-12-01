für authentifizierung.  

Teilbaum: Organizational Unit (ou)
Domain Component dc
Organization o
Distinguished Name dn
Base-DN
object Class

`ldap-utils`
`ldapsearch`

LDAP Data Interchange Format - LDIF
`dn: ...`


```bash
ldapsearch -Hldap://<domain> -x -bdc=..,dc=com -D"user@here.com" -W 
# -x für simple authentication 
```


Suche mit UND-Verknüpfung
```
(&(sn=Muster)(givenname=Max))
```

ODER-Verknüpfung
```
(|(sn=Muster)(givenname=Max))
```

Wildcard
```
(&(sn=Muster)(givenname=M*))
```

Ldap Schema definiert welche Felder ein Objekt hat glaub ich.
Ldap OID (bisschen wie datentypen)