```Uppdragsgivarens adressutrymme: 10.40.7.0/24
Alla zoner har gateway 10.40.7.1. Default deny in och ut på varje server (nftables).

+----------------------------------------------+
| KLIENTZON                                    |
| Subnät: 10.40.7.0/26                         |
| Gateway: 10.40.7.1                           |
| Klientdatorer: 10.40.7.2-10.40.7.62          |
+----------------------------------------------+
          |
          +-- HTTPS (TCP 443)  F1 ------------> Webbserver
          +-- HTTP  (TCP 80)   F2 ------------> Webbserver
          |   (omdirigering till HTTPS)
          |
          +-- BLOCKERAS ----------------------> Kunddatabas
                                                Applikationsserver


+----------------------------------------------+
| DMZ (WEBBZON)                                |
| Subnät: 10.40.7.64/29                        |
| Gateway: 10.40.7.1                           |
| Webbserver: 10.40.7.66                       |
+----------------------------------------------+
          |
          +-- TCP 8080  F3 -------------------> Applikationsserver
              (endast webbservern)


+----------------------------------------------+
| APPLIKATIONSZON                              |
| Subnät: 10.40.7.88/29                        |
| Gateway: 10.40.7.1                           |
| Applikationsserver: 10.40.7.89               |
+----------------------------------------------+
          |
          +-- TCP 5432 (PostgreSQL)  F4 ------> Kunddatabas


+----------------------------------------------+
| DATAZON                                      |
| Subnät: 10.40.7.72/29                        |
| Gateway: 10.40.7.1                           |
| Kunddatabas: 10.40.7.73                      |
+----------------------------------------------+
          ^
          |
          +-- Tillåten anslutning endast från
              applikationsservern (F4)


+----------------------------------------------+
| DRIFT (GEMENSAM INFRASTRUKTUR)               |
| Utanför kundens adressutrymme: 172.20.1.0/24 |
| Jump-server: 172.20.1.2                      |
| Loggserver:  172.20.1.58                     |
+----------------------------------------------+
          |
          +-- SSH (TCP 22)  D1 ---------------> Alla servrar
          |   (all inloggning går via jump)
          |
          ^-- Loggar över TLS (TCP 6514)  D5 -- från alla servrar
```