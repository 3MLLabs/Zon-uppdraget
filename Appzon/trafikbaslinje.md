# Trafikbaslinje appzonen (elev-28)

**Server:** applikationsservern, 10.40.7.89 i det privata nätet (172.20.1.128 i labbnätet)
**Underlag:** `Appzon/2baslinje-appzon.pcap`, cirka 10 minuter normal drift
**Kommando:** `tshark -r 2baslinje-appzon.pcap -q -z conv,ip`

## 1. Vad finns?

| Adress | Vad det är |
|---|---|
| 172.20.1.128 | Applikationsservern (labbnätet) |
| 172.20.1.2 | Jump-servern |
| 172.20.1.58 | Loggservern |
| 172.31.1.1 | Hetzners gateway |
| 213.239.239.165 | Hetzners NTP-server |
| 2.28.140.1 | Serverns publika adress |

## 2. Vilka pratar?

| Konversation | Paket | Data | Tid | Tolkning | Regel |
|---|---|---|---|---|---|
| jump 172.20.1.2 ↔ server | 176 | 19 kB, lika mycket åt båda hållen | 1,8 s | SSH-inloggning via jump | D1 |
| server ↔ logg 172.20.1.58 | 166 | 64 kB, varav 58 kB från servern till loggservern | 528 s, hela fångsten | Loggar skickas till central loggserver | D5 |
| server ↔ gateway 172.31.1.1 | 2 | 691 B | 0,02 s | DHCP (förfrågan och svar) | D6 |
| server ↔ 213.239.239.165 | 2 | 192 B | 0,003 s | NTP-tidssynk | D4 |

## 3. Slutsatser

- Normal trafik är liten och förutsägbar med en SSH-session, ett normalt loggflöde, DHCP och NTP.
- Loggflödet till 172.20.1.58 pågår under hela fångsten och är det största flödet.

## 4. Vad baslinjen inte visar

- **F3** (webb → app tcp/8080) och **F4** (app → databas tcp/5432) syns inte. Ingen applikationstrafik förekom under fångsten.
- Ingen **DNS** (D3) och inga paketuppdateringar (D7) syns.
- Fångsten är cirka 10 minuter vid ett tillfälle och visar inte variation över dygnet.
