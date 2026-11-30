# X11 Forwarding

## Åtgärd

X11 Forwarding stängs av genom att konfigurera SSH-servern. Detta görs genom att antingen ändra X11Forwarding yes till X11Forwarding no i /etc/ssh/sshd_config.d/50-redhat.conf, eller genom att skapa en separat konfigurationsfil med inställningen X11Forwarding no.

Det senare alternativet föredras eftersom det gör ändringen tydligare och enklare att hantera.

När ändringen är genomförd laddas SSH-konfigurationen om med följande kommando:

sudo systemctl reload sshd

## Motivation

Jag använder inga program som kräver ett grafiskt gränssnitt (GUI). Därför finns det inget behov av att tillåta X11 Forwarding.

## Förväntad effekt

Det ska inte längre vara möjligt att köra grafiska program via X11 Forwarding över SSH.

## Hur det verifierades

Konfigurationen verifieras med följande kommando:

sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|x11forwarding) '

Resultatet visar att X11 Forwarding är avstängt:

permitrootlogin without-password
pubkeyauthentication yes
passwordauthentication yes
x11forwarding no  <-- NY INSTÄLLNING

## Script?

nej


# Root login över SSH

## Åtgärd

Ingen ändring görs. Inställningen PermitRootLogin prohibit-password behålls i /etc/ssh/sshd_config.

## Motivation

Root är ett särskilt attraktivt mål vid obehöriga inloggningsförsök eftersom kontot har fullständiga administrativa rättigheter.

Därför blockeras inloggning med lösenord för root-kontot. Inloggning med SSH-nyckel tillåts däremot fortfarande som en reservlösning om mitt vanliga användarkonto skulle bli otillgängligt.

## Förväntad effekt

Det ska inte vara möjligt att logga in som root via SSH med lösenord. Inloggning med SSH-nyckel ska däremot fortfarande fungera.

## Hur det verifierades

Konfigurationen verifieras med följande kommando:

sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|x11forwarding) '

Resultatet visar att root-inloggning med lösenord är blockerad:

permitrootlogin without-password  <-- BEFINTLIG INSTÄLLNING
pubkeyauthentication yes           <-- Inbyggt standardvärde
passwordauthentication yes         <-- Konfigurerat i 10-labb.conf
x11forwarding no

## Script?

nej


# PubkeyAuthentication över SSH

## Åtgärd

Ingen ändring görs. PubkeyAuthentication behåller sitt befintliga värde.

## Motivation

Jag behöver kunna autentisera mig med min privata SSH-nyckel för att kunna logga in på servern utan att behöva använda lösenord.

## Förväntad effekt

Ingen förändring. Autentisering med SSH-nyckel ska fortsätta fungera som tidigare.

## Hur det verifierades

Konfigurationen verifieras med följande kommando:

sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|x11forwarding) '

Resultatet visar att autentisering med SSH-nyckel är aktiverad:

permitrootlogin without-password
pubkeyauthentication yes  <-- Inbyggt standardvärde
passwordauthentication yes
x11forwarding no

## Script?

nej


# PasswordAuthentication över SSH

## Åtgärd

Ingen ändring görs. PasswordAuthentication behåller sitt befintliga värde.

## Motivation

Jag behöver fortfarande kunna logga in med lösenord via SSH eftersom min jump server inte har tillgång till min privata SSH-nyckel.

Att stänga av lösenordsautentisering skulle därför förhindra den nuvarande inloggningsvägen.

## Förväntad effekt

Ingen förändring. Lösenordsautentisering ska fortsätta vara aktiverad för SSH-inloggningar.

## Hur det verifierades

Konfigurationen verifieras med följande kommando:

sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|x11forwarding) '

Resultatet visar att lösenordsautentisering fortfarande är aktiverad:

permitrootlogin without-password
pubkeyauthentication yes
passwordauthentication yes  <-- BEFINTLIG INSTÄLLNING
x11forwarding no

## Script?

nej
