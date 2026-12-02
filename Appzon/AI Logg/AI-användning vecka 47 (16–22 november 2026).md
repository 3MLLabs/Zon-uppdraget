# AI-användning vecka 47 (16–22 november 2026)


AI användes 19 gånger under vecka 47, i momenten SELinux (vecka 7: föreläsningar, labb, zonvakt och workshop 1–2), Zonuppdraget (nftables och git) och förberedelser inför den muntliga valideringen.

## Logg

| Datum | Moment | Min fråga | AI förklarade | Egen insats |
| --- | --- | --- | --- | --- |
| 2026-11-22 | Muntlig validering, söndagsquiz | Quiz ur minnet på kursmålen. | Rättade mina svar om SELinux-etiketter, nftables, TCP/IP, ATT&CK och NIST 800-61. | Svarade ur minnet, ifrågasatte AI:ns svar och kontrollerade själv med cat och semanage på elev-28. |
| 2026-11-21 | Muntlig validering, förhörsrunda | Förhör mig på de delar jag är osäker på. | Rättade svar om RST, ARP, ssh\_port\_t, nft-syntax och ATT&CK-taktiker. | Svarade på åtta frågor utan anteckningar, räknade /26 och skrev semanage-kommandot själv. |
| 2026-11-20 | Zonuppdraget, nftables | Vad gör chain forward i min nftables-config? | forward gäller trafik genom servern; rsyslog över TLS går via output. | Hade fel och blev rättad; städade sedan configen och laddade om den själv. |
| 2026-11-20 | Muntlig validering, kursmål 5–9 och 12 | Gå igenom Wazuh/triage och SELinux med mig. | Larmtrötthet, DAC vs MAC, fcontext, AVC → allow-regel och subnätting. | Svarade på kontrollfrågorna, skrev egna allow-regler och räknade subnät själv. |
| 2026-11-19 | Kurs 2, muntlig validering (v9) | Vad tas upp, och kan du göra en repetitionsguide? | AI hämtade kursmålen från Canvas, skrev repetitionsguiden och gick igenom mål 1–3. | Svarade själv på övningsfrågorna; AI skrev in min break-glass-motivering i härdningslistan. |
| 2026-11-19 | Vecka 7, SELinux (åtgärd per fall) | Vad frågar uppgiften efter, och hur fungerar chcon, makron och booleans? | Vad fcontext, boolean, portetikett och egen modul löser. | Löste alla fyra fall själv steg för steg. |
| 2026-11-19 | Vecka 7, workshop 2 (rättelselogg) | Vad betyder without-password, och kan du formatera min rättelselogg? | without-password = prohibit-password; metodbilagans delar; i övrigt formatering. | Dömde påståendena med egna kommandon och skrev rättelseloggen själv. |
| 2026-11-18 | Vecka 7, zonvakt VG (portetikett) | Hur mappar man en port till en egen typ? | Porttyp i policyn, etikett via semanage och name\_bind. | Hade redan byggt och testat VG-lösningen själv. |
| 2026-11-18 | Zonuppdraget, git | Varför stoppar git pull med "divergent branches"? | Lös med pull --rebase eller merge, sedan push. | Körde kommandona själv. |
| 2026-11-18 | Vecka 7, workshop 2 (AI-utkast) | Vad går dagens schema ut på? | Förklarade passen; AI skrev utkastet av härdningsrapporten från mitt underlag, enligt uppgiften. | Samlade underlaget själv på elev-28 och dömer AI:ns påståenden själv. |
| 2026-11-18 | Vecka 7, verifieringsskript | Syftar uppgiften på min härdningslista? | Ja: skriptet ska kontrollera SELinux-läget och minst två rader. | Skriver skriptet själv. |
| 2026-11-18 | Vecka 7, tolka zonvakts AVC:er | Hur greppar jag, och vad betyder tcontext och ino? | grep/awk, tcontext, find -inum och beslutsordningen. | Bedömde zonvakt själv utifrån egna AVC-rader. |
| 2026-11-18 | Vecka 7, zonvakt-rapport (G) | Var hittar jag mina AVC-rader, och håller rapporten? | ausearch, AVC i Wazuh och att slå upp makron. | Skrev rapporten själv och hittade AVC:erna i Wazuh med egen sökning. |
| 2026-11-17 | Vecka 7, Föreläsning 6 | Lär mig föreläsningen steg för steg. | Sju-stegsflödet, audit2allow och makron vs allow-regler. | Körde allt själv på elev-28, inklusive egen porttyp för VG. |
| 2026-11-17 | Vecka 7, SELinux-labb (policymodul) | Vad gör varje steg i labben? | .te/.fc, domänövergång, permissive och restorecon. | Körde hela labben själv tills zonvakt gick i zonvakt\_t. |
| 2026-11-17 | Vecka 7, Föreläsning 3 (härdning) | Hur inventerar jag min egen server? | Åtgärd–motivering–kontroll och CIS-formen. | Körde inventeringen på elev-28 och motiverade själv. |
| 2026-11-17 | Vecka 7, SELinux (AVC) | Vad betyder name\_bind? | Porttyper och minsta behörighet. | Tolkade AVC:n och skrev semanage-kommandot själv. |
| 2026-11-16 | Vecka 7, Föreläsning 1 (DAC, MAC) | Hur vet jag vilka regler som finns? | DAC vs MAC, domän vs typ och sesearch. | Körde sesearch själv och tolkade reglerna. |
| 2026-11-16 | Vecka 7, instudering inför workshop 1 | Lär mig det jag behöver före onsdag. | Lägen, etiketter och hur man läser en AVC. | Löste U7.1 och U7.2 själv på servern. |

AI användes som stöd för förklaringar, felsökning och språkgranskning; uppgifterna skrevs, kördes och testades av Erik själv i labbmiljön.

## Så använder jag AI

- **Fördjupning av föreläsningar:** de inspelade föreläsningarna går inte tillräckligt djupt, så jag använder AI för en grundligare genomgång av samma material, med kontrollfrågor och quiz.
- **Felsökning:** när något inte fungerar i labbmiljön frågar jag om möjliga orsaker och testar själv på servern.
- **Granskning:** jag skriver egna svar och låter AI granska tekniska detaljer och språk.
