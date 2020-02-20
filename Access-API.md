# Access API

## GET user
### How to call it
http://localhost:8080/query/user

### How does the response look
```
{"authorities":[],"details":{"remoteAddress":"10.0.2.2","sessionId":"9044B784D16DB256313F8F878406875A"},"authenticated":true,"principal":{"username":"openvademo","enabled":true,"password":"$2a$11$O4LMKrxkYQcJA.V9HKA.EOqtbmJiYwH3jtxi86kadoF3x9w7ffs3u","authorities":null,"accountNonExpired":true,"accountNonLocked":true,"credentialsNonExpired":true},"credentials":null,"name":"openvademo"}
```
### Which response data fields are provided

See java.security.Principal for details

| field | description            |
|-----|-------------------|
|  remoteAddress| | 
|  sessionId | | 
|  authenticated|  | 
|  username|   | 
|  enabled| | 
|  password | | 
|  accountNonExpired| | 
|  accountNonLocked| |
|  credentialsNonExpired| |
|  credentials| |
|  name|  |
