# Metodbilaga – Härdningsrapport, Workshop 2

## 1. Syfte och tillvägagångssätt

Syftet med metodbilagan är att dokumentera arbetsprocessen bakom härdningsrapporten. Arbetet genomfördes genom att samla in information från servern, använda AI som stöd för att ta fram härdningsförslag och därefter kontrollera informationen mot faktiska kommandoutdata.

AI användes som ett hjälpmedel för att identifiera relevanta konfigurationer och skapa ett första underlag. Resultatet granskades manuellt innan det användes i den slutliga rapporten.

Arbetet genomfördes i följande steg:

1. Samla in information från servern med relevanta Linux-kommandon.
2. Sammanställa underlaget i en textfil.
3. Skicka underlaget till AI tillsammans med en instruktion om att ta fram härdningskonfigurationer.
4. Granska AI:ns förslag mot serverns faktiska konfiguration.
5. Identifiera felaktigheter och komplettera med ytterligare verifieringskommandon.
6. Korrigera informationen och sammanställa den slutliga rapporten.

## 2. Underlag som samlades in

Följande information användes som underlag för AI-genereringen och den efterföljande granskningen.

### 2.1 SSH-konfiguration

SSH-inställningarna kontrollerades med:

`sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|x11forwarding) '`

Följande värden identifierades:

| Inställning | Resultat |
|---|---|
| PermitRootLogin | without-password |
| PubkeyAuthentication | yes |
| PasswordAuthentication | yes |
| X11Forwarding | no |

Även SSH-konfigurationsfilerna granskades för att identifiera var inställningarna definierades.

### 2.2 SELinux-status

SELinux-status samlades in med:

`sestatus`

Resultatet visade följande:

- SELinux är aktiverat.
- Aktuellt läge är enforcing.
- Konfigurerat läge är enforcing.
- Policyn är targeted.
- MLS-stöd är aktiverat.
- deny_unknown har värdet allowed.

### 2.3 Installerade SELinux-moduler

Installerade policymoduler kontrollerades med:

`sudo semodule -l`

I resultatet identifierades den egna modulen `zonvakt`.

### 2.4 Processdomäner

Processernas SELinux-kontexter undersöktes med:

`ps -eZ`

Ytterligare filtrering användes för att identifiera specifika tjänster och processer.

Exempelvis:

- `ps -eZ | grep zonvakt`
- `ps -eZ | grep -E 'sshd|httpd|rsyslogd|systemd-journal|auditd|chronyd'`
- `ps -eZ | grep unconfined`

Detta användes för att kontrollera vilka säkerhetsdomäner tjänsterna kördes i.

## 3. AI-användning

### 3.1 Verktyg

ChatGPT användes för att analysera det insamlade underlaget och ta fram förslag på relevanta härdningskonfigurationer och kommandon.

### 3.2 Prompt

Följande instruktion skickades till AI tillsammans med det insamlade underlaget:

```text
Based on the server information provided, give me the configurations and commands needed to harden the server. Focus on SSH and SELinux.
```

Underlaget bestod av SSH-konfiguration, SELinux-status och information om installerade SELinux-moduler och processdomäner.

### 3.3 AI-genererat resultat

AI tog fram förslag och rekommendationer med fokus på:

- SSH-inställningar och säkrare autentisering.
- SELinux och dess säkerhetspolicy.
- Processernas SELinux-domäner.
- Relevanta konfigurationsändringar.
- Linux-kommandon för att genomföra och kontrollera härdningen.

Förslagen användes som stöd i arbetet, men kontrollerades innan de togs med i den slutliga rapporten.

## 4. Granskning och verifiering av AI-resultatet

AI-genererade påståenden och förslag jämfördes med serverns faktiska kommandoutdata.

När information saknades eller behövde bekräftas kördes ytterligare kommandon på servern.

### 4.1 Rättelselogg

| Nr | AI:ns påstående | Resultat av granskning |
|---|---|---|
| 1 | SELinux är aktiverat. | Stämmer. Bekräftat med sestatus. |
| 2 | SELinux körs i enforcing enligt konfigurationsfilen. | Stämmer. Bekräftat med /etc/selinux/config. |
| 3 | Policyn är targeted och MLS är aktiverat. | Stämmer. Bekräftat med sestatus. |
| 4 | deny_unknown har värdet allowed. | Stämmer. Bekräftat med sestatus. |
| 5 | Modulen zonvakt är laddad. | Stämmer. Bekräftat med semodule -l. |
| 6 | zonvakt körs i zonvakt_t. | Stämmer. Bekräftat med ps -eZ. |
| 7 | Systemtjänster körs i sina förväntade säkerhetsdomäner. | Stämmer enligt den insamlade processinformationen. |
| 8 | Ingen av de granskade systemtjänsterna körs i en okonfinerad domän. | Stämmer enligt den granskade processlistan. |
| 9 | Användarsessionen körs i unconfined_t. | Stämmer. Bekräftat med ps -eZ. |
| 10 | X11Forwarding kommer från en ny drop-in-fil. | Stämmer inte. Inställningen identifierades i 50-redhat.conf. |
| 11 | PermitRootLogin har värdet without-password. | Stämmer. Bekräftat med sshd -T. |

### 4.2 Exempel på korrigering

Ett fel identifierades i AI:ns beskrivning av var X11Forwarding konfigurerades.

AI angav att inställningen kom från en ny drop-in-fil. Vid kontroll av konfigurationsfilen identifierades i stället:

`/etc/ssh/sshd_config.d/50-redhat.conf`

Inställningen var:

`X11Forwarding no`

Beskrivningen korrigerades därför så att den överensstämmer med den faktiska konfigurationen.

### 4.3 Ytterligare verifiering

För att kontrollera AI:ns påståenden användes bland annat:

- `cat /etc/selinux/config`
- `sudo semodule -l | grep zonvakt`
- `ps -eZ | grep zonvakt`
- `ps -eZ | grep unconfined`
- `sudo sshd -T | grep permitrootlogin`

Detta gjorde det möjligt att kontrollera att AI:ns slutsatser hade stöd i faktisk information från servern.

## 5. Verifieringsskript

Ett eget Bash-skript används för att automatisera vissa kontroller av serverns säkerhetsinställningar.

Skriptet finns i:

`/usr/local/bin/verifiera-hardning`

Skriptet kontrollerar:

1. Att SELinux körs i Enforcing-läge.
2. Att root-inloggning med lösenord är avstängd.
3. Att nftables är aktivt.

Skriptet returnerar exitkod 0 om samtliga kontroller godkänns och exitkod 1 om minst en kontroll misslyckas.

Skriptet används som ett komplement till de manuella kontrollerna.

Det automatiserar inte hela härdningslistan. Exempelvis verifieras X11Forwarding, PubkeyAuthentication och PasswordAuthentication separat.

## 6. Felkällor och begränsningar

AI-genererat innehåll kan innehålla felaktigheter, felaktiga antaganden eller slutsatser som inte har tillräckligt stöd i det insamlade underlaget.

Därför har följande försiktighetsåtgärder tillämpats:

- AI-genererade påståenden har jämförts med faktiska kommandoutdata.
- Konfigurationsinställningar har kontrollerats på servern.
- Ytterligare kommandon har körts när underlaget inte varit tillräckligt.
- Rekommendationer från AI har inte automatiskt betraktats som genomförda åtgärder.
- Endast verifierade uppgifter har använts som faktaunderlag i den slutliga rapporten.

En begränsning är att resultat från kommandon visar serverns tillstånd vid tidpunkten för kontrollen. Förändringar som görs efteråt kan innebära att resultaten inte längre är aktuella.

## 7. Utelämning och informationssäkerhet

Vid sammanställning och delning av underlaget har hänsyn tagits till vilken information som kan avslöja känsliga uppgifter om servern.

Följande information bör maskeras innan underlag delas externt:

- Publika och privata IP-adresser.
- Lösenord och autentiseringsuppgifter.
- Privata SSH-nycklar.
- Andra hemligheter och känsliga autentiseringsuppgifter.

Privata IP-adresser har inte maskerats i det aktuella labbunderlaget eftersom miljön är isolerad. I en produktionsmiljö bör även dessa övervägas för maskering eftersom de kan avslöja nätverkets interna struktur.

## 8. Slutsats

AI användes som ett stöd för att ta fram förslag på härdningskonfigurationer och relevanta kommandon utifrån den insamlade serverinformationen.

Genom manuell granskning och kompletterande verifieringskommandon kunde felaktigheter identifieras och korrigeras innan den slutliga härdningsrapporten sammanställdes.

AI användes därmed inte som en auktoritativ källa för serverns säkerhetsstatus. Serverns faktiska konfiguration och kommandoutdata användes som grund för de slutliga bedömningarna.
