# Trafikbaslinje – klientzonen

Baslinje baserad på fångst i klientzonen. Används som referens för att känna igen normal trafik och upptäcka avvikelser.

| Fält      | Värde                                                              |
| --------- | ------------------------------------------------------------------ |
| Värd      | 172.20.1.142 (publik 2.28.111.243, observerad i NTP-trafik)        |
| Fångstfil | `baslinje-klientzon.pcap` (288 385 byte)                           |
| Tid       | 2026-11-25 13:50:57–14:04:35 (serverns tid), cirka 13 min 38 s     |
| Kommando  | Ej dokumenterat i fångsten                                         |
| SHA-256   | `0c079e062dc10d82c109c7401e982aac715dba5885fc8e90ac8b0d7c92bbb8db` |

## 1. Vad finns?

`tshark -r baslinje-klientzon.pcap -q -z io,phs`

| Protokoll | Paket |
|---|---|
| Totalt | 1879 |
| SSH | 1614 |
| TLS | 48 |
| HTTP | 0 |
| NTP | 2 |
| ARP | 2 |
| DNS | 0 |

## 2. Vilka pratar? – normal trafik

`tshark -r baslinje-klientzon.pcap -q -z conv,tcp` och `-z conv,udp`

| # | Flöde | Port | Paket | Vad | Regel |
|---|---|---|---|---|---|
| B1 | jump (172.20.1.2) → 172.20.1.142 | tcp/22 | 1634 (804 ← / 830 →) | SSH-session från jump för drift/administration | – |
| B2 | jump (172.20.1.2) → 172.20.1.142 | tcp/22 | 146 (76 ← / 70 →) | Kortare SSH-session från jump | – |
| B3 | 172.20.1.142 → loggserver (172.20.1.58) | tcp/6514 | 95 (47 ← / 48 →) | Loggöverföring över TLS | – |
| B4 | 172.20.1.142 (publik 2.28.111.243) → tidsserver (213.239.239.164) | udp/123 | 2 (1 + 1) | NTP, tidssynkronisering | – |
| B5 | Lokalt nät | ARP | 2 | Adressupplösning på lokalt nät | – |

## 3. Slutsatser

- Trafiken domineras av SSH från jump-servern (172.20.1.2) till klienten (172.20.1.142) på port 22. Detta är den tydligaste normala trafiktypen i fångsten.
- **Ingen DNS på cirka 13,5 minuter.** DNS-frågor till okända domäner eller oväntad DNS-volym bör ses som avvikelse.
- **Ingen HTTP-trafik.** Oväntad okrypterad webbtrafik kan vara en avvikelse beroende på miljön.
- **Loggar går till 172.20.1.58 på tcp/6514 över TLS.** Trafik till andra loggportar (t.ex. 1514) eller andra destinationer bör undersökas.
- **SSH kommer från jump-servern (172.20.1.2).** SSH från andra interna adresser eller oväntade källor är en avvikelse.
- Inga externa inkommande anslutningar observerades i fångsten.

## 4. Vad baslinjen inte visar

- Bara en fångst på cirka 13 minuter och 38 sekunder. Sällan förekommande trafik (uppdateringar, DHCP, schemalagda jobb, backup, användarinitierad trafik) kan saknas.
- Ingen belastning eller användaraktivitet utöver det som skedde under fångstperioden.
- Innehållet i krypterade sessioner (SSH, TLS) kan inte inspekteras i denna baslinje.
- Fångsten visar inte om den observerade trafiken är auktoriserad policy – den beskriver bara vad som faktiskt sågs.
