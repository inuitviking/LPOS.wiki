## Raspberry Pi / Lokal server
### Installation af Rocky Linux 9:
Download det uofficielle Rocky Linux 9 image til ARM64v8 [her](https://skiprocky.linuxdn.org/RockyRpi/9.0/).

Brug derefter [Raspberry Pi Imager](Raspberry Pi Imager) eller [Balena Etcher](https://balena-etcher.eu/) til at indstallere Rocky Linux 9 til et microSD kort.
Det der er blevet brugt i projektet er et 128GB microSD kort, og installeret vha. SD adaptere for microSD og en SD kortlæser.

Stik microSD kortet i Raspberry Pien og boot den op; forbind Raspberry Pi til ethernet.

Læs derefter [denne README](https://skiprocky.linuxdn.org/RockyRpi/8.4/readme) for at finde default brugernavn og adgangskode, og brug det til at logge ind, og skift adgangskode:
```bash
passwd
```

Derefter login som root:
```bash
sudo su
```

Og kør følgende kommandoer:
```bash
rootfs-expand
dnf update -y
localectl set-locale LANG=en_DK.UTF-8
localectl set-keymap dk
hostnamectl set-hostname [HOSTNAVN]
vim /etc/hosts		# Ændr hostnavnet til valgt hostnavn
```

Genstart så vi kan se ændringerne.

Derefter login som root igen og kør følgende:
```bash
dnf -y install dnf-plugins-core dnf-utils
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
dnf update -y
dnf repolist -v
dnf install -y docker-ce docker-compose-plugin.aarch64 epel-release git
docker --version
systemctl start docker
systemctl enable docker
usermod -aG docker rocky
timedatectl set-timezone CET
timedatectl set-ntp true
nmcli radio wifi
nmcli dev wifi list
nmcli --ask dev wifi connect [SSID] # Forbind til wifi
vim sshd_config # Ændr port til en anden end 22 for god orden skyld
systemctl restart sshd
firewall-cmd --permanent --remove-port 22/tcp
firewall-cmd --permanent --add-port 33554/tcp
firewall-cmd --permanent --add-port 80/tcp
firewall-cmd --permanent --add-port 443/tcp
firewall-cmd --permanent --add-port 8883/tcp
firewall-cmd --reload
firewall-cmd --list-ports
```

Vi er ikke færdige endnu, men nu er du kommet langt. Nu skal vi have rettet MOTD:
```
vim /etc/motd
```

Indsæt følgende, eller noget andet der passer til:
```
------------------------------------------------------------
------------------------------------------------------------

Authorized access only!

If you are not authorized to access or use this system, disconnect now!

Any unauthorized access will be reported to the authorities, and will be persecuted!

------------------------------------------------------------
------------------------------------------------------------
```

Når dét er gjort, tryk CTRL+D eller kør kommandoen `exit` for at komme tilbage til din egen bruger.

Lav en folder der hedder `certs`, og put nedenstående script i folderen, og kald det "generate_certificate.sh":
```bash
#!/bin/bash

IP=$(hostname -I | awk '{print $1}')

mkdir -p "${IP}"

openssl genrsa -out "${IP}"/server.key 4096
openssl req -new -key "${IP}"/server.key -out "${IP}"/server-cert-request.csr -sha512 -subj "/C=DK/ST=Syddanmark/L=Aabenraa/O=MAC/OU=IT Department/CN=${IP}"
openssl x509 -req -in "${IP}"/server-cert-request.csr -CA ca-root-cert.crt -CAkey ca.key -CAcreateserial -out "${IP}"/server.crt -days 3653 -subj "/C=DK/ST=Syddanmark/L=Aabenraa/O=MAC/OU=IT Department/CN=${IP}"
```

Hvis det ikke allerede er gjort, så lav et CA certifikat:
```bash
IP=$(hostname -I | awk '{print $1}')
openssl genrsa -des3 -out ca.key 4096
openssl req -new -key ca.key -out ca-cert-request.csr -sha512 -subj "/C=DK/ST=Syddanmark/L=Aabenraa/O=MAC/OU=IT Department/CN=${IP}"
openssl x509 -req -in ca-cert-request.csr -signkey ca.key -out ca-root-cert.crt -days 3653 -sha512 -subj "/C=DK/ST=Syddanmark/L=Aabenraa/O=MAC/OU=IT Department/CN=${IP}"
```

Placér filerne i `certs`, og kør derefter `./generate_certificate.sh`.

Til sidst gå ud af certs folderen, og kør følgende kommando:
```bash
git clone git@github.com:inuitviking/LPOS-infoscreen.git && cd LPOS-infoscreen
```

Derefter konfigurér som beskrevet [her](https://github.com/inuitviking/LPOS/wiki/Konfiguration).

Derefter starter du for projektet:
```bash
docker compose up -d
```

## LPOS-enhed
Se i [konfigurationen for LPOS-enheden](https://github.com/inuitviking/LPOS/wiki/Konfiguration#lpos-enhed).

Denne går i dybden af hvordan det skal sættes op.