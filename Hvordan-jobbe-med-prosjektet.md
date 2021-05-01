## Oppsett av prosjektet

1. Last ned [**IntelliJ IDEA**](https://www.jetbrains.com/idea). Selv om du kanskje ikke er fan av denne IDE'en, så er det Jetbrains som har laget både **IntelliJ** *og* **Kotlin** (programmeringsspråket som prosjektet er skrevet i). Dette gjør at **IntelliJ** har veldig mye god funksjonalitet for deg som skal skrive Kotlin-kode.

2. *Klon* (last ned en kopi) repositoriet. Dette gjør du ved å kjøre `git clone git@github.com:echo-webkom/echo-web-backend` i terminalen. Du kan også bruke **IntelliJ** til å klone prosjektet, om du hater terminalen.

3. Åpne prosjektet i **IntelliJ**.

### Jeg vil kjøre koden min. Hva gjør jeg???

Siden vi bruker en database (**Postgres**) i dette prosjektet, holder det ikke å trykke på *Run*-knappen i **IntelliJ** for å starte opp serveren. Vi bruker **Docker** og **docker-compose** for å kjøre serveren og databasen samtidig.

1. Installer [**Docker**](https://docs.docker.com/get-docker) og [**docker-compose**](https://docs.docker.com/compose/install). Følg instruksene til ditt operativssystem.

2. Naviger deg til prosjektet sin mappe i terminalen og skriv `docker-compose up --build`. Første gang du kjører denne tar det litt tid, da **Docker** må hente ned en del data og bygge prosjektet.

Til slutt burde du ha både serveren og database oppe å kjøre. Du kan bruke skriptene i `test_scripts` for å manuelt teste/sende requests til serveren.

F.eks.: `./test_scripts/submit_bedpres -p 8080 -s kul-bedpres-med-firma -o 40 -x hemmelig -z`

### Jeg vil kjøre testene. Hva gjør jeg???

Nok en gang bruker vi **Docker** og **docker-compose** for å kjøre testene sammen med databasen.

Alt du trenger å gjøre er å skrive `./test` i terminalen.

## Git og Github

Sjekk ut guiden på [echo-web-frontend sin Wiki](https://github.com/echo-webkom/echo-web-frontend/wiki/Hvordan-jobbe-med-prosjektet#git-og-github).