# Beslutsunderlag – team 7 Mössorna

Martin, Erik och Sűstler, 2/12.

Här förklarar vi varför miljön ser ut som den gör. Tanken är att kundens driftpersonal ska förstå besluten och kunna ändra dem om läget ändras. Kundens krav var att kunna visa i efterhand vem som gjort vad, så det kravet går igen i nästan alla beslut.

## Klassningen vi utgår från

Från `Databaszon/klassificeringslista`:

| Zon | Klass | Vad vi är rädda för |
|---|---|---|
| DMZ (webben) | Medel T | Att sidan går ner |
| Applikationszon | Hög R | Att någon ändrar logiken så att resultaten blir fel |
| Datazon | Hög K | Att användaruppgifter läcker. Byggdes inte, se B1 |
| Drift och förvaltning (jump, loggservern) | Hög R och T | Att loggarna eller jump-servern förstörs |
| Klientzon | Hög K | Att konton eller sessioner stjäls |

| # | Beslut | Vi valde bort | Varför | Skyddar |
|---|---|---|---|---|
| B1 | Tre zoner: klient, webb, app | En zon per server | Samma skyddsbehov inom zonen, färre regler | Applikationszonen (Hög R) |
| B2 | Allt stoppas om det inte är tillåtet, in och ut, på varje server | Lita på teamnätet | Molnbrandväggen ser inte intern trafik | Alla zoner |
| B3 | All inloggning via jump | SSH från hela teamnätet | En väg in är lättare att skydda | Drift och förvaltning (Hög R och T) |
| B4 | Utgående trafik bara till kända mål | Öppet på 443 mot hela internet | En kapad server ska inte kunna skicka data vart som helst | DMZ och applikationszonen |
| B5 | Vi loggar bara det som svarar på en fråga | Logga allt | Allt går inte att söka i | Kravet att visa vem som gjort vad |
| B6 | Loggarna skickas krypterat till en central server | Klartext eller lokala loggar | Root kan radera lokala loggar | Loggservern (Hög R) |
| B7 | Larm med tröskel | Larm på varje händelse | För mycket brus | Kravet att varna inom 24 timmar |
| B8 | Ändringar efter incidenten | Stänga 80, 443 och DNS helt | Då slutar webben och uppdateringarna fungera | Applikationszonen och loggkedjan |

---

## B1. Tre zoner

När vi kom in var nätet platt och alla servrar nådde varandra. Tog någon över en server kom den åt allt. Vi delade därför nätet i tre zoner efter vad servrarna gör: klient, webb och app. Appen har högst krav på riktighet, så bara webben får prata med den, och bara på port 8080.

Vi funderade på en zon per server. Det hade varit säkrast, men servrarna i varje zon har samma skyddsbehov och samma trafik, så vi hade fått betydligt fler regler utan att vinna något. Det hade varit rätt val om servrarna i en zon hade haft olika klass eller om miljön varit större.

Det fanns också en databaszon i planen. När teamet blev tre personer byggde vi den inte, och det finns ingen kunddata i miljön i dag. Läggs kunddata in senare behövs den zonen.

Testat: webben når appen på 8080 men inte på 22 (`Utfall-webb.csv`), och klienten når webben på 80 och 443 (testprotokollet, körning 6).

## B2. Stoppa allt som inte är tillåtet

Hetzners molnbrandvägg tittar inte på trafik i privata nät. Den litar på allt som kommer inifrån, och det är just den sortens tillit Zero Trust varnar för (NIST 800-207, grundsats 2). Därför har varje server sin egen brandvägg som stoppar allt, in och ut, utom det som står i flödestabellen. Varje regel säger vem som får skicka, även inne i nätet, och allt som stoppas loggas.

Molnbrandväggen ensam hade räckt om servrarna bara pratat över publika adresser. Nackdelen med vårt val är att det blir fler regler att sköta. Därför har varje regel ett id som finns i flödestabellen, och vi testar dem med `test.sh`.

Testat: testprotokollet körning 4 och 5 (CTF U9.1).

## B3. Inloggning bara via jump

Jump-servern är den enda vägen in för den som ska administrera. Bara jump och kursens kontrollserver får logga in med SSH på servrarna.

Vi hade kunnat tillåta SSH från hela teamnätet. Det är bekvämare, men då kan en kapad klient försöka logga in överallt. Det hade varit rimligt om administratörerna satt i klientzonen och loggade in med MFA.

Risken som finns kvar är att jump når alla servrar. Därför tycker vi att jump ska skyddas extra.

Testat: appen kommer inte åt webben på port 22 (`testfall-webb.csv`).

## B4. Utgående trafik bara till kända mål

Servrarna behöver uppdateringar och rätt tid. Förut fick webbservern skicka på port 443 och 123 vart som helst. Nu får den bara hämta uppdateringar från dl.rockylinux.org och tid från ntp3.hetzner.de.

Det andra alternativet var att låta dnf välja server själv och ha 443 öppet mot hela internet. Det kräver mindre underhåll, men en kapad server kan då skicka data var som helst. Det hade passat om vi haft en proxy som släpper igenom per namn.

Det här är det beslut som är svårast att försvara. Adressen tillhör ett CDN, och byts den slutar uppdateringarna utan att någon märker det. Bara vårt testfall fångar det i dag.

Testat: dl.rockylinux.org svarar, 1.1.1.1 på 443 stoppas och loggas (körning 4, `Utfall-webb.csv`).

## B5. Bara loggar som svarar på en fråga

Loggarna på själva servern räcker inte. Journalen försvinner vid omstart, root kan ändra filerna och de raderas efter ungefär fem veckor. Vi skickar därför det som behövs till en central server, och varje källa har en fråga den ska svara på:

- sshd och sudo: vem loggade in eller blev root, och varifrån?
- auditd: vilka kommandon kördes som root, och vem ändrade brandväggen?
- brandväggen: vem försökte nå något utan lov?
- systemloggen: stoppades en tjänst, till exempel loggningen?

Det täcker det MCFFS 4 kap. 21 § kräver om åtkomst, adminrättigheter och ändringar i säkerhetsfunktioner. Vi strök sådant som inte svarar på någon fråga, till exempel cron, dnf och Apache. Att logga allt hade passat under en kort utredning, men i vardagen går det inte att hitta något i.

Testat: CTF U9.2 (körning 5) och `loggsök nft-andring` på jump.

## B6. Loggarna skyddas på vägen

Den som tar över en server som root kan radera loggarna där, och loggar i klartext kan läsas eller ändras på vägen. Därför skickas loggarna krypterat (TLS, port 6514) till loggservern och vidare till Wazuh. Om loggservern inte svarar sparas raderna i en kö tills den är tillbaka. Klockorna synkas mot samma tidsserver, så att händelser från olika servrar hamnar i rätt ordning.

Klartext på port 514 hade varit enklare, men MCFFS 4 kap. 25 § kräver kryptering och 23 § kräver rätt tid.

Testat: CTF U9.2, anslutning till loggservern på 6514 och synkad klocka.

## B7. Larm med tröskel

Fristen för att varna myndigheten är 24 timmar från att vi får veta om en incident (cybersäkerhetslagen 2 kap. 5 §). Utan larm får ingen veta. Vi larmar när fler än 8 inloggningar misslyckas inom 2 minuter (regel 5712), och när servrar i teamet försöker nå varandra utan lov (TA0008).

Ett larm för varje felinloggning hade gett för mycket brus, eftersom folk skriver fel ibland. Det passar bättre för saker som aldrig ska hända, som att någon ändrar brandväggen.

Risken som finns kvar är att långsamma försök under tröskeln inte larmar, och att larmen bara syns om någon tittar i Wazuh.

Testat: CTF U9.3, larmet kom efter cirka 3 minuter (körning 5).

## B8. Det vi ändrade efter incidenten

I incidenten på elev-28 skannade angriparen, gissade lösenord, loggade in, hoppade vidare och skickade ut data i DNS-frågor. Bara inloggningen syntes i loggen, och den larmade inte. Ingen hade alltså fått veta något, och fristen hade aldrig börjat räknas.

Det vi har gjort: vi bytte brandväggens loggprefix till `nft-drop-in:` och `nft-drop-out:` i hela teamet så att Wazuh hittar stoppad trafik, och vi ändrade TA0008-larmet så att det larmar på det. Det larmade när vi testade 30/11.

Det vi rekommenderar härnäst:
1. Larm när någon loggar in från en annan adress än jump.
2. Hårdare regler och loggning för SSH mellan servrar, så att ett hopp syns.
3. En gräns för hur många inloggningsförsök en adress får göra.
4. En egen DNS-server som loggar frågorna.
5. Larm när en server slutar skicka loggar.

Först ville vi stänga port 80, 443 och DNS helt. Det hade stoppat läckan, men då slutar webben och uppdateringarna fungera. Det hade passat en server som inte behöver internet alls.

## Ändringar

| Datum | Vad | Varför |
|---|---|---|
| 27/11 | Tid och uppdateringar begränsade (B4) | Muntlig validering |
| 30/11 | Uppdateringar bara till dl.rockylinux.org (B4) | Peters återkoppling |
| 30/11 | Nytt loggprefix och ändrat larm (B8) | Incidenten |
| 1/12 | Databaszonen byggs inte (B1) | Teamet blev tre, ingen kunddata |
| 2/12 | https från klienten igen (B1) | Peters återkoppling |
