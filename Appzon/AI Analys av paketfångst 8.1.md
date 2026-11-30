# Analys av paketfångst – U8.1-scenario.pcap

**Server:** xxx.xx.x.128  
**Underlag:** Protocol Hierarchy, TCP Conversations, DNS tree (tshark)

---

## Tidslinje (observationer)

| Tid (s) | Vad | Källa → mål |
|---|---|---|
| 3–168 | En anslutning var 5:e sekund, 1 frame åt varje håll, 54 bytes (ingen payload) | .128 → .58:**1514** |
| 19, 45, 75, 98, 160 | HTTP-anslutningar, alla exakt lika stora (619 bytes) | .115/.107/.102/.110/.104 → .128:80 |
| 102.8–113.9 | Ungefär 200 anslutningar till portar 1–1023 i slumpad ordning, alla från **samma källport 44000** | .112 → .128 |
| 102.95 / 113.56 | Port 22 och 80 får 3 frames, de andra portarna 2 | .112:44000 → .128 |
| 118.9–122.4 | 15 korta SSH-anslutningar, ungefär 0,2 s var, en ny ungefär var 0,25:e sekund | .112 → .128:22 |
| 126.5 | En SSH-session på **17,8 s** och 5,4 KB, mycket längre än de andra | .112 → .128:22 |
| 131.9 | **Servern själv** startar en SSH-anslutning till en annan värd | .128 → .116:22 |
| ~139.6 | En skur DNS-förfrågningar: 14 TXT och 4 A, namn med 4+ nivåer, upp till 34 tecken | okänd källa |

---

## Hypoteser

1. **SYN-scan från .112.** Fast källport, lågportsintervallet och 2 frames per stängd port (SYN, sedan RST) stämmer med en stealth-/SYN-scan, troligen `nmap -sS` med fast källport (`-g 44000`). Att port 22 och 80 får 3 frames (SYN, SYN/ACK, RST) tyder på att det är de **öppna** portarna.
2. **Lösenordsgissning eller enumerering mot SSH.** 15 snabba anslutningar i jämn takt ser automatiserat ut, till exempel Hydra. De är dock väldigt små (~1,1 KB), vilket nästan är för lite för en fullständig key exchange. Alternativet är att det var banner grabbing eller en scanner som ssh-audit eller `nmap -sV`.
3. **Lyckad inloggning.** Sessionen kl. 126.5 skiljer sig från de andra: längre och mer data.
4. **Lateral movement/pivot.** 5 sekunder efter den sessionen startar .128 själv en SSH-anslutning till .116. Det kan betyda att angriparen använder den komprometterade servern för att gå vidare.
5. **DNS-tunnel, C2 eller exfiltration.** TXT-förfrågningar med långa namn i flera nivåer, i en skur kort efter intrånget, är ett klassiskt mönster (t.ex. dnscat2 eller iodine). Det kan också vara legitimt, som SPF/DKIM-uppslag eller ACME, men tidpunkten är misstänkt.
6. **Övervakningen fungerar inte.** Port 1514 är standardporten för Wazuh-agenten. Ett frame åt varje håll utan payload, var 5:e sekund, ser ut som SYN följt av RST. Det skulle betyda att agenten på .128 inte når sin manager på .58, och att inga loggar skickades under attacken. Det kan också vara något annat, så det behöver kontrolleras.
7. **HTTP-trafiken ser normal ut.** Identiska storlekar från olika klienter tyder på health checks eller vanliga besök på samma lilla sida. Den verkar orelaterad, men kolla User-Agent.

> **Förbehåll:** nästan alla konversationer har exakt 10 frames, även SSH-sessionen på 17,8 s. Det är ovanligt för riktig trafik och tyder på en genererad eller förenklad labbfångst. Bekräfta därför hypoteserna mot själva paketen.

---

## Display-filter

Byt `x.x.x` mot det riktiga nätprefixet.

### Portscan

Alla scanpaket (fast källport):
```
tcp.srcport == 44000
```
SYN från scannern:
```
ip.src == x.x.x.112 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```
Öppna portar (servern svarar SYN/ACK):
```
ip.src == x.x.x.128 && tcp.flags.syn == 1 && tcp.flags.ack == 1 && tcp.dstport == 44000
```
Stängda portar (servern svarar RST):
```
ip.src == x.x.x.128 && tcp.flags.reset == 1
```

### SSH

Nya SSH-anslutningar:
```
tcp.dstport == 22 && tcp.flags.syn == 1 && tcp.flags.ack == 0
```
Klientens version-sträng (kan avslöja verktyget, t.ex. libssh):
```
ssh.protocol
```
Den långa sessionen:
```
tcp.port == 59665
```
SSH efter t = 126 s:
```
ssh && frame.time_relative >= 126
```

### Pivot

```
ip.src == x.x.x.128 && ip.dst == x.x.x.116
```
```
ip.addr == x.x.x.116
```

### DNS

TXT-förfrågningar (typ 16):
```
dns.qry.type == 16
```
Innehållet i TXT-svaren:
```
dns.txt
```
Endast förfrågningar (visar vem som frågar och vilken resolver):
```
dns && dns.flags.response == 0
```
Långa namn:
```
len(dns.qry.name) > 25
```
DNS efter t = 139 s:
```
dns && frame.time_relative >= 139
```

### Wazuh-agenten (port 1514)

```
tcp.port == 1514
```
```
tcp.port == 1514 && tcp.flags.reset == 1
```

### HTTP

```
http.request
```
```
http.user_agent
```
```
http.response.code
```

---

## tshark-kommandon

Båda kommandona läser bara fångstfilen och ändrar ingenting. `-T fields -e` skriver bara ut de valda fälten.

DNS TXT med tid, källa, namn och innehåll:
```bash
tshark -r U8.1-scenario.pcap -Y "dns.qry.type==16" -T fields -e frame.time_relative -e ip.src -e dns.qry.name -e dns.txt
```

SSH-klienternas version-strängar:
```bash
tshark -r U8.1-scenario.pcap -Y "ssh.protocol" -T fields -e ip.src -e tcp.srcport -e ssh.protocol
```

---

## Nästa steg

Börja med att verifiera hypotes 6 (port 1514) och hypotes 5 (DNS TXT). Om båda stämmer har angriparen sannolikt agerat utan att det loggades, och skickat ut data den vägen.