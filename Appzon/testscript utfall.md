## Utfall App
```
id,forvantat,faktiskt
F1-nek-app,tyst,tyst (3008 ms)
F1-nek,tyst,tyst (3009 ms)
F2-nek-app,tyst,tyst (3010 ms)
F2-nek,tyst,tyst (3007 ms)
F4-till,open,open (10 ms)
F4-nek,tyst,tyst (3005 ms)
D3-till,open,open (11 ms)
D5-till,open,open (12 ms)
D7-till,open,open (32 ms)
```

### Apps CSV
```
id,kalla,destination,port,protokoll,riktning,forvantat,faktiskt
F1-nek-app,elev-28,10.40.7.66,443,tcp,ut,tyst,tyst
F1-nek,elev-28,10.40.7.66,8080,tcp,ut,tyst,tyst
F2-nek-app,elev-28,10.40.7.66,80,tcp,ut,tyst,tyst
F2-nek,elev-28,10.40.7.66,22,tcp,ut,tyst,tyst
F4-till,elev-28,10.40.7.73,5432,tcp,ut,open,open
F4-nek,elev-28,10.40.7.73,22,tcp,ut,tyst,tyst
D3-till,elev-28,185.12.64.1,53,tcp,ut,open,open
D5-till,elev-28,172.20.1.58,6514,tcp,ut,open,open
D7-till,elev-28,dl.rockylinux.org,443,tcp,ut,open,open
```


## Utfall Klient
```
id,forvantat,faktiskt
F1-till,open,open (6 ms)
F2-till,open,open (4 ms)
F1-nek,tyst,tyst (3003 ms)
F2-nek,tyst,tyst (3003 ms)
F3-nek-klient,tyst,tyst (3003 ms)
F4-nek-klient,tyst,tyst (3003 ms)
```

### Klients CSV
```
id,kalla,destination,port,protokoll,riktning,forvantat,faktiskt
F1-till,elev-42,10.40.7.66,443,tcp,in,open,open
F2-till,elev-42,10.40.7.66,80,tcp,in,open,open
F1-nek,elev-42,10.40.7.66,8080,tcp,in,tyst,tyst
F2-nek,elev-42,10.40.7.66,22,tcp,in,tyst,tyst
F3-nek-klient,elev-42,10.40.7.89,8080,tcp,in,tyst,tyst
F4-nek-klient,elev-42,10.40.7.73,5432,tcp,in,tyst,tyst
```
## Utfall Webb
```
id,forvantat,faktiskt
F3-till,avvisad,avvisad (19 ms)
F3-nek,tyst,tyst (3006 ms)
F4-nek-webb,tyst,tyst (3007 ms)
D5-till,open,open (10 ms)
D7-nek,tyst,tyst (3008 ms)
UT80-nek,tyst,tyst (3005 ms)
D7-till,open,open (37 ms)
D7-nek-inet,tyst,tyst (3010 ms)
```

### Webbs CSV
```
id,kalla,destination,port,protokoll,riktning,forvantat,faktiskt
F3-till,elev-40,10.40.7.89,8080,tcp,ut,avvisad,avvisad 
F3-nek,elev-40,10.40.7.89,22,tcp,ut,tyst,tyst
F4-nek-webb,elev-40,10.40.7.73,5432,tcp,ut,tyst,tyst
D5-till,elev-40,172.20.1.58,6514,tcp,ut,open,open
D7-nek,elev-40,172.20.1.58,443,tcp,ut,tyst,tyst
UT80-nek,elev-40,172.20.1.58,80,tcp,ut,tyst,tyst
D7-till,elev-40,dl.rockylinux.org,443,tcp,ut,open,open
D7-nek-inet,elev-40,1.1.1.1,443,tcp,ut,tyst,tyst
```
