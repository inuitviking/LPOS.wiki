# Indledning
Denne del vedr. MQTT delen af projektet. Du kan finde docker-compose.yml og konfiguration i [dette Github repository](https://github.com/inuitviking/LPOS-infoscreen); se i [docker-compose.yml](https://github.com/inuitviking/LPOS-infoscreen/blob/60e874ed3016f3e10565c9f12ddd02e2363fac99/docker-compose.yml#L2) og [.docker/mosquitto](https://github.com/inuitviking/LPOS-infoscreen/tree/dev/.docker/mosquitto).

Du kan evt. læsere mere om Mosquitto på [Docker Hub](https://hub.docker.com/_/eclipse-mosquitto) og i deres egen [dokumentation](https://mosquitto.org/documentation/).

## Uddybelse
MQTT servicen er en Eclipse Mosquitto container der kører en MQTT broker; i vores tilfælde har vi sørget for at den kører som følgende:
- Over `mqtts` protokollen.
- Port 8883 (standard).
- Krypteret kommunikation over netværket, med TLSv1.2 som minimum.
- Brugere med adgangskode hashet og saltet med `sha512-pbkdf2`.
  - Du kan læse om `sha512` [her](https://en.wikipedia.org/wiki/SHA-2) og [her](https://en.wikipedia.org/wiki/Secure_Hash_Algorithms).
  - Du kan læse om `pbkdf2` [her](https://en.wikipedia.org/wiki/PBKDF2).
- 4096 bit server certifikat med egen CA.

## Sikkerhed
Mosquitto har en del egenskaber for at gøre MQTT protokollen mere sikker, og dette har vi taget brug af.
`mqtts` protokollen over port 8883 er standard for krypteret kommunikation.

Ligesom HTTPS, så kan du også konfigurere MQTTS til at køre med certifikater, definere ciphers, og hvilke protokoller der skal være åbent for; derudover kan du også sætte brugernavn og adgangskodebegrænsning på med SHA512-PBKDF2 (læs links under [Uddybelse](#uddybelse)).

Med ovenstående muligheder, kan vi sørge for at vores overvågningsenheder trygt kan kommunikere med MQTT brokeren og omvendt, og vi reducerer chancerne for Man-in-the-Middel angreb. Udover det, reducerer vi også chancen for, at andre prøver at forbinde sig til MQTT servicen, da der bliver brugt brugerautentifisering; adgangskoder er hashet vha. [crypt()](https://www.man7.org/linux/man-pages/man3/crypt.3.html).

Det er forventet at ovenstående vil være rigeligt til de næste 10 år; når de 10 år er gået, kan vi udskifte hardware til nyere, og inden da, skal softwaren være opdateret, så den kan holde sikkerheden de næste 10 år.

Der kan læses mere om de to ting / funktioner vi gør brug af på selve mosquitto:
- [`mosquitto_passwd`](https://mosquitto.org/man/mosquitto_passwd-1.html)
- [`mosquitto-tls`](https://mosquitto.org/man/mosquitto-tls-7.html)

## Administrator guide
Hvis der var tid, kunne et generelt script laves for at gøre nedenstående mere enkelt, men det ville køre nedenstående kommandoer.

### Forbind til infoskærmen
Alle kommandoerne du kommer til at bruge skal gøres på selve infoskærmen, og derfor er det nødvendigt at logge ind.
Dette gøres vha. SSH:
```bash
ssh BRUGERNAVN@infoskaerm -p 33554   # Log ind på infoskærmen
cd ~/LPOS-infosk-rm-compose    # Gå ind i projektfolderen
```
### Lav en ny bruger til Mosquitto
Lav en ny bruger med defineret brugernavn
```bash
docker compose exec -T mqtt mosquitto_passwd /mosquitto/passwords BRUGERNAVN
```

### Slet en bruger fra Mosquitto
```bash
docker compose exec -T mqtt mosquitto_passwd -D /mosquitto/passwords BRUGERNAVN
```

### Genstart Mosquitto
En generel restart. Hvis der er lavet ændringer i `docker-compose.yml` tager denne kommando ikke de nye ændringer med.
```
docker compose restart mqtt
```

Genstart med nye ændringer; genstarter alle services.
```
~/scripts/update.sh
```