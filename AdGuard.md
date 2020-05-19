*** Draft ***

## Before 

# Docker

https://github.com/AdguardTeam/AdGuardHome/wiki/Docker
```:8120```

# Config

### Upstream DNS servers
```
https://dns10.quad9.net/dns-query
```
### Bootstrap DNS servers
```
9.9.9.10
149.112.112.10
2620:fe::10
2620:fe::fe:10
```

## After
### Upstream DNS servers
```
tls://1.1.1.1
```
### Bootstrap DNS servers
```
1.1.1.1
1.0.0.1
```