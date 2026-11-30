# Härdningsrapport – elev-42

## 1. Sammanfattning

Servern har genomgått säkerhetshärdning med fokus på SSH-konfiguration, SELinux och brandvägg.

X11 Forwarding har stängts av eftersom servern inte används för att köra grafiska program. Root-inloggning med lösenord är blockerad, medan autentisering med SSH-nyckel fortfarande är tillåten.

Både lösenordsautentisering och autentisering med SSH-nyckel är aktiverade för vanliga användare. Lösenordsautentisering har behållits eftersom jump servern saknar tillgång till den privata SSH-nyckeln.

Ett eget Bash-skript har skapats för att automatisera kontrollen av SELinux, root-inloggning via SSH och nftables.

## 2. SELinux

SELinux används för att begränsa processers åtkomst till systemets resurser genom säkerhetspolicyer.

Följande inställning kontrolleras genom verifieringsskriptet:

- SELinux ska vara aktiverat och köras i Enforcing-läge.

I Enforcing-läge tillämpas SELinux-policyerna och åtkomst som bryter mot dessa begränsas.

### Verifiering

Kontrollen genomförs med följande kommando:

`getenforce`

Förväntat resultat:

`Enforcing`

Kontrollen ingår även i det egna verifieringsskriptet.

## 3. SSH-konfiguration

SSH-konfigurationen har granskats med fokus på att begränsa onödig funktionalitet och skydda administrativa inloggningar.

Följande inställningar har kontrollerats:

| Inställning | Värde | Bedömning |
|---|---|---|
| X11Forwarding | no | Avstängt eftersom grafisk vidarebefordran inte behövs. |
| PermitRootLogin | without-password | Root kan inte logga in med lösenord, men SSH-nyckel tillåts. |
| PubkeyAuthentication | yes | Aktiverat för autentisering med SSH-nyckel. |
| PasswordAuthentication | yes | Behålls för att möjliggöra inloggning via jump servern. |

### 3.1 X11 Forwarding

**Åtgärd**

X11 Forwarding har stängts av genom en separat SSH-konfigurationsfil med inställningen:

`X11Forwarding no`

Konfigurationen laddades om med:

`sudo systemctl reload sshd`

**Motivation**

Servern används inte för program som kräver ett grafiskt gränssnitt (GUI). Det finns därför inget behov av att tillåta X11 Forwarding.

**Förväntad effekt**

Det ska inte längre vara möjligt att vidarebefordra grafiska program via X11 över SSH.

**Verifiering**

`sudo sshd -T | grep x11forwarding`

Förväntat resultat:

`x11forwarding no`

Kontrollen genomförs manuellt och ingår inte i verifieringsskriptet.

### 3.2 Root-inloggning över SSH

**Åtgärd**

Ingen ändring har gjorts. Inställningen `PermitRootLogin prohibit-password` behålls.

**Motivation**

Root är ett attraktivt mål vid obehöriga inloggningsförsök eftersom kontot har fullständiga administrativa rättigheter.

Därför blockeras lösenordsautentisering för root-kontot. Inloggning med SSH-nyckel tillåts fortfarande som en reservlösning om det vanliga användarkontot skulle bli otillgängligt.

**Förväntad effekt**

Det ska inte vara möjligt att logga in som root via SSH med lösenord. Inloggning med SSH-nyckel ska däremot fortfarande fungera.

**Verifiering**

`sudo sshd -T | grep permitrootlogin`

Förväntat resultat:

`permitrootlogin without-password`

`without-password` är ett äldre alias för `prohibit-password`.

Kontrollen genomförs både manuellt och automatiskt genom verifieringsskriptet.

### 3.3 PubkeyAuthentication över SSH

**Åtgärd**

Ingen ändring har gjorts. `PubkeyAuthentication` behåller sitt befintliga värde.

**Motivation**

Autentisering med SSH-nyckel behövs för att kunna logga in på servern med nyckelbaserad autentisering.

**Förväntad effekt**

Autentisering med SSH-nyckel ska fortsätta fungera som tidigare.

**Verifiering**

`sudo sshd -T | grep pubkeyauthentication`

Förväntat resultat:

`pubkeyauthentication yes`

Kontrollen genomförs manuellt och ingår inte i verifieringsskriptet.

### 3.4 PasswordAuthentication över SSH

**Åtgärd**

Ingen ändring har gjorts. `PasswordAuthentication` behåller sitt befintliga värde.

**Motivation**

Lösenordsautentisering behövs eftersom jump servern inte har tillgång till den privata SSH-nyckeln.

Att stänga av lösenordsautentisering skulle därför förhindra den nuvarande inloggningsvägen.

**Förväntad effekt**

Lösenordsautentisering ska fortsätta vara aktiverad för vanliga SSH-inloggningar.

**Verifiering**

`sudo sshd -T | grep passwordauthentication`

Förväntat resultat:

`passwordauthentication yes`

Kontrollen genomförs manuellt och ingår inte i verifieringsskriptet.

## 4. Brandvägg – nftables

**Åtgärd**

nftables används som brandvägg och dess tjänst kontrolleras genom verifieringsskriptet.

**Motivation**

En aktiv brandvägg hjälper till att begränsa nätverkstrafik till och från servern och minskar exponeringen av onödiga tjänster.

**Förväntad effekt**

Brandväggstjänsten ska vara aktiv och kunna tillämpa sina regler.

**Verifiering**

Kontrollen genomförs med:

`systemctl is-active nftables`

Förväntat resultat:

`active`

Kontrollen ingår i det egna verifieringsskriptet.

## 5. Verifieringsskript

Ett eget Bash-skript har skapats för att automatisera kontrollen av några centrala säkerhetsinställningar.

Skriptet finns i:

`/usr/local/bin/verifiera-hardning`

### 5.1 Kontroller

Skriptet kontrollerar följande:

1. **SELinux:** Kontrollerar att SELinux körs i Enforcing-läge.
2. **SSH:** Kontrollerar att root-inloggning med lösenord är avstängd.
3. **nftables:** Kontrollerar att brandväggstjänsten är aktiv.

### 5.2 Funktion

Skriptet använder en gemensam kontrollfunktion som skriver ut om respektive kontroll godkänns eller misslyckas.

Om samtliga kontroller godkänns returneras exitkod 0.

Om minst en kontroll misslyckas returneras exitkod 1.

### 5.3 Körning

Skriptet körs med:

`sudo /usr/local/bin/verifiera-hardning`

### 5.4 Förväntat resultat

```text
GÄLLER: SELinux är Enforcing
GÄLLER: SSH root-login med lösenord är avstängt
GÄLLER: nftables är aktivt
```

### 5.5 Begränsningar

Skriptet kontrollerar inte samtliga härdningsåtgärder.

Följande inställningar verifieras därför separat:

- X11Forwarding
- PubkeyAuthentication
- PasswordAuthentication

## 6. Kvarstående risker och rekommendationer

Följande förbättringar kan övervägas:

1. **PasswordAuthentication:** Överväg att stänga av lösenordsautentisering när jump servern kan hantera SSH-nycklar.
2. **Root-inloggning:** Överväg `PermitRootLogin no` om direkt root-inloggning med SSH-nyckel inte längre behövs.
3. **Brandvägg:** Granska brandväggens regler för att säkerställa att endast nödvändiga portar och tjänster är tillåtna.
4. **Verifieringsskript:** Utöka skriptet med kontroller för X11Forwarding och övriga SSH-inställningar för att få en mer heltäckande automatiserad verifiering.

## 7. Slutsats

Servern har härdats genom att onödig SSH-funktionalitet har stängts av och root-inloggning med lösenord har blockerats.

SELinux och nftables kontrolleras genom ett eget verifieringsskript, vilket gör det enklare att upptäcka avvikelser i viktiga säkerhetsinställningar.

Lösenordsautentisering har medvetet behållits för att jump servern fortfarande ska kunna användas för inloggning.

Serverns konfiguration innehåller därmed både genomförda säkerhetsförbättringar och medvetna undantag för att bibehålla den administrativa åtkomsten.
