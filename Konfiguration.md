Konfigurationen af alle systemer er beskrevet forneden i følgende rækkefølge:
1. [Generel opsætning](#generel-opsætning)
2. [MQTT](#mqtt)
3. [HTTPD](#httpd)
4. [MQTT klient](#mqtt-klient)
5. [Comet](#comet)
6. [Infoskærm](#infoskærm)
7. [LPOS-enhed](#lpos-enhed)

## Generel opsætning
Den generelle opsætning kan findes [her](https://github.com/inuitviking/LPOS-infoscreen).
Det med største interesse er nok [docker-compose.yml](https://github.com/inuitviking/LPOS-infoscreen/blob/dev/docker-compose.yml) og [.docker/](https://github.com/inuitviking/LPOS-infoscreen/tree/dev/.docker).

Derudover er der også dockerfiler som kan findes [her](https://github.com/inuitviking/docker-images). Dem der er brugt er følgende:
- [lpos-comet](https://github.com/inuitviking/docker-images/tree/dev/lpos-comet)
- [lpos-mqtt-client](https://github.com/inuitviking/docker-images/tree/dev/lpos-mqtt-client)
- [rockymariadb](https://github.com/inuitviking/docker-images/tree/dev/rockymariadb)
- [rockyphpcli](https://github.com/inuitviking/docker-images/tree/dev/rockyphpcli) (lpos-comet og lpos-mqtt-client bruger den)
- [rockyphphttpd](https://github.com/inuitviking/docker-images/tree/dev/rockyphphttpd) (den samme som [rockyhttpd](https://github.com/inuitviking/docker-images/tree/dev/rockyhttpd), men med PHP8.0 tilføjet)

Alle docker images er også på [Docker Hub](https://hub.docker.com/u/inuitviking).

## MQTT
- Docker compose delen kan findes [her](https://github.com/inuitviking/LPOS-infoscreen/blob/60e874ed3016f3e10565c9f12ddd02e2363fac99/docker-compose.yml#L2).
- Mapper der bliver brugt kan findes [her](https://github.com/inuitviking/LPOS-infoscreen/tree/dev/.docker/mosquitto).
- Dét image der bliver brugt er [eclipse-mosquitto:2-openssl](https://hub.docker.com/layers/library/eclipse-mosquitto/2-openssl/images/sha256-4ee2d823259ed813fc3761ac63dcf5a940231017bfb6aa4fa74615f63f1a477f?context=explore).

### Docker compose
Konfiguration i [docker-compose.yml](https://github.com/inuitviking/LPOS-infoscreen/blob/dev/docker-compose.yml#L36) ser således ud (se på github for opdateret konfiguration):
```yaml
  mqtt:
    image: eclipse-mosquitto:2-openssl
    hostname: mqtt
    restart: always
    ports:
      - "9883:9883"
      - "8883:8883"
      - "1883:1883"
    expose: [1883,8883,9883]
    volumes:
      - ./.docker/mosquitto/config:/mosquitto/config
      - ./.docker/mosquitto/data:/mosquitto/data
      - ./.docker/mosquitto/log:/mosquitto/log
      - ./.docker/mosquitto/certs:/mosquitto/certs
      - ./.docker/mosquitto/passwords:/mosquitto/passwords
    network_mode: bridge
```

`ports` på nuværende tidspunkt kan ændres til kun at have `8883` åbent; port `9883` (ikke standard) skulle bruges til websockets over TLS (`wss://`), og port `1883` var tilgængeligt fra start for at teste. Ingen af portene, på nær `8883`, virker. Det samme glder `expose`.

### Konfigurationsfil
Mosquitto [konfigurationsfilen](https://github.com/inuitviking/LPOS-infoscreen/blob/dev/.docker/mosquitto/config/mosquitto.conf) er standard, med nogle ændringer. Se Github for opdaret version. Beskrivelse af konfigurationfilen kan ses på Mosquittos [officielle dokumentation](https://mosquitto.org/man/mosquitto-conf-5.html).

Følgende er vores konfiguration (mosquitto.conf):
```conf
max_inflight_messages 1
max_queued_bytes 0
max_qos 2
max_queued_messages 3000
persistent_client_expiration 2h
retain_available true
listener 8883
protocol mqtt
max_connections 1024
certfile /mosquitto/certs/server.crt
keyfile /mosquitto/certs/server.key
tls_version tlsv1.2
cafile /mosquitto/certs/ca-root-cert.crt
autosave_interval 1800
autosave_on_changes true
persistence true
persistence_location /mosquitto/data
log_dest file /mosquitto/log/mosquitto.log
log_type all
connection_messages true
log_timestamp true
log_timestamp_format [%d-%m-%Y %H:%M:%S]
websockets_log_level 14
allow_anonymous false
password_file /mosquitto/passwords
```

### Første brug
#### Brugeroprettelse
Du skal sørge for at have oprettet en bruger før Mosquitto kan bruges. Kør følgende kommando i docker-compose projektfolderen:
```bash
docker compose exec -T mqtt mosquitto_passwd /mosquitto/passwords BRUGERNAVN
```

### Certifikater
Hvis self-signed certifikater bliver brugt (altså, ikke købte certifikater), skal der oprettes et CA rod certifikat og et server certifikat.
```bash
# CA rod certifikat
openssl genrsa -des3 -out ca.key 4096
openssl req -new -key ca.key -out ca-cert-request.csr -sha512
openssl x509 -req -in ca-cert-request.csr -signkey ca.key -out ca-root-cert.crt -days 3653 -sha512
# Server certifikat
openssl genrsa -des3 -out ca.key 4096
openssl req -new -key ca.key -out ca-cert-request.csr -sha512
openssl x509 -req -in ca-cert-request.csr -signkey ca.key -out ca-root-cert.crt -days 3653 -sha512
```

Rod certifikatet skal så gemmes som et godkendt rod certifikat:
```bash
sudo mkdir /usr/local/share/ca-certificates/extra
sudo cp ca-root-cert.crt /usr/local/share/ca-certificates/extra/
sudo update-ca-certificates
```

Se docker-compose filen hvor det skal gemmes.

## HTTPD
- Docker compose delen kan findes [her](https://github.com/inuitviking/LPOS-infoscreen/blob/60e874ed3016f3e10565c9f12ddd02e2363fac99/docker-compose.yml#L18).
- Mapper der bliver brugt kan findes [her](https://github.com/inuitviking/LPOS-infoscreen/tree/dev/www/html) og [her](https://github.com/inuitviking/LPOS-infoscreen/tree/dev/.docker/httpd).
- Dét image der blev brugt er [inuitviking/rockyphphttpd:8.0-2.4.51-aarch64](https://hub.docker.com/layers/inuitviking/rockyphphttpd/8.0-2.4.51-aarch64/images/sha256-00a25314a656d6555269f11ef79dd11e4927330f989ff10bd08bc308056da5d7?context=repo).

### Docker compose
Konfiguration i [docker-compose.yml](https://github.com/inuitviking/LPOS-infoscreen/blob/60e874ed3016f3e10565c9f12ddd02e2363fac99/docker-compose.yml#L18) ser således ud (se på github for opdateret konfiguration):
```yml
  httpd:
    image: inuitviking/rockyphphttpd:8.0-2.4.51-aarch64
    hostname: httpd
    restart: always
    ports:
      - "80:80"
      - "443:443"
    expose: [80,443,3306]
    volumes:
      - ./.docker/httpd/conf/httpd.conf:/etc/httpd/conf/httpd.conf
        #      - ./.docker/httpd/conf.d/infoscreen.conf:/etc/httpd/conf.d/infoscreen.conf
      - ./.docker/httpd/certs:/etc/httpd/certs
      - ./.docker/httpd/log:/var/log/httpd
      - ./www:/var/www
    network_mode: bridge
```
Port 3306 var umiddelbart nødvendigt for at kunne snakke med MariaDB.

### Konfigurationsfil
HTTPD [konfigurationsfilen](https://github.com/inuitviking/LPOS-infoscreen/blob/dev/.docker/httpd/conf/httpd.conf) er standard, med nogle ændringer. Se Github for opdaret version. Beskrivelse af konfigurationfilen kan ses på Apaches [officielle dokumentation](https://httpd.apache.org/docs/current/).

Følgende er vores konfiguration (httpd.conf):
```apache
ServerRoot "/etc/httpd"
Include conf.modules.d/*.conf
User apache
Group apache
ServerAdmin runurth@gmail.com
ServerName 192.168.94.115
<Directory />
    AllowOverride none
    Require all denied
</Directory>
DocumentRoot "/var/www/html"
<Directory "/var/www">
    AllowOverride None
    Require all granted
</Directory>
<Directory "/var/www/html">
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
<IfModule dir_module>
    DirectoryIndex index.html
</IfModule>
<Files ".ht*">
    Require all denied
</Files>
ErrorLog "logs/error_log"
LogLevel warn
<IfModule log_config_module>
    LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
    LogFormat "%h %l %u %t \"%r\" %>s %b" common
    <IfModule logio_module>
      LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\" %I %O" combinedio
    </IfModule>
    CustomLog "logs/access_log" combined
</IfModule>
<IfModule alias_module>
    ScriptAlias /cgi-bin/ "/var/www/cgi-bin/"
</IfModule>
<Directory "/var/www/cgi-bin">
    AllowOverride None
    Options None
    Require all granted
</Directory>
<IfModule mime_module>
    TypesConfig /etc/mime.types
    AddType application/x-compress .Z
    AddType application/x-gzip .gz .tgz
    AddType text/html .shtml
    AddOutputFilter INCLUDES .shtml
</IfModule>
AddDefaultCharset UTF-8
<IfModule mime_magic_module>
    MIMEMagicFile conf/magic
</IfModule>
EnableSendfile on
HostnameLookups off
FileEtag None
Header set X-XSS-Protection "1; mode=block"
RewriteEngine On
RewriteCond %{THE_REQUEST} !HTTP/1.1$
RewriteRule .* - [F]
Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains"
Header set X-Frame-Options: "sameorigin"
Header set Content-Secure-Policy "default-src https: 'unsafe-inline' 'unsafe-eval';"
Header always set Referrer-Policy "same-origin"
IncludeOptional conf.d/*.conf
```

Dét der skal ændres til en ny opsætning er `ServerName`.

Derudover er der også en Virtual Host fil som hedder infoscreen.conf. Denne er der mere til test og reference, og er ikke nødvændig. Den kan findes [her](https://github.com/inuitviking/LPOS-infoscreen/blob/dev/.docker/httpd/conf.d/infoscreen.conf), og en forkortet version ses nedenfor:
```apache
<VirtualHost *:80>
   <Directory /var/www>
      AllowOverride All
      Options FollowSymLinks
   </Directory>
   ServerAdmin webadmin@mac.dk
   DocumentRoot /var/www/html
   ServerName infoscreen.local
   ServerAlias 10.135.16.54
   CustomLog /var/log/httpd/infoscreen_access.log combined
   ErrorLog  /var/log/httpd/infoscreen_error.log
</VirtualHost>
```

## MQTT klient
- Dockerfilen samt kode kan findes [her](https://github.com/inuitviking/docker-images/tree/dev/lpos-mqtt-client).

### Dockerfile
Dockerfilen kan ses [her](https://github.com/inuitviking/docker-images/blob/dev/lpos-mqtt-client/Dockerfile). Denne dockerfil tager brug af rockyphpcli imaget; dets dockerfil kan findes [her](https://github.com/inuitviking/docker-images/blob/dev/rockyphpcli/Dockerfile).

Nedenfor er dockerfilen der bliver brugt. Se ovenstående links for opdateret version.
```dockerfile
FROM inuitviking/rockyphpcli:8.1-aarch64
COPY . /usr/src/mqtt-client
WORKDIR /usr/src/mqtt-client
RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"; \
    php -r "if (hash_file('sha384', 'composer-setup.php') === '55ce33d7678c5a611085589f1f3ddf8b3c52d662cd01d4ba75c0ee0459970c2200a51f492d557530c71c15d8dba01eae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"; \
    php composer-setup.php; \
    php -r "unlink('composer-setup.php');"
RUN php composer.phar require php-mqtt/client
CMD [ "php", "./mqtt-client.php" ]
```

### mqtt-client.php
[mqtt-client.php](https://github.com/inuitviking/docker-images/blob/dev/lpos-mqtt-client/mqtt-client.php) scriptet er koden bag servicen, som taler med MQTT brokeren, og bliver kørt i forgrunden. Filen køres i forgrunden, men man kan også køre den i baggrunden vha. BASH's `&` karakter; se [manual pages](https://linux.die.net/man/1/bash) for BASH under setionen "Lists".

Det scriptet gør, er at lytte til MQTT brokeren og er subscribet til `hospital/#`, hvilket betyder den er subscribet til alt under `hospital` rekursivt; se [HiveMQs forklaring på wildcards](https://www.hivemq.com/blog/mqtt-essentials-part-5-mqtt-topics-best-practices/#mqtt-wildcards). Hver gang den får en besked, sætter den det i MariaDB, enten vha at `CREATE` eller `UPDATE`.

#### Brugsguide
##### Docker compose
Docker sørger for det hele; se dockerfilen. For at køre det i docker, kan der bruges docker compose. Se hvordan det er blevet brugt i projektet [her](https://github.com/inuitviking/LPOS-infoscreen/blob/60e874ed3016f3e10565c9f12ddd02e2363fac99/docker-compose.yml#L47). Du kan også se dens docker-compose konfiguration herunder:
```yaml
  mqtt-client:
    image: inuitviking/lpos-mqtt-client:0.2.0-aarch64
    hostname: mqtt-client
    restart: always
    expose: [3306]
    depends_on:
      mariadb:
        condition: service_started
      mqtt:
        condition: service_started
    volumes:
      - ./.docker/mosquitto/certs/ca-root-cert.crt:/usr/src/mqtt-client/certs/ca-root-cert.crt
    network_mode: bridge
```

##### Manuelt
Der forventes at i hvert fald PHP8.0 er installeret.
Scriptet kan ikke køre for sig selv, da det har [php-mqtt/client](https://github.com/php-mqtt/client) som dependency. Denne dependency kan installeres med [composer](https://getcomposer.org/download/):
```bash
composer require php-mqtt/client
```

Derefter kan du eksekvere scriptet:
```bash
# Kør i forgrunden:
php mqtt-client.php
# Kør i baggrunden
php mqtt-client.php &
```

#### Konfiguration
Konfiguration sker inde i selve scriptet. Hvis scriptet skal bruges fremover, skal der ske nogle ændringer, så som potentielt udvidelse af funktionalitet og hvad der bliver skrevet i databasen, samt konfiguration vha. environment variables.

Konfigurationen sker på følgende variabler (udtræk fra koden):
```php
$server	= '10.135.16.54';
$port		= 8883;
$clientId	= 'infoscreen';
$clientPass	= '5k1nnyL4773';

$dbserver	= $server;
$dbuser	= 'Ahmoo';
$dbpass	= '?&1Q%R>y[lHp,W6KABZy?%l)v#_^';
$db		= 'infoscreen';
```

##### Potentiel fremtidig udvidelse
Environment variable kan nemt tilføjes, ved at lave dem først (ved at tilføje dem til docker-compose.yml filen direkte eller referere til en `.env` fil), og derefter bruge dem i scriptet. Herunder et eksempel:
```php
$server	= getenv("MQTT_SERVER");
```

## Comet
- Dockerfilen samt kode kan findes [her](https://github.com/inuitviking/docker-images/tree/dev/lpos-comet).

### Dockerfile
Dockerfilen kan ses [her](https://github.com/inuitviking/docker-images/blob/dev/lpos-comet/Dockerfile). Denne dockerfil tager brug af rockyphpcli imaget; dets dockerfil kan ses [her](https://github.com/inuitviking/docker-images/blob/dev/rockyphpcli/Dockerfile).

Nedenfor er dockerfilen der bliver brugt. Se ovenstående links for opdateret version.
```dockerfile
FROM inuitviking/rockyphpcli:8.1-aarch64
COPY . /usr/src/comet
WORKDIR /usr/src/comet
RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"; \
    php -r "if (hash_file('sha384', 'composer-setup.php') === '55ce33d7678c5a611085589f1f3ddf8b3c52d662cd01d4ba75c0ee0459970c2200a51f492d557530c71c15d8dba01eae') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"; \
    php composer-setup.php; \
    php -r "unlink('composer-setup.php');"
RUN php composer.phar require gotzmann/comet
CMD [ "php", "./comet.php", "start" ]
```

### comet.php
[comet.php](https://github.com/inuitviking/docker-images/blob/dev/lpos-comet/comet.php) scriptet er koden bag servicen, som taler med databasen, og viser relevant data i JSON format. Denne service blev ikke brugt i projektet som forventet, men blev bibeholdt da den kan bruges i fremtiden til potentiel udvikling af apps til smartwatches og mobiletelefoner.

Scriptet køres i forgrunden.

#### Brugsguide
##### Docker compose
Docker sørger for det hele; se dockerfilen. For at køre det i docker, kan der bruges docker compose. Se hvordan det er blevet brugt i projektet [her](https://github.com/inuitviking/LPOS-infoscreen/blob/60e874ed3016f3e10565c9f12ddd02e2363fac99/docker-compose.yml#L60). Du kan også se dens docker-compose konfiguration herunder:
```yaml
  comet:
    image: inuitviking/lpos-comet:0.2.0-aarch64
    hostname: comet
    restart: always
    ports:
      - "8080:8080"
    expose: [8080]
    depends_on:
      mariadb:
        condition: service_started
      mqtt-client:
        condition: service_started
    network_mode: bridge
```
##### Manuelt
Der forventes at i hvert fald PHP8.0 er installeret. Scriptet kan ikke køre for sig selv, da det har [gotzmann/comet](https://github.com/gotzmann/comet) som dependency. Denne dependency kan installeres med [composer](https://getcomposer.org/download/):
```bash
composer require gotzmann/comet
```

Derefter kan du starte servicen:
```bash
php comet.php start
```

#### Konfiguration
Konfiguration sker inde i selve scriptet. Hvis scriptet skal bruges fremover, skal der ske nogle ændringer, så som udvidelse af funktionalitet og konfiguration vha. environment variables.

Konfigurationen sker på følgende variabler (udtræk fra koden):
```php
$dbserver	= '10.135.16.54';
$dbuser	= 'Ahmoo';
$dbpass	= '?&1Q%R>y[lHp,W6KABZy?%l)v#_^';
$db		= 'infoscreen';

$app = new Comet\Comet([
	'host' => '0.0.0.0',
	'port' => 8080,
]);
```

##### Potentielle fremtidige udvidelser
Potentielle idéer for udvidelse:
- Apps til f.eks. WearOS og Android
- Udvidelse af API paths
- Brug af environment variables

#### API
Lige pt. er der kun én API path.

**/bpm**
- Type: GET
- Return: JSON

Denne path returnerer al data fra `bpm` tabellen i databasen i JSON format.

## Infoskærm
Koden til infoskærmen ses under [www/html](https://github.com/inuitviking/LPOS-infoscreen/tree/dev/www/html).

Der er to filer der bliver brugt:
- index.html
- bpm.handler.php

Se [HTTPD](#httpd) hvordan de bliver behandler på webserver niveau.

Denne kode er den der fremviser patienthelbred på infoskærmen for hver overvågningsenhed.

### Konfiguration
Konfiguration sker i [bpm.handler.php](https://github.com/inuitviking/LPOS-infoscreen/blob/dev/www/html/bpm.handler.php); det er følgende variabler der skal konfigureres (udtræk fra koden):
```php
$dbserver	= '10.135.16.54';
$dbuser	= 'Ahmoo';
$dbpass	= '?&1Q%R>y[lHp,W6KABZy?%l)v#_^';
$db		= 'infoscreen';
```

#### Potentielle udvidelser
- Brug af environment variables
- Visning af EKG graf
- Lydalarmer
- Animationer og ikoner
- Alarm- og notifikationshåndtering
- Controllers og routing

## LPOS-enhed
Koden til LPOS-enheden kan ses [her](https://github.com/inuitviking/LPOS-enhed).

LPOS-enheden bliver også kaldt for "overvågningsenhed", "patientovervågningsenhed" eller bare "enhed"; herunder bruger vi "enhed".

Enheden er den fysiske enhed der overvåger puls på indlagte patienter. Enheden består af følgende hardware:
- [Arduino MKR WiFi 1010](https://store.arduino.cc/products/arduino-mkr-wifi-1010)
- [DFRobot SEN0203](https://www.dfrobot.com/product-1540.html)
- Simpel Switch (f.eks. [denne](https://let-elektronik.dk/shop/1700-tryk--omskiftere--encoder/97-11/))

### Software konfiguration
Eksempel konfiguration af softwaren på kan ses [her](https://github.com/inuitviking/LPOS-enhed/tree/dev/include/Secrets).

#### certificates.h
Dette er en autogenereret fil.
For at generere en ny fil skal du gøre følgende:
1. Vha. PlatformIO, have installeret alle dependencies. I CLion kan det gøres her: `Tools` → `PlatfromIO` → `Re-Init`
2. Gå til følgende sti: `.pio/libdeps/SSLClient/tools/pycert_bearssl`
3. Placér CA certifikatet i folderen (eksempel filnavn: `ca.crt`)
4. Kør følgende kommando: `python3 pycert_bearssl.py ca.crt`

Hvis kommandoen fejler, kan du skifte indholdet af python scriptet ud med det der står i [denne gist](https://gist.github.com/inuitviking/a8e0c4e83455966544d7ac796f2e3972) og prøve igen.

Outputtet skal være en fil der hedder `certificates.h`.

Flyt `certificates.h` ind i `include/Secrets/`.

#### mqtt.h
Indhold:
```c
/**
 * The hostname or IP of the MQTT broker.
 */
#define MQTT_HOST "10.135.16.54"
/**
 * The port the MQTT broker listens to.
 */
#define MQTT_PORT 8883
/**
 * The MQTT user / account to use for login at the MQTT broker.
 */
#define MQTT_ACCT "arduino"
/**
 * The password for the MQTT user / account.
 */
#define MQTT_PASS "5k1nnyL4773"
```

- `MQTT_HOST`
  - Hostname / IP til MQTT brokeren.
- `MQTT_PORT`
  - Hvilken port skal bruges til MQTT brokeren.
- `MQTT_ACCT`
  - Brugerkonto på MQTT brokeren vi skal forbinde med.
- `MQTT_PASS`
  - Adgangskode til ovenstående brugerkonto.

#### wifi.h
Indhold:
```c
/**
 * The SSID (name) of the wireless network (router).
 */
#define SECRET_SSID "SibirienAP"
/**
 * The password for the SSID.
 */
#define SECRET_PASS "Siberia51244"
```

- `SECRET_SSID`
  - SSID (navn) på access point / routeren.
- `SECRET_PASS`
  - Adgangskoden til SSID.

### Hardware konfiguration
Sketchen og schematics er lavet i [Fritzing](https://fritzing.org/).
#### Sketch
![Fritzing sketch over arduino setuppet](https://raw.githubusercontent.com/inuitviking/LPOS-enhed/dev/Arduino%20sketches/LPOS-enhed.png)

#### Schematic
![Fritzing schematic over arduino setuppet](https://raw.githubusercontent.com/inuitviking/LPOS-enhed/dev/Arduino%20sketches/LPOS-enhed_schematic.png)

#### Opsætningsbeskrivelse
SEN0203 er opsat som beskrevet i [DFRobot's dokumentation](https://wiki.dfrobot.com/Heart_Rate_Sensor_SKU__SEN0203) for analog opsætning. Ignorér koden, da deres library ikke bliver brugt.

SEN0203 har følgende pins:
- GND
  - Forbindes til jord
- VCC
  - Forbindes til 5V
- SIG
  - Forbindes til A1, som er en analog pin.

Derudover har den også en lille slider, hvor man kan skifte om man vil have analog eller digital output. Slideren skal vende mod "A", for analog output.

Derudover har vi også en switch (eller pushbutton). Kun to af benene skal bruges, som vist i sketchen. Det ene skal forbindes til pin 7, som er en digital pin. Den anden skal forbindes til jord.

En ryd lysdiode har følgende pins:
- GND
  - Forbindes til jord
- SIG
  - Forbindes til pin 6 med en 220Ω resistor

Den røde status lysdiode er også indstalleret. Det korte ben forbindes til jord. Det lange ben forbindes til pin 6 med en 220Ω resistor imellem pin og lysdiode.

En buzzer har følgende pins:
- GND
  - Forbindes til jord
- SIG
  - Forbindes til pin 1 med en 220Ω resistor

Buzzer er også indstalleret for lydstatus. Det ene ben forbindes til jord. Det andet ben forbindes til pin 1 med en 220Ω resistor imellem pin og buzzer.