# Leveranslista

## Läsanvisning

- Uppdragets syfte: Kundens internnät var platt, alla servrar nådde varandra och loggarna låg kvar lokalt på varje maskin. Uppdraget var att dela upp nätet i zoner, samla loggarna centralt och kunna larma på och utreda händelser i efterhand.
- Vad teamet har byggt: Zoner med default deny i nftables på varje värd (Hetzners router filtrerar inte mellan subnäten), loggning över TLS till en central loggserver, larm och playbooks i Wazuh samt härdning av servrarna.
- Rekommenderad läsordning: 1) Beslutsunderlaget, 2) adressplanen och flödestabellen, 3) regelverk och spårbarhetslista per zon, 4) testprotokoll och loggstrategi, 5) detektioner, playbooks och incidentrapport, 6) härdningsrapporter och metodbilagor. Allt nås från innehållsförteckningen i `README.md`.

## Statusförklaring

- K – Finns och är komplett.
- O – Finns men är ofullständig.
- S – Saknas.
- V – Finns i flera motstridiga versioner.

Alla leveranser som inte har status K ska
dokumenteras i rättningslistan.

## 1. Leveranslista

| Nr | Leverans | Sökväg | Ansvarig | Status |
|---|---|---|---|---|
| 1 | Tillgångsförteckning med klassning | `Databaszon/klassificeringslista` | Victor (har lämnat teamet) | O |
| 2 | Trafikbaslinje | `Webbzon/Trafikbaslinje.md`, `Appzon/trafikbaslinje.md` + `Appzon/2baslinje-appzon.pcap`, `Klientzon/trafikbaslinje.md` + `Klientzon/baslinje-klientzon.pcap` | Martin, Erik L., Sustler | K |
| 3 | IP-adressplan | `Verkligt_arbete/adressplan.md` | Victor (har lämnat teamet) | V |
| 4 | Zonmodell med flödestabell | `Verkligt_arbete/Flödestabell.md` (gällande), `Appzon/lateralindelning.md`. Äldre versioner: `Appzon/Flödestabell.md`, `Webbzon/flödestabell-labb.md` | Martin, Erik L. | V |
| 5 | Regelverk med spårbarhetslista | `Appzon/zon.nft` + `Appzon/Spårbarhetslista.md`, `Webbzon/Zon.nft` + `Webbzon/spårbarhet.md`, `Klientzon/nftables` + `Klientzon/sparbarhetslista.md` | Erik L. (App), Martin (Webb), Sustler (Klient) | K |
| 6 | Testprotokoll med verifieringsskript | `Appzon/testscript.sh` + `Appzon/testscript utfall.md`, `Webbzon/test.sh` + `Webbzon/Testprotokoll-2711.md`, `Klientzon/testscript.sh` + `Klientzon/testscript utfall.md`, `Verkligt_arbete/testfall.md` | Erik L., Martin, Sustler | K |
| 7 | Loggstrategi | Urval och motivering: `Appzon/Loggkällekarta.md`, `Webbzon/Loggkällekarta.md`, `Klientzon/loggkallor.md`. Vidarebefordran, kryptering och lagringstid: skyddsbeskrivningarna (rad 8), avsnitt 2-3. Beslut: `Verkligt_arbete/Beslutunderlag.md` B5-B6 | Erik L., Martin, Sustler | K |
| 8 | Skyddsbeskrivning av loggkedjan | `Appzon/skyddsbeskrivning.md`, `Webbzon/skyddsbeskrivning.md`, `Klientzon/skyddbeskrivning.md` | Erik L., Martin, Sustler | K |
| 9 | Detektioner (minst fyra) | `Webbzon/Milstolpe 6 elev40 wazuh.md` (avsnitt 1: T1110, TA0008, T1548.003, T1562.004), `Webbzon/Korrelation-elev40.md` | Martin | K |
| 10 | Playbooks – en per detektion | `Webbzon/Milstolpe 6 elev40 wazuh.md` (avsnitt 3) | Martin | K |
| 11 | Härdningsrapport | `Appzon/Härdningsrapport.md`, `Webbzon/Härdningsrapport elev-40.md`, `Klientzon/Hardeningreport.md` | Erik L., Martin, Sustler | K |
| 12 | Incidentrapport | `Appzon/Milstolpe 8 – Utredd incident med tidslinje.md` | Erik L. | K |
| 13 | Beslutsunderlag med beslutslista | `Verkligt_arbete/Beslutunderlag.md` | Martin | K |
| 14 | Metodbilaga för AI-stöd | `Appzon/Metodbilaga.md`, `Webbzon/Metodbilaga elev-40.md`, `Klientzon/Metodbilaga.md` | Erik L., Martin, Sustler | K |
| 15 | Demons körschema | `Appzon/talarordning team 7 mössorna-1.pdf` | Teamet | K |
| 16 | Innehållsförteckning och rättningslista | `README.md`, `Leveranslista.md` (detta dokument) | Erik L. | K |

## 2. Korsningstabell

Adressplanen är källan. Zonmodell och regelverk
ska överensstämma med denna.

En rad per nät, inga tomma celler.

Regel-id hänvisar till `Verkligt_arbete/Flödestabell.md`. D1-D8 och D10 gäller alla servrar. Databasservern finns kvar i nätet men saknar ansvarig sedan Victor lämnade teamet.

| Nät | Zon | Regler in | Regler ut | Regelverkets placering | Tillgångsklass |
|---|---|---|---|---|---|
| 10.40.7.0/26 (server .2) | Klient | D1, D2, D8, D10 | F1, F2, D3-D7 | `Klientzon/nftables` | Hög K |
| 10.40.7.64/29 (server .66) | Webb (DMZ) | F1, F2, D1, D2, D8, D9, D10, D11 | F3, D3-D7 | `Webbzon/Zon.nft` | Medel T |
| 10.40.7.88/29 (server .89) | App | F3, D1, D2, D8, D9, D10 | F4, D3-D7 | `Appzon/zon.nft` | Hög R |
| 10.40.7.72/29 (server .73) | Databas | F4, D1, D2, D8, D10 | D3-D7 | `Databaszon/brandvägg` | Hög K |

### Kontrollpunkter

- [x] Varje nät tillhör en zon.
- [x] Varje zon har minst ett nät.
- [x] Varje flöde motsvaras av en regel och tvärtom.
- [x] Reglerna pekar på befintliga adresser och portar.
      Kontrollerat 3/12 mot adressplan och flödestabell: alla IP-adresser och portar i regelfilerna finns där.
- [ ] Portarna motsvarar lyssnande tjänster.
      App kontrollerad 3/12 med `ss -tlnp`: 22 (sshd), 80 (httpd) och 7528 (zonvakt) lyssnar. 8080 (F3) har ingen tjänst, eftersom regeln är förberedd för kundens applikation som inte ingår i uppdraget. Klient kontrollerad 3/12: 22 och 7542 lyssnar och är de enda inkommande portarna i regelverket (80 lyssnar men blockeras av default deny). Webb ej kontrollerad.
- [ ] Privata trafikflöden filtreras av värdbrandväggen.
      Delvis: webb, app och klient har default deny i nftables. Databasservern har ingen ansvarig sedan Victor lämnade teamet, så teamet har inte kunnat kontrollera att dess regelverk är laddat.
- [x] Adressplanen motsvarar den faktiska miljön.
- [x] Testprotokollet är uppdaterat under vecka 9.
      Senaste commit för testresultaten: app, klient och webb 2/12.
- [x] Förväntade och faktiska testresultat är daterade.
      Daterade genom Git-commits (2/12). Webbzonens protokoll har även datum i filen.

## 3. Rättningslista

Här dokumenteras identifierade brister,
avvikelser och genomförda rättningar.

| Dokument | Vad var fel? | Vad gjordes? | Vem? | Klart |
|---|---|---|---|---|
| `Databaszon/klassificeringslista` | Klassar zoner, inte enskilda tillgångar. Motivering saknas för varje nivå. | Ej åtgärdat. | Teamet | Nej |
| Trafikbaslinje | Fanns bara för webbzonen. Klientzonen har en fångst men ingen skriftlig baslinje. | Skriftliga baslinjer för app- och klientzonen tillagda 3/12. | Erik L., Sustler | Ja |
| `Verkligt_arbete/Flödestabell.md`, `Appzon/Flödestabell.md`, `Webbzon/flödestabell-labb.md` | Flödestabellen finns i flera versioner som skiljer sig åt: F1 och Databas är strukna i Appzon-versionen men inte i den andra, D4 och D9 har olika mål, D10-D11 finns bara i den ena. | `Verkligt_arbete/Flödestabell.md` vald som gällande och är den enda som länkas från README 3/12. De andra versionerna ligger kvar i zonmapparna. | Teamet | Nej |
| Databaszonen | Servern (10.40.7.73) finns kvar i nätet och F4 används, men README och B1 anger att databaszonen har utgått, och servern saknar ansvarig sedan Victor lämnade teamet. | Ej åtgärdat. En ansvarig ska utses och README/B1 stämmas av mot flödestabellen. | Teamet | Nej |
| `Verkligt_arbete/Flödestabell.md` (D4) | D4 skulle vara lika på alla servrar men reglerna skilde sig: webbzonen tillät NTP bara mot 213.239.239.166, app- och klientzonen mot alla mål. Trafikbaslinjen för appzonen visade NTP mot 213.239.239.165. | 3/12: app- och klientzonens regler låsta till 213.239.239.165 (den server chrony använder enligt `chronyc -n sources`). D4 i flödestabellen anger nu målet per server. | Erik L., Sustler | Ja |
| `Klientzon/nftables` vs flödestabellen | D5 öppnar tcp/514 (okrypterad syslog) och 6514, men flödestabellen anger bara 6514 och B6 anger att loggar skickas krypterat. | 3/12: port 514 borttagen, D5 tillåter nu bara tcp/6514. rsyslog skickar över TLS (gtls) på 6514 enligt `Klientzon/50-tls.conf`. | Sustler | Ja |
| `Verkligt_arbete/adressplan.md` | Adressplanen visar fyra zoner (Klient, DMZ, App, Data), vilket stämmer med nätet, men beslutsunderlaget (B1) anger tre zoner. | Ej åtgärdat. B1 behöver förklara hur zonerna räknas eller uppdateras. | Teamet | Nej |
| Demons körschema | Saknades i repot, fanns bara i Canvas-inlämningen (steg 1). | Talarordningen uppladdad till repot 3/12. | Erik L. | Ja |
| `Legacy filer/` | Äldre versioner av bl.a. tillgångar och trafikbaslinje ligger kvar. | Ej åtgärdat. | Teamet | Nej |

## 4. Individuella bidrag

| Teammedlem | Dokument och avsnitt | Uppgifter på projektbrädan | Del i demon |
|---|---|---|---|
| Erik L. (3MLLabs) | Appzon (regelverk, test, loggning, härdning, incidentrapport, metodbilaga), `README.md` | Ingen projektbräda användes, fördelning per zon enligt commits | Del 2, 4 min (4:30-8:30): loggning och larm i Wazuh, bevis 2 (ett försök som släpps igenom och larmar) |
| Martin (Martincj98) | Webbzon (regelverk, test, trafikbaslinje, detektioner, playbooks, härdning), beslutsunderlag, flödestabell | Ingen projektbräda användes, fördelning per zon enligt commits | Del 1, 4 min 30 sek (0:00-4:30): zonindelningen, bevis 1 (trafik som stoppas av segmenteringen) |
| Sustler (eriksustler-debug) | Klientzon (regelverk, test, loggning, triage, härdning, metodbilaga) | Ingen projektbräda användes, fördelning per zon enligt commits | Del 3, 4 min 30 sek (8:30-13:00): hantering av larmet enligt playbook (bevis 3), kvarstående risker, överlämning till drift, repots uppbyggnad och AI-användning |
| Victor (har lämnat) | Databaszon (klassificeringslista), adressplan, tidig flödestabell och loggkällekarta | Ingen projektbräda användes, fördelning per zon enligt commits | Deltog inte |

Individuella bidrag ska vara spårbara genom
Git-commits och namngivna dokumentationsavsnitt.

## 5. Mottagartest

- [x] All dokumentation går att hitta från innehållsförteckningen.
- [x] Läsanvisningen beskriver uppdraget och lösningen.
- [ ] Inga motstridiga dokumentversioner finns.
- [ ] En tekniker kan förstå och förvalta miljön
      utan att behöva kontakta teamet.
      Ej uppfyllt: databasservern (10.40.7.73) saknar ansvarig och README anger att zonen har utgått fast servern är i drift. Se rättningslistan.
