# Zonuppdraget – team 7 (Mössorna)

Leverans till kunden: segmentering av internnätet i zoner, central loggning och larm i Wazuh.
Före projektet var nätet platt, alla servrar nådde varandra och loggarna låg kvar lokalt.
Efter projektet är nätet uppdelat i zoner med default deny på varje värd, och loggarna skickas över TLS till en central loggserver.

## Läsanvisning

1. Börja med **beslutsunderlaget** – det förklarar varför miljön ser ut som den gör (B1–B8).
2. Fortsätt med **adressplanen** och **flödestabellen** – de visar zonerna och vilken trafik som är tillåten mellan dem.
3. Läs sedan **regelverket och spårbarhetslistan** per zon – varje regel har ett id (t.ex. F3, D5) som går att följa från flödestabell till nftables-kommentar.
4. **Testprotokollen** visar att reglerna fungerar, och **loggstrategin** visar hur händelser når loggservern och Wazuh.
5. **Detektioner, playbooks och incidentrapport** visar hur larm hanteras.
6. **Härdningsrapporter** och **metodbilagor** beskriver serverhärdning och hur AI har använts och granskats.

Varje zon har en egen mapp. Ansvarig per zon: Klient – Sustler · Webb – Martin · App – Erik · Databas – utgått (se Kvarstående).

## Innehållsförteckning

### Beslutsunderlag
Fullständigt underlag: [Verkligt_arbete/Beslutunderlag.md](<Verkligt_arbete/Beslutunderlag.md>)

| # | Beslut | Vi valde bort |
|---|---|---|
| [B1](<Verkligt_arbete/Beslutunderlag.md#b1-tre-zoner>) | Tre zoner: klient, webb, app | En zon per server |
| [B2](<Verkligt_arbete/Beslutunderlag.md#b2-stoppa-allt-som-inte-är-tillåtet>) | Allt stoppas om det inte är tillåtet, in och ut, på varje server | Lita på teamnätet |
| [B3](<Verkligt_arbete/Beslutunderlag.md#b3-inloggning-bara-via-jump>) | All inloggning via jump | SSH från hela teamnätet |
| [B4](<Verkligt_arbete/Beslutunderlag.md#b4-utgående-trafik-bara-till-kända-mål>) | Utgående trafik bara till kända mål | Öppet på 443 mot hela internet |
| [B5](<Verkligt_arbete/Beslutunderlag.md#b5-bara-loggar-som-svarar-på-en-fråga>) | Vi loggar bara det som svarar på en fråga | Logga allt |
| [B6](<Verkligt_arbete/Beslutunderlag.md#b6-loggarna-skyddas-på-vägen>) | Loggarna skickas krypterat till en central server | Klartext eller lokala loggar |
| [B7](<Verkligt_arbete/Beslutunderlag.md#b7-larm-med-tröskel>) | Larm med tröskel | Larm på varje händelse |
| [B8](<Verkligt_arbete/Beslutunderlag.md#b8-det-vi-ändrade-efter-incidenten>) | Ändringar efter incidenten | Stänga 80, 443 och DNS helt |

### Nät och zoner
| Leverans | Fil |
|---|---|
| Adressplan | [Verkligt_arbete/adressplan.md](<Verkligt_arbete/adressplan.md>) |
| Zonmodell och flödestabell | [Appzon/Flödestabell.md](<Appzon/Flödestabell.md>) · [Verkligt_arbete/Flödestabell.md](<Verkligt_arbete/Flödestabell.md>) · [Webbzon/flödestabell-labb.md](<Webbzon/flödestabell-labb.md>) |
| Zonindelning (översikt) | [Appzon/lateralindelning.md](<Appzon/lateralindelning.md>) |

### Regelverk och spårbarhet
| Zon | Regelverk | Spårbarhetslista |
|---|---|---|
| App | [Appzon/zon.nft](<Appzon/zon.nft>) | [Appzon/Spårbarhetslista.md](<Appzon/Spårbarhetslista.md>) |
| Webb | [Webbzon/Zon.nft](<Webbzon/Zon.nft>) · [Regelförklaring](<Webbzon/Regelförklaring elev-40.md>) | [Webbzon/spårbarhet.md](<Webbzon/spårbarhet.md>) |
| Klient | [Klientzon/zon.nft](<Klientzon/zon.nft>) · [Klientzon/nftables](<Klientzon/nftables>) | [Klientzon/sparbarhetslista.md](<Klientzon/sparbarhetslista.md>) |

### Testprotokoll och verifieringsskript
| Zon | Protokoll / resultat | Skript |
|---|---|---|
| App | [testscript utfall.md](<Appzon/testscript utfall.md>) · [Verifieringsantäckning.md](<Appzon/Verifieringsantäckning.md>) | [testscript.sh](<Appzon/testscript.sh>) |
| Webb | [Testprotokoll-2711.md](<Webbzon/Testprotokoll-2711.md>) · [verifiering-elev40.md](<Webbzon/verifiering-elev40.md>) | [test.sh](<Webbzon/test.sh>) |
| Klient | [testscript utfall.md](<Klientzon/testscript utfall.md>) · [veriferingsanteckning.md](<Klientzon/veriferingsanteckning.md>) | [testscript.sh](<Klientzon/testscript.sh>) |

### Loggstrategi och skydd av loggkedjan
| Zon | Loggkällor | Skyddsbeskrivning | Konfiguration |
|---|---|---|---|
| App | [Loggkällekarta.md](<Appzon/Loggkällekarta.md>) | [skyddsbeskrivning.md](<Appzon/skyddsbeskrivning.md>) | [50-conf.md](<Appzon/50-conf.md>) |
| Webb | [Loggkällekarta.md](<Webbzon/Loggkällekarta.md>) | [skyddsbeskrivning.md](<Webbzon/skyddsbeskrivning.md>) | [90-logg.conf](<Webbzon/90-logg.conf>) |
| Klient | [loggkallor.md](<Klientzon/loggkallor.md>) | [skyddbeskrivning.md](<Klientzon/skyddbeskrivning.md>) | [50-tls.conf](<Klientzon/50-tls.conf>) |
| Team | [Verkligt_arbete/loggkällekarta.md](<Verkligt_arbete/loggkällekarta.md>) | | |

### Detektioner, playbooks och incidenter
| Leverans | Fil |
|---|---|
| Larm och playbooks (Wazuh) | [Webbzon/Milstolpe 6 elev40 wazuh.md](<Webbzon/Milstolpe 6 elev40 wazuh.md>) |
| Triage | [Appzon/Triage.md](<Appzon/Triage.md>) · [Klientzon/triage.md](<Klientzon/triage.md>) |
| Korrelation och avvikelser | [Webbzon/Korrelation-elev40.md](<Webbzon/Korrelation-elev40.md>) · [Webbzon/Avvikelserapport.md](<Webbzon/Avvikelserapport.md>) · [Appzon/Avikelselista.md](<Appzon/Avikelselista.md>) |
| Incidentrapport | [Appzon/Milstolpe 8 – Utredd incident med tidslinje.md](<Appzon/Milstolpe 8 – Utredd incident med tidslinje.md>) |

### Härdning
| Zon | Rapport | Underlag |
|---|---|---|
| App | [Härdningsrapport.md](<Appzon/Härdningsrapport.md>) | [Hardeninglista.md](<Appzon/Hardeninglista.md>) · [hardening.sh](<Appzon/hardening.sh>) |
| Webb | [Härdningsrapport elev-40.md](<Webbzon/Härdningsrapport elev-40.md>) | [Härdningslista elev-40.md](<Webbzon/Härdningslista elev-40.md>) · [SELinux-policy](<Webbzon/policy-elev40>) |
| Klient | [Hardeningreport.md](<Klientzon/Hardeningreport.md>) | [Hardeninglista.md](<Klientzon/Hardeninglista.md>) |

### AI-stöd
| Zon | Metodbilaga | AI-logg |
|---|---|---|
| App | [Metodbilaga.md](<Appzon/Metodbilaga.md>) | [AI Logg/](<Appzon/AI Logg>) · [Rättelselogg.md](<Appzon/Rättelselogg.md>) |
| Webb | [Metodbilaga elev-40.md](<Webbzon/Metodbilaga elev-40.md>) | [AI-logg.md](<Webbzon/AI-logg.md>) |
| Klient | [Metodbilaga.md](<Klientzon/Metodbilaga.md>) | [AI logg/](<Klientzon/AI logg>) |

## Kvarstående

- Databaszonen (10.40.7.72/29) saknar ansvarig sedan en teammedlem lämnade. Regler mot databasen (F4) finns kvar i appzonen.
- `Legacy filer/` innehåller tidigare arbetsmaterial och ingår inte i leveransen.
