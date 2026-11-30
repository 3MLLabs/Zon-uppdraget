
## Vad finns?

![description](bilder/inneholl.png)

## Vilka pratar? 

![description](bilder/convs.png)

## Vad är normalt?

Pcap undanhålls pga maskeringskrav

## Vad avviker?

### 1. .102 kopplar mot .128 över port 80
xxx.xx.x.102 kopplar mot xxx.xx.x.128 över port 80, då ingen HTTP finns i baslinjen.

- **Tid:** 11:08:48.7–11:08:49 UTC
- **Paketnummer:** 55–64
- **Säkerhet:** Hög
- **Bedömning:** Ofarligt

### 2. Portscanning från .112
- **Filter:** `tcp.flags.syn==1 && tcp.flags.ack==0 && ip.src==xxx.xx.x.112`
- **Tid:** 11:09:15.9–11:09:39.6 UTC
- **Paketnummer:** 85–687
- **Säkerhet:** Hög
- **Bedömning:** Aktivt anfall enligt T1046

### 3. .128 kopplar mot .58 över port 1514
xxx.xx.x.128 kopplar mot xxx.xx.x.58 över port 1514, vilket avviker från baslinjen.

- **Filter:** `ip.src == xxx.xx.x.128 and ip.dst == xxx.xx.x.58`
- **Tid:** 11:07:36.6–11:10:21.6 UTC
- **Paketnummer:** 5–765
- **Säkerhet:** Hög
- **Bedömning:** Felkonfigurerad loggtjänst som använder fel port för att skicka loggar till loggservern

### 4. .128 kopplar mot .116 över SSH
xxx.xx.x.128 kopplar mot xxx.xx.x.116 över port 22 TCP, vilket avviker från baslinjen.

- **Filter:** `ip.src == xxx.xx.x.128 and ip.dst == xxx.xx.x.116`
- **Tid:** 11:09:45.03–11:09:45.2 UTC
- **Paketnummer:** 696–705
- **Säkerhet:** Hög
- **Bedömning:** Lateral rörelse enligt T1021

### 5. .128 kopplar mot .1 över DNS
xxx.xx.x.128 kopplar mot xxx.xx.x.1 över port 53 UDP, vilket avviker från baslinjen.

- **Filter:** `ip.src == xxx.xx.x.128 and ip.dst == xxx.xx.x.1`
- **Tid:** 11:09:49.0–11:09:52.8 UTC
- **Paketnummer:** 708–740
- **Säkerhet:** Hög
- **Bedömning:** Exfiltration av data enligt T1048

### 6. .112 SSH till .128
- **Tid:** 11:09:39.702971 UTC
- **Paketnummer:** 690
- **Säkerhet:** Hög
- **Bedömning:** Lyckad inloggning till .128 enligt T1078, baserat på TCP segment length

### 7. Brute force-försök från .112
- **Filter:** `ip.src == xxx.xx.x.112 and ip.dst == xxx.xx.x.128 and tcp.dstport == 22 and tcp.flags.syn == 1 and tcp.flags.ack == 0`
- **Tid:** 11:09:16.1–11:09:39 UTC
- **Paketnummer:** 91–687
- **Säkerhet:** Hög
- **Bedömning:** Brute force-inloggningsförsök enligt T1110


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



### Dömda AI-förslag

| AI-hypotes | Vad jag kontrollerade | Dom | Varför |
|---|---|---|---|
| 1. SYN-scan från .112 | Intervallet och portarna som mottog enbart SYN | Stämmer | Metoden följer mönstret av portscanning |
| 2. Lösenordsgissning | Flera misslyckade SSH anslutningar mot .128 från .112 | Stämmer | Flera olika inloggningsförsök över SSH |
| 3. Lyckad inloggning  | Length på paketet | Stämmer | Längden tyder på att mer data har skickats efter försök till SSH anslutning gjorts |
| 4. Lateral rörelse .128 → .116 | Vad som .128 kopplat sig mot | Stämmer | .128 ska inte koppla upp sig mot .116 via SSH |
| 5. DNS-tunnel/exfiltration | DNS uppslag | Stämmer | Flera olika DNS uppslag över 443 till okönda subdomäner tyder på DNS Tunneling |
| 6. Övervakningen fungerar inte (port 1514) | Försök att kontakta .58 som misslyckas | Stämmer | Flera olika försök vid exakta intervall pekar på felkonfigurering |
| 7. HTTP-trafiken är normal | Vad som hämtades | Stämmer | Kopplar upp sig mot vanliga sidor |





