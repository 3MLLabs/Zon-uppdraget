# Spårbarhetslista – Team 7

- **D1:** In – Jump (172.20.1.2) → Server – TCP/22 – SSH – Ingen loggning.
- **D2:** In – CTF (172.20.1.10) → Server – TCP/22 – SSH – Ingen loggning.
- **D8:** In – Alla → Server – ICMP Echo Request – Max 5 paket/s – Ingen loggning.
- **D10:** In – CTF (172.20.1.10) → Server – TCP/80 – Ingen loggning.
- **D10:** In – CTF (172.20.1.10) → Server – TCP/7542 – Zonvakt – Ingen loggning.
- **Driftregel:** In – 172.20.1.1 → Server – TCP/80 – Ingen loggning.
- **Driftregel:** In – 172.20.1.142 → Server – TCP/7542 – Ingen loggning.

- **D3:** Ut – Server → DNS (185.12.64.1, 185.12.64.2) – TCP/UDP 53 – Ingen loggning.
- **D4:** Ut – Server → Internet – UDP/123 – NTP – Ingen loggning.
- **D5:** Ut – Server → Logserver (172.20.1.58) – TCP/514, 6514 – Ingen loggning.
- **D6:** Ut – Server → DHCP – UDP 68→67 – Ingen loggning.
- **D7:** Ut – Server → Internet – TCP/443 – DNF – Ingen loggning.
- **Test-Regel:** Ut – Server → APP (10.40.7.89) – TCP/29840 – Ingen loggning.
- **F1:** Ut – Server → WEBB (10.40.7.66) – TCP/443 – HTTPS – Ingen loggning.
- **F2:** Ut – Server → WEBB (10.40.7.66) – TCP/80 – HTTP – Ingen loggning.

- **Etablerad trafik:** In/Ut – `ct state established,related accept` – Tillåter etablerade och relaterade anslutningar.
- **Ogiltig trafik:** In – `ct state invalid drop` – Blockerar ogiltiga paket.
- **Loopback:** In/Ut – `iif lo accept` / `oif lo accept` – Tillåter lokal trafik.
- **INPUT standardregel:** In – `policy drop` – Blockerar övrig trafik – Loggning max 10/s.
- **OUTPUT standardregel:** Ut – `policy drop` – Blockerar övrig trafik – Loggning max 10/s.
- **FORWARD standardregel:** Forward – `policy drop` – Blockerar vidarebefordrad trafik – Ingen loggning.
