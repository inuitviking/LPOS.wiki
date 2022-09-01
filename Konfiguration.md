Konfigurationen af alle systemer er beskrevet forneden i følgende rækkefølge:
1. [Generel opsætning](#generel-opsætning)
2. [MQTT](#mqtt)
3. [HTTPD](#httpd)
4. PHP?
5. [MQTT klient](#mqtt-klient)
6. [Comet](#comet)
7. [Infoskærm](#infoskærm)
8. [LPOS-enhed](#lpos-enhed)

## Generel opsætning
Den generelle opsætning kan findes [her](https://github.com/inuitviking/LPOS-infoscreen).
Det med største interesse er nok [docker-compose.yml](https://github.com/inuitviking/LPOS-infoscreen/blob/dev/docker-compose.yml) og [.docker/](https://github.com/inuitviking/LPOS-infoscreen/tree/dev/.docker).

## MQTT
Docker compose delen kan findes [her](https://github.com/inuitviking/LPOS-infoscreen/blob/60e874ed3016f3e10565c9f12ddd02e2363fac99/docker-compose.yml#L2).

Mapper der bliver brugt kan findes [her](https://github.com/inuitviking/LPOS-infoscreen/tree/dev/.docker/mosquitto).

Dét image der bliver brugt er [eclipse-mosquitto:2-openssl](https://hub.docker.com/layers/library/eclipse-mosquitto/2-openssl/images/sha256-4ee2d823259ed813fc3761ac63dcf5a940231017bfb6aa4fa74615f63f1a477f?context=explore).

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

`ports` på nuværende tidspunkt kan godt ændres til kun at have `8883` åbent; port `9883` (ikke standard) skulle bruges til websockets over TLS (`wss://`), og port `1883` var tilgængeligt fra start for at teste. Ingen af portene, på nær `8883`, virker.

### Konfigurationsfil
Mosquitto [konfigurationsfilen](https://github.com/inuitviking/LPOS-infoscreen/blob/dev/.docker/mosquitto/config/mosquitto.conf) er standard, med nogle ændringer. Se Github for opdaret version. Beskrivelse af konfigurationfilen kan ses på Mosquittos [officielle dokumentation](https://mosquitto.org/man/mosquitto-conf-5.html).

Følgende er vores konfiguration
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
## PHP?
## MQTT klient
## Comet
## Infoskærm
## LPOS-enhed