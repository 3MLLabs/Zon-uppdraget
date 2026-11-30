
Vi har valt att analysera elev-28 incident då den innehåller flest incidenter i tidsflödet. 

## Sammanfattning

En angripare har fått tillgång till en intern server i vårat nätverk och använder sig av den för att scanna portar för att hitta en anfallsvinkel. Angriparen försöker logga in till en annan server i vårat nätverk över SSH, som lyckas efter flera försök varpå angriparen får tillgång till ännu en intern server där data exfiltration över DNS via HTTPS påbörjas. 


## Vad hände i tidsordning?

| Tid (UTC) | Steg | Vad hände | Rad/Paket |
|---|---|---|---|
| Före fångststart | Första åtkomst (hypotes) | Angriparen fick kontroll över .112 | Ingen. Slutsats från att portscanningen kommer inifrån |
| 11:07:36.6 | 1 | Felkonfigurerad loggtjänst | 5–765 |
| 11:08:48.7 | 2 | HTTP | 55–64 |
| 11:09:15.9 | 3 | Port-scanning | 85–687 |
| 11:09:16.1 | 4 | Brute force | 91–687 |
| 11:09:39.7 | 5 | Lyckad SSH-inloggning | 690 |
| 11:09:45.0 | 6 | Lateral rörelse | 696–705 |
| 11:09:49.0 | 7 | DNS-exfiltration | 708–740 |


## Samlad korrelation mellan servrar

| Steg (huvudfall) | Huvudfall | Elev 40 | Elev 42 | Skillnad |
|---|---|---|---|---|
| Portskanning (T1046) | 11:09:15, paket 85–687 | 11:14:18–11:14:29, paket 85–529. 220 portar, bara 22 och 80 svarade | 11:16:05–11:16:16, paket 91–536 | |
| Brute force (T1110) | 11:09:16, paket 91–687 | 11:14:33–11:14:37, paket 533–ca 684. 17 försök | 11:16:19–11:16:23, paket 539–688 | |
| Lyckad inloggning | 11:09:39, paket 690 | 11:14:39, paket 685. Loggpost 11:14:41 (U8.3) | 11:16:26, paket 691–697 | |
| Lateral rörelse (T1021.004) | 11:09:45, paket 696–705 | 11:14:44, paket 694–703, till .108 | Ingen | |
| DNS-exfiltration (T1048) | 11:09:49, paket 708–740 | 11:14:47–11:14:50, paket 706–737 | 11:16:33–11:16:38, paket 700–733 | |
| *Felkonfiguration: port 1514* | 11:07:36–11:10:21, paket 5–765 | 11:12:41–11:15:16 UTC Var 5:e sekund, paket 5–761  | 11:14:14-11:17:14 | |

## Korrelation paketfångst – loggar

Tidsreferens: UTC från U8.1-scenario.pcap (huvudfall)

| Steg | Paket (tid UTC) | Loggpost (tid, källa, regel-ID) | Lucka? | Larmade vecka 6-detektionen? |
|---|---|---|---|---|
| Portskanning (T1046) | 11:09:15, paket 85–687 | Finns ej i Wazuh | Ja | Nej |
| Brute force (T1110) | 11:09:16, paket 91–687 | Finns ej i Wazuh | Ja | Ja |
| Lyckad inloggning | 11:09:39, paket 690 | 2026-11-18T11:09:43.805695+00:00, data.srcip 172.20.1.112, rule.mitre.id	T1078| Nej | Nej |
| Lateral rörelse (T1021.004) | 11:09:45, paket 696–705 | 2026-11-18T11:09:40.936925+00:00, data.srcip	172.20.1.112, rule.mitre.id	 T1021 | Nej | Nej |
| DNS-exfiltration (T1048) | 11:09:49, paket 708–740 | Finns ej | Ja | Nej |



## Förslag på ändringar

- Blockera port 443, så ingen HTTPS trafik kan komma in eller ut,
- Blockera port 80, så att ingen HTTP trafik kan komma in eller ut
- Blockera DNS
- Filtrera striktare mellan servrar och subnät hur SSH kan/får användas
- Implementera rate limiting för SSH login försök
