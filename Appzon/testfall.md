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

## Förklaringar

F1 är en regel för Klient -> Webb över TCP 443, och den testas här i fallet med App -> Webb, det är korrekt att den förväntas vara tyst och att den faktisk är tyst, då App blockerar utgående över 8080 med nft-drop-out. Apps D7 regel släpper ut 443, till Webb, men Webb blockerar detta på sin ingående nft-drop in, och därför stämmer båda.

F2 är en regel för Klient -> Webb över TCP 80, och den testas här i fallet med App -> Webb. Det är korrekt att den förväntas vara tyst då Apps utgående på port 80 blockeras av nft-drop-out förutom till loggservern. Port 22 blockeras på utgående på alla servrar.