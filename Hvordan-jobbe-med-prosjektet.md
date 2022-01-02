## Oppsett av prosjektet

1. Last ned [**IntelliJ IDEA**](https://www.jetbrains.com/idea). Selv om du kanskje ikke er fan av denne IDE'en, så er det Jetbrains som har laget både **IntelliJ** *og* **Kotlin** (programmeringsspråket som prosjektet er skrevet i). Dette gjør at **IntelliJ** har veldig mye god funksjonalitet for deg som skal skrive Kotlin-kode.

2. *Klon* (last ned en kopi) repositoriet. Dette gjør du ved å kjøre `git clone git@github.com:echo-webkom/echo-web-backend` i terminalen. Du kan også bruke **IntelliJ** til å klone prosjektet, om du ikke er komfortabel med terminalen.

3. Åpne prosjektet i **IntelliJ**.

### Jeg vil kjøre koden min. Hva gjør jeg???

Siden serveren vår er avhengig av å kunne koble seg til en database (vi bruker [**PostgreSQL**](https://www.postgresql.org)) holder det ikke å trykke på *Run*-knappen i **IntelliJ** for å starte opp serveren.

Vi bruker **Docker** og **docker-compose** for å kjøre serveren og databasen samtidig.

1. Installer [**Docker**](https://docs.docker.com/get-docker) og [**docker-compose**](https://docs.docker.com/compose/install). Følg instruksene til ditt operativssystem.

2. Naviger deg til prosjektet sin mappe i terminalen og skriv `docker-compose up --build`. Første gang du kjører denne tar det litt tid, da **Docker** må hente ned en del data og bygge prosjektet.

Til slutt burde du ha både serveren og database oppe å kjøre. Du kan bruke skriptene i `scripts` for å manuelt teste/sende requests til serveren.

F.eks.: `./scripts/submit_happening -s kul-bedpres -x admin-passord -r 2021-09-01T12:20:37+02:00 -h BEDPRES -c mail@domene.no`

### Jeg vil kjøre testene. Hva gjør jeg???

Nok en gang bruker vi **Docker** og **docker-compose** for å kjøre testene sammen med databasen.

Alt du trenger å gjøre er å skrive `./test -t kotest` i terminalen.

### Jeg vil sjekke at backend'en fungerer med frontend'en. Hva gjør jeg???

Det er viktig at endringer vi gjør i koden på backend passer sammen med koden som kjører i frontend.
Vi bruker [**Cypress**](https://www.cypress.io) for å teste hele *stacken* (alle teknologiene vi bruker) vår samtidig, slik vanlige brukere gjør når de bruker nettsiden.

Om du skriver `./scripts/test -t cypress -b master` i terminalen, vil koden fra `master`-branchen i [echo-web-frontend](https://github.com/echo-webkom/echo-web-frontend) bli kjørt sammen med din kode.
**Cypress** vil da kjøre diverse tester, som bl.a. prøve å melde seg på en bedpres.

## Git og Github

Sjekk ut guiden på [echo-web-frontend sin Wiki](https://github.com/echo-webkom/echo-web-frontend/wiki/Hvordan-jobbe-med-prosjektet#git-og-github).