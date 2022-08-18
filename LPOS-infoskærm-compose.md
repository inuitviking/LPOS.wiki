# Indledning
Denne wiki vedr. [denne respository](https://github.com/inuitviking/LPOS-infosk-rm-compose).

"LPOS infoskærm compose" er den del af projektet som starter MQTT-servicen og infoskærmservicen, og sørger for at det er nemmere at sætte op for udviklerne. Når produktet skal i produktion bør [denne vejledning](https://docs.docker.com/compose/production/) følges.

# MQTT
MQTT servicen er en simpel Eclipse Mosquitto container der kører en MQTT broker; i vores tilfælde har vi sørget for at den kører som følgende:
- Over `mqtts` protokollen.
- Port 8883 (standard).
- Krypteret kommunikation over netværket, med TLSv1.2 som minimum.
- Brugere med adgangskode hashet og saltet med `sha512-pbkdf2`.
  - Du kan læse om `sha512` [her](https://en.wikipedia.org/wiki/SHA-2) og [her](https://en.wikipedia.org/wiki/Secure_Hash_Algorithms).
  - Du kan læse om `pbkdf2` [her](https://en.wikipedia.org/wiki/PBKDF2).
- Certifikater og privatnøgler med egen CA, med 4096 bits.

## Sikkerhed
Mosquitto har en del egenskaber for at gøre MQTT prokollen mere sikker, og dette har vi taget brug af.
`mqtts` protokollen over port 8883 er standard for krypteret kommunikation; se det som HTTPS for en lettere protokol.

Ligesom HTTPS, så kan du også konfigurere MQTTS til at køre med certifikater, definere ciphers, og hvilke protokoller der skal være åbent for; derudover kan du også sætte brugernavn og adgangskodebegrænsning på med SHA512-PBKDF2 (læs links i indledningen).

Med ovenstående muligheder, kan vi sørge for at vores overvågningsenheder trygt kan kommunikere med MQTT servicen, og vi reducerer chancerne for Man-in-the-Middel angreb. Udover det, reducerer vi også chancen for, at andre prøver at forbinde sig til MQTT servicen, da de rigtige certifikater skal installeres, den rigtige TLS protokol overholdes, og til sidst også have en bruger med adgangskode.

Det er forventet at ovenstående vil være rigeligt til de næste 10 år; når de 10 år er gået, kan vi udskifte hardware til noget nyere, og inden da, skal softwaren være opdateret, så den kan holde sikkerheden de næste 10 år.

Der kan læses mere om de to ting / funktioner vi gør brug af på selve mosquitto:
- [`mosquitto_passwd`](https://mosquitto.org/man/mosquitto_passwd-1.html)
- [`mosquitto-tls`](https://mosquitto.org/man/mosquitto-tls-7.html)

## Administrator guide
Det skal siges at nedenstående guides kan ændres for at gøre det lettere for administratorerne.
### Forbind til infoskærmen
Alle kommandoerne du kommer til at bruge skal gøres på selve infoskærmen, og derfor er det nødvendigt at logge ind.
Dette gøres vha. SSH:
```bash
ssh lpos@infoskaerm -p 33554                                                    # Log ind på infoskærmen
cd ~/LPOS-infosk-rm-compose                                                     # Gå ind i projektfolderen
```
### Lav en ny bruger til Mosquitto
Dette skal bruges når der skal programmeres nye enheder, eller tilføjes flere klienter.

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

Sluk og tænd; tager nye ændringer med.
```
docker compose stop mqtt && docker compose up -d
```

