Kandidatnummer: 315

Emne: CYB2100 – Cyberforsvar

Dato:

Individuell hjemmeeksamen

# Table of Contents

[Oppgave 1a [3](#oppgave-1a)](#oppgave-1a)

[Oppgave 1b [3](#oppgave-1b)](#oppgave-1b)

[Oppgave 1c [4](#oppgave-1c)](#oppgave-1c)

[2.1 Oppgave 2a [4](#oppgave-2a)](#oppgave-2a)

[2.2 Oppgave 2b [4](#oppgave-2b)](#oppgave-2b)

[2.3 Oppgave 2c [4](#oppgave-2c)](#oppgave-2c)

[3.1 Oppgave 3a [4](#oppgave-3a)](#oppgave-3a)

[3.2 Oppgave 3b [5](#oppgave-3b)](#oppgave-3b)

# Oppgave 1a

#### Innledning

Phishing er til den dag i dag en va de mest brukte angrepsmetodene.
Organisasjoner må kombinere tekniske og ikke-tekniske tiltak for å
redusere risiko. Oppgaven tar utgangspunkt i de tre sentrale strategiene
for å redusere risiko for phishing, der MITRE ATT&CK-rammeverket danner
det faglige grunnlaget.

## *1.1.1 Teknisk tiltak*: E-postautentisering (**DMARC**, **SPF** og **DKIM**)

For å redusere risikoen for phising bør organisasjoner implementere
autentiseringsmekanismer for e-post, som *SPF* (Sender Policy
Framework), *DKIM* (DomainKeys Identified Mail) og *DMARC* (Domain-based
Message Authentication, Reporting & Comformance). Ifølge en forklaring
fra Spaceship-Bloggen (2025) sørger disse protokollene for at
avsenderadressen blir verifisert, at innholdet i meldingen ikke er blitt
endret, og at mottaker har tydelige retningslinjer for hvordan e-poster
som ikke har bestått autentiseringskontrollen skal håndteres.

## 1.1.2 Ikke-teknisk tiltak: Opplæring og bevisstgjøring av ansatte

Opplæring og bevisstgjøring av ansatte er et sentralt ikke-teknisk
tiltak mot phising. Politiet anbefaler at virksomheten *«Bruker tid på å
gjøre folk bevisste på digitale trusler, spesielt phising og sosial
manipulering»* (Politiet, u.å.). Når ansatte gjenkjenner mistenkelige
avsendere, forespørsler og manipulerende språk – reduseres risikoen for
angriperne lykkes med teknikkene *T1566 Phising* og *T1204 User
Execution* fra MITRE ATT&CK. Ved å gi ansatte regelmessig opplæring og
phising-simulering kan virksomheten redusere slike angrep og samtidig
styrke rapporteringskulturen.

## 1.1.3 *Kombinert teknisk/administrativt tiltak*: E-postfiltrering og blokkering av ondsinnede URL-er

E-postfiltrering og blokkering av ondsinnede URL-er fungerer som et
effektivt kombinert tiltak for å forhindre phishingangrep. Ifølge
*Forward Email (2025)* bidrar filtrering til å redusere risikoen for å
avbryte skadelige lenker før de når brukeren. Administrativt forutsetter
dette at organisasjonen etablerer rutinerte retningslinjer for oppsett,
overvåkning og oppdaterer filtrene regelmessig. Tiltaket knyttes til
MITRE ATT&CK-teknikken T1204 (**User** **Execution**), ved at færre
brukere blir eksponert for lenker som kan trigge uønskede handlinger.

## 1.1.4 Oppsummering

Den vanligste angrepsmetoden for datakriminalitet er *phishing*, og
derfor må organisasjoner bruke flere typer tiltak for å redusere risiko.
I denne oppgaven ble tre tiltak for å redusere Phising presentert. Først
ble e-postautuentisering gjennom PSF, DKIM og DMARC forklart som et
teknisk tiltak som hindrer falske e-poster (*phishing*). Det andre
tiltaket var opplæring av ansatte, som gjør brukeren rustet til å
oppdage og unngå phishingforsøk. Det tredje tiltaket var bruk av
filtrering av e-post og blokkering av ondsinnede URL-er, som stopper
mistenkelige lenker før de når mottaker. Alt i alt bidrar disse
strategien til å redusere risikoen for phishing betydelig.

# Oppgave 1b

1.  Mappestruktur

Jeg opprettet en egen katalog med kandidatnummer 315. Dette sikrer at
arbeidet er ryddig og følger eksamenskravet som egen mappe for hver
deloppgave.

Jeg opprettet først mappen og lastet ned filen Oppgave1.zip inn i den,
slik bildet
viser.<img src="media/image1.png" style="width:5.28796in;height:1.26203in"
alt="A screen shot of a computer Description automatically generated" />

Zipfilen var passordbeskyttet. Jeg brukte 7 til å pakke ut innholdet i
katalogen. Etter at passordet ble lagt inn, fikk jeg følgende:

<img src="media/image2.png" style="width:2.73827in;height:1.09378in"
alt="A computer screen with white text Description automatically generated" />

Deretter brukte jeg ls -R for å liste ut hele mappestrukturen.

<img src="media/image3.jpeg" style="width:2.92361in;height:0.90278in"
alt="A computer screen with text Description automatically generated" />Dette
viser at e-postfilen Teena.eml ligger i underkatalogen Oppgave1/.

2.  Statisk analyse

I den statiske analysen undersøkte jeg e-posten og vedlegget uten å
kjøre kode.

Først åpnet jeg e-postfilen *Teena.eml* med *less* for å se header
struktur:

*Less Oppgave1/Teena.eml*

Her kunne jeg se blant annet *From, To, Subject* og MIME-strukturen for
meldingen.

Viktig er feltet *X-Attached: Teena.docm*, som viser at e-posten
inneholder et vedlegg i form av et makroaktivert Word dokument.

<img src="media/image4.png" style="width:3.91287in;height:2.69931in"
alt="A computer screen shot of a computer code Description automatically generated" />

For å få ut selve vedlegget brukte jeg verktøyet *ripmime* på
.*eml-*filen:

*cd ~/315-1b/Oppgave1*

*ripmime -i Teena.eml -d .*

Deretter med *ls – l* kunne jeg bekrefte at *Teena.docm* faktisk var
hentet ut.

<img src="media/image5.png" style="width:5.07762in;height:1.25837in"
alt="A computer screen shot of numbers and letters Description automatically generated" />

Deretter analyserte jeg filtypen med kommandoen:

*file Teena.docm*

Resultatet var:  
*Teena.docm: CDFV2 Encrypted*

Dette viser at dokumentet er kryptert i CDFV2-format. Når dokumentet er
kryptert kan ikke antivirus lese innholdet eller makroene. Dette er en
vanlig metode for å skjule ondsinnet kode i et dokument.

<img src="media/image6.png" style="width:5.5in;height:0.59375in"
alt="A black background with blue and white text Description automatically generated" />

3.  Dynamisk analyse

Ettersom dokumentet er kryptert, er det **ikke** mulig å se innholdet
uten å åpne det i Word. Av sikkerhetshensyn ble dokumentet **ikke
kjørt**, men basert på filtypen (.docm) kan vi forvente at dokumentet
inneholder en VBA-makro som aktiveres når brukeren trykker: «*Enable
Content*».

Slike dokumenter brukes ofte til å:

- Kjører skjulte skript

- Henter ned ekstra skadevare

- Kjøre koden automatisk i bakgrunnen

Dette viser at dokumentet sannsynligvis er laget for å utføre ondsinnede
handlinger i bakgrunnen når brukeren aktiverer makroen.

1.  Identifiserte angrepsteknikker (MITRE ATT&CK)

2.  Oppsummering

# Oppgave 1c

3.  Identifisering av stabile signaturpunkter

4.  Utforming av YARA-regel

5.  Testing av signaturen

6.  Oppsummering

# 2.1 Oppgave 2a

2.1.1 Likheter

2.12 Forskjeller

2.1.3 Fordeler og ulemper

2.1.4 Oppsummering

# 2.2 Oppgave 2b

2.2.1 De 10 mest etterspurte domene (DNS)

2.2.2 Døgn med høyest HTTP-trafikk

2.2.3 Line chart- Datavolum over tid

2.2.4 Oppsummering

# 2.3 Oppgave 2c

2.3.1 Powershell med Base64-koding

2.3.2 Lateral Movement mellom interne maskiner

2.3.3 Identifisering av C2-trafikk

2.3.4 Oppsummering

# 3.1 Oppgave 3a

3.1.1 Kort om NIS2 og relevans for energisektoren

3.1.2 Gap-analyse av dagens situasjon

3.1.3 Tiltak for etterlevelse

3.1.4 Relevante svenske myndigheter

3.1.5 Oppsummering

# 3.2 Oppgave 3b 

3.2.1 Taktikker, teknikker og prosedyrer (TTPs)

3.2.2 Angrepsforløp (kill chain / ATT&CK-figur)

3.2.3 Risiko for norsk kritisk infrastruktur

3.2.4 Samspill og utfordringer i IT/OT

3.2.5 Tiltak for å oppdage og redusere risiko

3.2.6 Oppsummering

Referanseliste:

## *1.1.1 Teknisk tiltak*: E-postautentisering (**DMARC**, **SPF** og **DKIM**)

*SPF, DKIM og DMARC forklart \| Guide til e-postautentisering*. (2025,
October 23). Spaceship-Bloggen.
https://www.spaceship.com/nb/blog/spf-dkim-dmarc-explained/

‌

1.1.2 *Ikke-teknisk tiltak*: Opplæring og bevisstgjøring av ansatte

*Datakriminalitet*. (2023). Politiet; Politiet.no.
https://www.politiet.no/rad/datakriminalitet#sikkert-hjemmekontor

‌

## 1.1.3 *Kombinert teknisk/administrativt tiltak*: E-postfiltrering og blokkering av ondsinnede URL-er

*Ofte stilte spørsmål*. (2025, November). Forward Email.
https://forwardemail.net/no/faq

‌
