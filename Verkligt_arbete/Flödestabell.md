# Flödestabell – team 7

Adressplanen för nätet team-7-mössorna (10.40.7.0/24).
Allt som inte står här nekas av default deny, i både inkommande och utgående riktning.

## Zoner och adresser

| Zon | Subnät | Server | Ansvarig |
|---|---|---|---|
| Klient | 10.40.7.0/26 | 10.40.7.2 | Sűstler |
| Webb | 10.40.7.64/29 | 10.40.7.66 | Martin |
| Databas | 10.40.7.72/29 | 10.40.7.73 | Victor |
| App | 10.40.7.88/29 | 10.40.7.89 | Erik |

Alla subnät har gateway 10.40.7.1. Trafiken mellan zonerna går genom Hetzners
virtuella router, som inte filtrerar och som molnbrandväggen inte ser.
Zonseparationen görs därför med nftables på varje värd.

## F-regler – flöden mellan zoner

Riktningen anges sett från målservern. Varje F-rad blir två nft-regler med samma id:
**in** på målservern och **ut** på källservern.

| Id | Riktning | Källa | Mål | Proto/port | Beslut | Motivering |
|---|---|---|---|---|---|---|
| F1 | in | Klient 10.40.7.0/26 | Webb 10.40.7.66 | tcp/443 | tillåt | Användarna når webbtjänsten krypterat (https). Webbservern kör mod_ssl med eget certifikat sedan 2/12. Bara från klientzonen, inte från internet. |
| F2 | in | Klient 10.40.7.2 | Webb 10.40.7.66 | tcp/80 | tillåt | Användarna når webbtjänsten (http) |
| F3 | in | Webb 10.40.7.66 | App 10.40.7.89 | tcp/8080 | tillåt | Webbservern anropar applikationen; bara webbzonen behöver nå appen |
| F4 | in | App 10.40.7.89 | Databas 10.40.7.73 | tcp/5432 | tillåt | Bara applikationen ska läsa och skriva data; databasen är den känsligaste tillgången |

## D-regler – driftflöden (samma på alla servrar)

| Id | Riktning | Källa | Mål | Proto/port | Beslut | Motivering |
|---|---|---|---|---|---|---|
| D1 | in | jump 172.20.1.2 | min server | tcp/22 | tillåt | All inloggning går via jump |
| D2 | in | ctf 172.20.1.10 | min server | tcp/22 | tillåt | Kursens kontrolltjänst för CTF-labbarna |
| D3 | ut | min server | 185.12.64.1, 185.12.64.2 | tcp+udp/53 | tillåt | DNS-uppslag |
| D4 | ut | min server | Hetzners NTP – webb: 213.239.239.166, app och klient: 213.239.239.165 | udp/123 | tillåt | Tidssynk (NTP), krävs för spårbara loggar.
| D5 | ut | min server | log 172.20.1.58 | tcp/6514, tcp/80 | tillåt | Loggar till den gemensamma loggservern (6514, TLS). Port 80 för att hämta CA-certifikatet
| D6 | ut | min server (udp/68) | DHCP (udp/67) | udp | tillåt | DHCP-förnyelse på alla nätkort |
| D7 | ut | min server | dl.rockylinux.org 146.75.122.132 | tcp/443 | tillåt | Paketuppdateringar (dnf). Repo-filerna pekar på dl.rockylinux.org (baseurl) i stället för mirrorlist, så dnf använder alltid samma server. All annan 443 ut nekas. Byter servern adress slutar uppdateringarna fungera tills regeln ändras. |
| D8 | in | valfri | min server | icmp echo-request, max 5/s | tillåt | Felsökning med ping |
| D9 | in | ctf 172.20.1.10 | Webb 10.40.7.66, App 10.40.7.89 | tcp/80 | tillåt | Kursens kontroll hämtar webbsidan /zon/ (U7.2) |
| D10 | in | ctf 172.20.1.10 | min server | tcp/7540 | tillåt | Kursens kontroll når zonvakt (U7.3). Porten är 7500 + elevnummer. |
| D11 | in | kontrolladress 172.20.1.203 | Webb 10.40.7.66 | tcp/80 | tillåt | Kursens kontroll U9.1 ansluter från en annan intern adress än jump och ctf. Bara den adressen, bara port 80, bara på webbservern. |

## Ändringslogg

| Datum | Id | Ändring | Kontroll |
|---|---|---|---|
| 27/11 | D4 | Från "internet" till bara 213.239.239.166 | `chronyc burst 2/2` → svar kommer igenom |
| 27/11 | D7 | Från "internet" till internet utom interna nät | `dnf makecache --refresh` fungerar. Test mot 172.20.1.58:443 → tyst. |
| 27/11 | F1 | Borttagen på webbservern | `ss -tlnp` → inget på 443. `nft list chain inet zon in` → ingen dport 443. |
| 30/11 | D7 | Från "internet utom interna nät" till bara dl.rockylinux.org (146.75.122.132). Repo-filerna: mirrorlist → baseurl https://dl.rockylinux.org. | `dnf makecache --refresh` fungerar. Test mot 1.1.1.1:443 → tyst + `nft-drop-out:`. test.sh 5/5. |
| 30/11 | – (kedjan ut) | `ct state invalid drop` tillagd i kedjan ut, som i kedjan in | `nft list chain inet zon ut`. test.sh 5/5. |
| 30/11 | – (loggning) | Loggprefix `ZON-IN-DROP`/`ZON-UT-DROP` → `nft-drop-in:`/`nft-drop-out:` (teamets format för Wazuh) | `journalctl -k -g nft-drop-out`. TA0008-monitorn larmade på test. |
| 1/12 | D11 | Ny regel: 172.20.1.203 får nå webbservern på tcp/80 (ctf U9.1) | `nft -c -f` utan fel. `kontrollera U9.1 stopp=7540 slapp=80` → 80 svarar, 7540 stoppas. |
| 2/12 | F1 | Tillbaka efter Peters återkoppling (F1 och F2 ska vara tillåtna från klienten). mod_ssl installerat, httpd lyssnar på 443 med eget certifikat. Regeln gäller bara klientzonen 10.40.7.0/26. httpd uppdaterad 8.6 → 8.9 (krävdes av mod_ssl). | `ss -tlnp` → httpd på 443. `curl -k https://localhost/` → 200. `/zon/kvitto.txt` → 200 (U7.2 fungerar). `nft -c` utan fel. Test från klienten: se testprotokollet. |
| 2/12 | – (testfall) | Testfall har bytt namn: `F1-borttagen` → `F1-nek-app` (testfall-webb.csv) och `F1-nek-inet` (testfall-jump.csv). `F1-nek` (port 8080) → `IN8080-nek-jump`. | Samma förväntade utfall som förut: tyst. F1 släpper bara in klientzonen. |
