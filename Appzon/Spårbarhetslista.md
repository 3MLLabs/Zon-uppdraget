# Spårbarhetslista – elev-28 (app, 10.40.7.89)

| Rad-id | Riktning | Källa | Mål | Proto/port | Lager | Regelns identifierare | Loggar? |
|---|---|---|---|---|---|---|---|
| D1 | in | jump 172.20.1.2 | elev-28 | tcp/22 | värd | "D1 SSH from Jump" | nej |
| D2 | in | ctf 172.20.1.10 | elev-28 | tcp/22 | värd | "D2 SSH from CTF" | nej |
| F3 | in | webb 10.40.7.66 | elev-28 | tcp/8080 | värd | "F3 webb till app" | nej |
| D8 | in | alla | elev-28 | icmp echo, max 5/s | värd | "D8 ping" | nej |
| 4.5 | in | ctf 172.20.1.10 | elev-28 | tcp/29840 | värd | "4.5 Accept" | nej |
| 4.5 | in | alla övriga | elev-28 | tcp/29840 | värd | "4.5 Drop all but CTF" | **ja** ("nft-drop-in ") |
| 4.5 | in | alla | elev-28 | tcp/21162 | värd | "4.5 Rejected" (reject) | **ja** ("nft-reject-in ") |
| 7.2 | in | ctf 172.20.1.10 | elev-28 | tcp/80, 7528 | värd | "7.2 Kvitto och zonvakt" | nej |
| D3 | ut | elev-28 | 185.12.64.1, .2 | udp+tcp/53 | värd | "D3 DNS" | nej |
| D4 | ut | elev-28 | internet | udp/123 | värd | "D4 NTP" | nej |
| D5 | ut | elev-28 | log 172.20.1.58 | tcp/80, 6514 | värd | "D5 logg till log" | nej |
| D6 | ut | elev-28 | DHCP | udp 68→67 | värd | "D6 DHCP" | nej |
| D7 | ut | elev-28 | internet | tcp/443 | värd | "D7 dnf" | nej |
| F4 | ut | elev-28 | databas 10.40.7.73 | tcp/5432 | värd | "F4 app till databas" | nej |
| – | in | etablerad/relaterad | elev-28 | – | värd | ct state established,related accept | nej |
| – | in/ut | loopback | elev-28 | – | värd | iif/oif "lo" accept | nej |
| – | in | ogiltiga paket | elev-28 | – | värd | ct state invalid drop | nej |
| – | in | allt annat | elev-28 | – | värd | policy drop + "nft-drop-in: " (max 10/s) | **ja** |
| – | ut | elev-28 | allt annat | – | värd | policy drop + "nft-drop-out: " (max 10/s) | **ja** |
| – | forward | – | – | – | värd | policy drop (servern routar inte) | nej |

