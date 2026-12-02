# Testprotokoll – elev-40 (webb, 10.40.7.66) – 27/11

Körs efter regeländringarna D4, D7 och F1 (se Verkligt_arbete/Flödestabell.md, Ändringslogg).

## Så fungerar test.sh
- Läser en testfall-fil, en rad i taget.
- Gör ett anslutningsförsök per rad (`/dev/tcp` med `timeout 3`).
- Tolkar svaret:
  - kod 0 = **öppen** (anslutningen gick igenom)
  - kod 124 = **tyst** (inget svar på 3 s, paketet släpps av drop)
  - annan kod = **avvisad** (RST, porten stängd)
- Skriver förväntat och faktiskt utfall bredvid varandra.

## Körning 1: utgående från elev-40
Kommando: `./test.sh testfall.csv | tee ~/resultat-2711.csv`

| id | Destination | Regel | Förväntat | Faktiskt | Tid | Stämmer |
|---|---|---|---|---|---|---|
| D5-till | 172.20.1.58:6514 | D5 logg TLS | öppen | öppen | 13 ms | Ja |
| D7-nek | 172.20.1.58:443 | D7 stänger interna nät | tyst | tyst | 3005 ms | Ja |
| UT80-nek | 172.20.1.58:80 | default deny ut | tyst | tyst | 3005 ms | Ja |
| D7-till | mirrors.rockylinux.org:443 | D7 dnf | öppen | öppen | 21 ms | Ja |

Resultat: 4 av 4 stämmer.
Tid 3005 ms = timeout 3 s, alltså tyst (drop). Kontroll: `journalctl -k -g ZON-UT-DROP` visar raderna mot 172.20.1.58.

## Körning 2: inkommande via jump
Kommando (på jump): `./test.sh testfall-jump.csv | tee ~/resultat-jump-2711.csv`

| id | Destination | Regel | Förväntat | Faktiskt | Tid | Stämmer |
|---|---|---|---|---|---|---|
| F1-borttagen | 2.28.97.87:443 | F1 borttagen | tyst | tyst | 3002 ms | Ja |
| F1-nek | 172.20.1.140:8080 | default deny in | tyst | tyst | 3002 ms | Ja |
| F2-till | 2.28.97.87:80 | F2 webb http | öppen | öppen | 5 ms | Ja |
| F2-nek | 172.20.1.140:23 | default deny in | tyst | tyst | 3002 ms | Ja |

Sammanfattning från test.sh: 4 testfall, 4 stämmer, 0 avviker.
Före ändringen gav F1-till "avvisad": regeln släppte in 443, men inget lyssnade, så servern svarade med RST. Nu är det tyst, eftersom nftables släpper paketet.

## Körning 3: inkommande från elev-28 (10.40.7.89)
Fil: `testfall-webb.csv`. Kört av Erik på elev-28, 30/11 kl. 13:19 UTC (jag loggar inte in på andras servrar).

| id | Port | Förväntat | Faktiskt | Tid | Stämmer |
|---|---|---|---|---|---|
| F1-borttagen | 443 | tyst | tyst | 3009 ms | Ja |
| F2-nek-app | 80 | tyst | tyst | 3008 ms | Ja |
| IN8080-nek | 8080 | tyst | tyst | 3006 ms | Ja |
| SSH-nek | 22 | tyst | tyst | 3011 ms | Ja |

**Vem stoppade trafiken?** Trafiken passerar två brandväggar: elev-28 ut och elev-40 in. Varje försök finns i en av loggarna (SYN + omsändning).

| Tid (UTC) | Port | Logg | Stoppad av |
|---|---|---|---|
| 13:19:39 | 443 | `nft-drop-in:` på elev-40 | elev-40 (F1 borttagen) |
| 13:19:42 | 80 | `nft-drop-out:` på elev-28 | elev-28 (default deny ut) |
| 13:19:45 | 8080 | `nft-drop-out:` på elev-28 | elev-28 (default deny ut) |
| 13:19:48 | 22 | `nft-drop-out:` på elev-28 | elev-28 (default deny ut) |

Observation: elev-28 släpper ut 443 mot teamnätet, och min server stoppar det. Det bevisar att F1 är borta även inifrån teamnätet.

Slutsats: elev-28:s D7 släpper troligen ut 443 till alla adresser. Den bör snävas in på samma sätt som min D7 (inte interna nät).

Erik körde också testet kl. 13:08 UTC med samma resultat.

## Ändring 30/11: nytt loggprefix
Loggprefixet heter nu `nft-drop-in: ` och `nft-drop-out: ` (teamets format för Wazuh). Där det står `ZON-UT-DROP` ovan gäller det testet 27/11, med det gamla namnet.

Test.sh kört igen 30/11 efter ändringen: 4 av 4 stämmer.

| id | Förväntat | Faktiskt | Tid |
|---|---|---|---|
| D5-till | öppen | öppen | 11 ms |
| D7-nek | tyst | tyst | 3006 ms |
| UT80-nek | tyst | tyst | 3010 ms |
| D7-till | öppen | öppen | 30 ms |

Kontroll: `sudo journalctl -k -g nft-drop-out` → 4 rader mot 172.20.1.58 (port 443 och 80, SYN och omsändning).

## Körning 4: 30/11 efter D7 och `ct state invalid drop` i ut
Ändringar (se Flödestabell.md, Ändringslogg 30/11):
- D7 släpper bara ut 443 till dl.rockylinux.org (146.75.122.132). Repo-filerna pekar på dl.rockylinux.org i stället för mirrorlist.
- `ct state invalid drop` tillagd i kedjan ut.

`testfall.csv` uppdaterad: D7-till testar nu dl.rockylinux.org, och ett nytt testfall D7-nek-inet testar att annan 443-trafik till internet stoppas.

Kommando (på elev-40): `./test.sh testfall.csv | tee ~/resultat-3011.csv`

| id | Destination | Regel | Förväntat | Faktiskt | Tid | Stämmer |
|---|---|---|---|---|---|---|
| D5-till | 172.20.1.58:6514 | D5 logg TLS | öppen | öppen | 19 ms | Ja |
| D7-nek | 172.20.1.58:443 | D7 bara dl.rockylinux.org | tyst | tyst | 3013 ms | Ja |
| UT80-nek | 172.20.1.58:80 | default deny ut | tyst | tyst | 3013 ms | Ja |
| D7-till | dl.rockylinux.org:443 | D7 dnf | öppen | öppen | 24 ms | Ja |
| D7-nek-inet | 1.1.1.1:443 | D7 bara dl.rockylinux.org | tyst | tyst | 3005 ms | Ja |

Resultat: 5 av 5 stämmer.

Kontroller:
- `sudo dnf makecache --refresh` → "Metadata cache created" (dnf fungerar).
- `sudo journalctl -k -g nft-drop-out | grep 1.1.1.1` → 2 rader 18:29:46–47, OUT=eth0, DPT=443 (SYN och omsändning).
- `sudo nft list chain inet zon ut` → `ct state invalid drop` är andra regeln.

Obs: mirrors.rockylinux.org:443 är också öppen, eftersom den har samma IP-adress som dl.rockylinux.org (146.75.122.132). Brandväggen ser IP-adresser, inte namn.

## Körning 5: 1/12, slutkedjan i CTF (U9.1–U9.3)
Syfte: visa att segmenteringen, loggkedjan och larmet fungerar i drift, som i demon. Ctf-servern gör testerna.

| Labb | Vad ctf testade | Resultat | Varför |
|---|---|---|---|
| U9.1 | Från 172.20.1.203: port 7540 ska stoppas, port 80 ska svara | Godkänd | 7540: D10 släpper bara in ctf (172.20.1.10), så policy drop stoppar .203. 80: ny regel D11 (se Flödestabell.md, ändringslogg 1/12). |
| U9.2 | En händelse på servern ska nå loggservern över TLS, och klockan ska vara synkad | Godkänd | `ss` visade anslutning till 172.20.1.58:6514. `chronyc tracking`: ntp3.hetzner.de, Leap status Normal. |
| U9.3 | 8 misslyckade SSH-inloggningar från 172.20.1.10 ska ge larm | Godkänd | 8 träffar (regel 5710) i Discover kl. 15:38. Monitorn T1110 larmade efter cirka 3 minuter. |

Lärdom: den första kontrollen av U9.3 direkt efter start gav "ingen monitor har larmat". Monitorn kör en gång per minut, så man måste vänta minst en körning.

## Körning 6: 2/12, F1 och F2 från klientservern
Ändring (se Flödestabell.md, ändringslogg 2/12): mod_ssl installerat på webbservern, httpd lyssnar på 443. F1 tillbaka, bara från klientzonen 10.40.7.0/26.
Syfte: Peters återkoppling. Testerna ska visa att regelverket både stoppar och släpper igenom rätt trafik. Testet körs från klientservern (10.40.7.2) av Sűstler.

| id | Källa | Destination | Regel | Förväntat | Faktiskt | Tid | Stämmer |
|---|---|---|---|---|---|---|---|
| F1-till | klient 10.40.7.2 | 10.40.7.66:443 | F1 https klient | öppen | öppen | 5 ms | Ja |
| F2-till | klient 10.40.7.2 | 10.40.7.66:80 | F2 http klient | öppen | öppen | 8 ms | Ja |

Resultat: 2 av 2 stämmer. Tillsammans med körning 4 (det som ska stoppas) visar testerna att regelverket både stoppar och släpper igenom rätt trafik.

Kontroller på webbservern: `ss -tlnp` → httpd på 443. `curl -k https://localhost/` → 200. `curl http://localhost/zon/kvitto.txt` → 200 (U7.2 fungerar efter uppdateringen).
