   # Webbzon – elev-40 (10.40.7.66)

Ansvarig: Martin. Webbservern (httpd, http på 80 och https på 443) och zonvakt (7540).

## Börja här
- `Zon.nft` – brandväggsreglerna som laddas på servern.
- `Regelförklaring elev-40.md` – varje regel förklarad med egna ord.
- `Testprotokoll-2711.md` – alla testkörningar, förväntat och faktiskt utfall (körning 1–6).

## Testfall och utfall
| Testfall | Körs från | Utfall |
|---|---|---|
| `testfall.csv` | elev-40 (trafik ut från webben) | `Utfall-webb.csv` och `resultat.csv` (2/12, 8 av 8) |
| `testfall-webb.csv` | elev-28 (trafik in från appen) | Testprotokoll |
| `testfall-jump.csv` | jump (trafik in från jump och internet) | Testprotokoll |
| F1 och F2 från klienten | klientservern 10.40.7.2 | Testprotokoll, körning 6 |

Skriptet: `./test.sh <fil>.csv`. Utfall: öppen = svar, tyst = inget svar på 3 s (stoppad av brandväggen), avvisad = RST (kom fram, men inget lyssnar).

## Övrigt
- `Härdningsrapport elev-40.md`, `Härdningslista elev-40.md` – härdningen av servern.
- `Loggkällekarta.md`, `skyddsbeskrivning.md`, `spårbarhet.md` – loggning och spårbarhet.
- `Milstolpe 6 elev40 wazuh.md` – detektioner och triage i Wazuh.
- `Korrelation-elev40.md` – korrelation mellan paket och loggar (milstolpe 8).
- `AI-logg.md`, `Metodbilaga elev-40.md` – AI-användning.
