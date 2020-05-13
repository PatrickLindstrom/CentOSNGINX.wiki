# CentOS 8

Koneesseen asennettiin CentOS 8.1.1911 64 bittisenä.

Asennuksen jälkeen lisättiin `Open VM Tools` komennolla.

```
sudo yum install open-vm-tools

```
## Webmin-hallinta

Virtuaalikoneesseen asennettiin Webmin-hallintasovellus. Repositorion määrittelemiseksi tiedostoon `/etc/yum.repos.d/webmin.repo` lisättiin seuraavat tiedot:

```
[Webmin]
name=Webmin Distribution Neutral
#baseurl=https://download.webmin.com/download/yum
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1
```
Asennus vaatii lisäyksen:
```
sudo rpm --import http://www.webmin.com/jcameron-key.asc
```
Varsinaisen paketin asennus tapahtuu seuraavalla komennolla:

```
sudo dnf install webmin
```

## Palomuuri
Järjestelmän oletuspalomuuriin ` firewallD ` asennettiin graafinen käyttöliittymä:

```
sudo yum install firewall-config

```
### Palomuurin säännöt

Palomuuriin tehtiin seuraavat sallivat säännöt:

| Sovellus | Protokolla | Lähdeosoite | Kohdeosoite | Sääntö |
|---|---|---|---|---|
| Nginx-webpalvelin | TCP 80 | any | 192.168.196.130/32 | allow |
| Webmin-hallinta | TCP 10000 | any | 192.168.196.130/32 | allow |